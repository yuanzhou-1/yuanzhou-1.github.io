---
title: PTX cvta 指令：NVPTX 后端实现讲解
date: 2026-11-22 16:30:00
tags:
  - LLVM
  - NVPTX
  - PTXm
  - Backend
categories:
  - 编译器
---

PTX 里的 `cvta`（convert address）负责在 **generic 地址空间**与**具体地址空间**（local / shared / global / const / param）之间转换指针。在 LLVM 里它由 IR 层的 `addrspacecast` 生成，最终由 NVPTX 后端的 TableGen 定义、Lowering、DAG combine 和指令选择四道工序落到机器指令上。

本文只讨论 NVPTX 后端，按"指令定义 → 合法性约束 → 折叠 → 选择 → 实际使用点 → 限制"的顺序走一遍。

<!-- more -->

## 一、PTX 层面的 `cvta` 语义

PTX 中 generic 地址空间编号是 0，`cvta` 有两个方向：

| 形式 | 方向 | 说明 |
| --- | --- | --- |
| `cvta.<space>.u32` / `.u64` | specific → generic | 把 local/shared/global/const/param 指针转成通用指针 |
| `cvta.to.<space>.u32` / `.u64` | generic → specific | 把通用指针还原成具体地址空间的指针 |
| `cvta.param.u32` / `.u64` | specific → generic | kernel 参数指针转通用指针，通常由后端自动插入 |

支持的具体空间为 `local`、`shared`、`global`、`const`、`param`。此外还有 `shared::cluster`（分布式共享内存，DSMEM），**它只有 64 位形式**，并且需要目标支持 cluster。

两个方向都不是"任意空间之间互转"的通用工具：`cvta` 的一端**必须**是 generic。

## 二、TableGen：指令与 PTX 字符串

`llvm/lib/Target/NVPTX/NVPTXIntrinsics.td` 用两个 multiclass 把两个方向 × 两种位宽一次性展开：

```tablegen
multiclass NG_TO_G<string Str, bit Supports32 = 1, list<Predicate> Preds = []> {
  if Supports32 then
    def "" : BasicNVPTXInst<(outs B32:$result), (ins B32:$src),
                            "cvta." # Str # ".u32">, Requires<Preds>;
  def _64 : BasicNVPTXInst<(outs B64:$result), (ins B64:$src),
                           "cvta." # Str # ".u64">, Requires<Preds>;
}

multiclass G_TO_NG<string Str, bit Supports32 = 1, list<Predicate> Preds = []> {
  // 同理，PTX 串为 "cvta.to." # Str # ".u32" / ".u64"
}

foreach space = ["local", "shared", "global", "const", "param"] in {
  defm cvta_#space    : NG_TO_G<space>;
  defm cvta_to_#space : G_TO_NG<space>;
}

defm cvta_shared_cluster    : NG_TO_G<"shared::cluster", false, [hasClusters]>;
defm cvta_to_shared_cluster : G_TO_NG<"shared::cluster", false, [hasClusters]>;
```

要点：

- 每种空间生成两个 SelectionDAG 操作：`cvta_<space>` / `cvta_<space>_64`，以及 `cvta_to_<space>` / `cvta_to_<space>_64`。
- 普通空间 `Supports32 = 1`，同时生成 32 位和 64 位指令。
- `shared::cluster` 传 `Supports32 = false`，**只生成 `_64` 版本**，并用 `hasClusters` 谓词门控。
- `hasClusters` 是**子目标特性（Subtarget Feature）**，表示目标硬件是否支持 cluster（DSMEM）；它把这两条指令 `Requires<[hasClusters]>` 门控起来——只有目标支持 cluster 时指令选择才会启用它们，否则直接跳过。
- 这些指令定义在 `NVPTXIntrinsics.td` 而不是 `NVPTXInstrInfo.td`。

## 三、Lowering：先砍掉不合法的组合

IR 层 `addrspacecast` 理论上允许任意两个地址空间之间转换，NVPTX 在 lowering 阶段先把不支持的组合处理掉，见 `NVPTXISelLowering.cpp` 的 `LowerADDRSPACECAST`：

```cpp
SDValue NVPTXTargetLowering::LowerADDRSPACECAST(SDValue Op, SelectionDAG &DAG) const {
  AddrSpaceCastSDNode *N = cast<AddrSpaceCastSDNode>(Op.getNode());
  unsigned SrcAS = N->getSrcAddressSpace();
  unsigned DestAS = N->getDestAddressSpace();

  if (SrcAS != llvm::ADDRESS_SPACE_GENERIC && DestAS != llvm::ADDRESS_SPACE_GENERIC) {
    // Shared and SharedCluster can be converted to each other through generic space
    if ((SrcAS == ADDRESS_SPACE_SHARED && DestAS == ADDRESS_SPACE_SHARED_CLUSTER) ||
        (SrcAS == ADDRESS_SPACE_SHARED_CLUSTER && DestAS == ADDRESS_SPACE_SHARED)) {
      const MVT GenerictVT = getPointerTy(DAG.getDataLayout(), ADDRESS_SPACE_GENERIC);
      SDValue GenericConversion = DAG.getAddrSpaceCast(DL, GenerictVT, Op.getOperand(0), SrcAS, ADDRESS_SPACE_GENERIC);
      SDValue SharedClusterConversion = DAG.getAddrSpaceCast(DL, Op.getValueType(), GenericConversion,
                                                             ADDRESS_SPACE_GENERIC, DestAS);
      return SharedClusterConversion;
    }
    return DAG.getUNDEF(Op.getValueType());
  }
  return Op;
}
```

两条规则：

1. **两个非 generic 空间之间的 cast 一律变成 `UNDEF`**，因为 PTX 没有直接指令可用。
2. 唯一例外是 `shared ↔ shared::cluster`：拆成两次 `addrspacecast` 经 generic 中转，最终生成 `cvta.shared` + `cvta.to.shared::cluster`（或反向）。

返回 `Op` 本身的情况（一端是 generic）原样留给指令选择处理。

## 四、DAG combine：折叠往返转换

`combineADDRSPACECAST` 处理"转出去又转回来"的模式：

```text
asc[B -> A](asc[A -> B](x))  ->  x
```

例如 `cvta.local` 之后紧跟 `cvta.to.local`，中间的转换可以整体删除。这在 IR 层面看着多余、但在前端 lowering 中很常见的往返 cast 上很有价值。

## 五、指令选择：`SelectAddrSpaceCast`

真正的机器指令在 `NVPTXISelDAGToDAG.cpp` 的 `SelectAddrSpaceCast` 里选出。它取 `AddrSpaceCastSDNode` 的源/目标地址空间，并断言两者不同，然后按方向分两支。

### 5.1 specific → generic

目标为 generic 时，按源空间做 `switch`：

```cpp
DstAddrSpace == ADDRESS_SPACE_GENERIC
    ? (TM.is64Bit() ? NVPTX::cvta_global_64 : NVPTX::cvta_global)
    : ...
```

`shared`、`const`、`local`、`param` 结构完全相同。`shared::cluster` 走 `cvta_shared_cluster_64`，并且如果不是 64 位模式直接报错：

```text
Shared cluster address space is only supported in 64-bit mode
```

### 5.2 generic → specific

目标不是 generic 时，要求**源必须是 generic**，否则：

```text
Cannot cast between two non-generic address spaces
```

这条 `report_fatal_error` 是第三节目录规则的兜底——正常情况下 `LowerADDRSPACECAST` 已经把非法组合改成 `UNDEF`，走到这里说明有不一致。

合法时映射到 `cvta_to_*` 指令，同构。

### 5.3 32/64 位指针宽度

这是 `SelectAddrSpaceCast` 里最容易被忽略的一段：

- 64 位模式下，specific → generic 若源指针是 32 位，先插入 `NVPTX::CVT_u64_u32`（`PTXCvtMode::NONE`）把源扩展到 i64，再执行 `cvta`。
- generic → specific 后，如果目标地址空间的指针宽度是 32 位，用 `NVPTX::CVT_u32_u64` 截断：

```cpp
CVTA = CurDAG->getMachineNode(NVPTX::CVT_u32_u64, DL, MVT::i32, SDValue(CVTA, 0), CvtNone);
}
ReplaceNode(N, CVTA);
return;
```

注意 32 位还是 64 位是在**编译期**由 `TM.is64Bit()` 二选一决定的，生成的目标代码里没有运行时分支。

## 六、后端实际产生 `cvta` 的位置

除了 IR 里显式的 `addrspacecast`，后端自己也会生成 `cvta`：

### 6.1 栈帧：`cvta.local %SP, %SPL`

`NVPTXFrameLowering.cpp` 在需要局部内存时生成：

```text
cvta.local %SP, %SPL;
```

指令选择为 `Is64Bit ? NVPTX::cvta_local_64 : NVPTX::cvta_local`。注释也说明了条件："If `%SP` is not used, do not bother emitting `cvta.local %SP, %SPL`"。

### 6.2 kernel 参数：`cvta.param`

`NVPTXLowerArgs.cpp` 把 `nvvm.ptr.param.to.gen` 降成 `cvta.param`，用于把 kernel 的 param 空间指针转换成通用指针，交给上层代码使用。

### 6.3 Peephole：消除冗余的 `cvta.to.local`

`NVPTXPeephole.cpp` 专门盯着 `NVPTX::cvta_to_local_64` / `NVPTX::cvta_to_local`，删除不必要的 `cvta.to.local`。典型场景是：

```text
%1 = cvta_to_local_64 %0
```

在已知 `%0` 本来就是 local 指针时，这条指令可以删掉。

### 6.4 参数转发

`NVPTXForwardParams.cpp` 显式列出 `cvta_local`、`cvta_local_64`、`cvta_to_local`、`cvta_to_local_64`，在转发参数时正确识别这些指令。

## 七、两处"cvta 做不了"的地方

### 7.1 别名分析里的 `cvta.param` 还是 TODO

`NVPTXAliasAnalysis.cpp` 能理解 `addrspacecast(param -> generic -> global)` 这条链，但**对 `cvta.param` 的支持仍是 TODO**，所以经由 `cvta.param` 得到的指针在别名分析里拿不到同样的精度。

### 7.2 全局变量初始化器里不能用 cvta

`NVPTXGenericToNVVM.cpp` 里明确写着：

```text
we cannot use cvta in global variable initializers
```

因为 `cvta` 是运行时指令，而全局初始化器需要的是编译期常量表达式。

## 八、测试覆盖

| 测试文件 | 覆盖内容 |
| --- | --- |
| `addrspacecast.ll` | 基本 `cvta` / `cvta.to` 选择 |
| `addrspacecast-ptx64.ll` | 64 位模式下的 `cvta` |
| `local-stack-frame.ll` | `cvta.local %SP, %SPL` |
| `dynamic_stackalloc.ll` | 动态栈分配的 local 转换 |
| `stacksaverestore.ll` | 栈保存/恢复路径 |
| `lower-kernel-ptr-arg.ll` | kernel 指针参数 |
| `lower-byval-args.ll` / `indirect_byval.ll` | byval 参数转 local |
| `lower-args-gridconstant.ll` | grid constant 参数 |
| `variadics-backend.ll` | 可变参数 |
| `bug26185.ll` | 往返 cast 折叠 |
| `disjoint-or-addr.ll` | 地址空间相关组合 |
| `prefetch-inferas-test.ll` | 地址空间推断 |

## 九、整体链路一览

```text
IR:  addrspacecast <A> to <B>
        |
        v
LowerADDRSPACECAST   ── 非 generic ↔ 非 generic？──> UNDEF（shared↔cluster 例外，经 generic 中转）
        |
        v
combineADDRSPACECAST ── asc[B->A](asc[A->B](x)) -> x
        |
        v
SelectAddrSpaceCast
        ├─ specific -> generic : [CVT_u64_u32] + cvta_<space>[_64]
        └─ generic -> specific : cvta_to_<space>[_64] + [CVT_u32_u64]
        |
        v
PTX: cvta.<space>.uN / cvta.to.<space>.uN
```

## 十、一句话总结

在 NVPTX 后端，`cvta` 是 `addrspacecast` 的唯一落点：**一端必须是 generic**，非 generic 之间互转在 Lowering 阶段就被抹成 `UNDEF`（`shared ↔ shared::cluster` 经 generic 中转），指针宽度差异靠 `CVT_u64_u32` / `CVT_u32_u64` 补齐，`shared::cluster` 仅 64 位可用；除了 IR 显式 cast，栈帧（`cvta.local %SP, %SPL`）和 kernel 参数（`cvta.param`）也会自动产生它。

---