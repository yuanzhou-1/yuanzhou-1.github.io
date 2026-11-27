---
title: LLVM 尾复制优化（Tail Duplication）
date: 2026-11-24 10:00:00
categories:
  - 编译器
tags:
  - LLVM
  - RISC-V
  - 尾复制
  - 代码布局
  - 编译器优化
---

尾复制（tail duplication）是 LLVM 在 **Machine IR** 层做的一个 CFG 优化：把多个前驱共享的小“尾巴”块复制到各前驱末尾，从而删掉跳转、制造 fallthrough、改善代码布局。

它用**代码体积**换**更少的分支**。这篇文章结合 LLVM 22 的源码，并以 RISC-V 后端为例，讲清楚它在做什么、什么时候触发、怎么复制，以及有哪些限制。

<!-- more -->

---

## 一、直观理解

以 RISC-V 为例，两个分支最后都跳到同一个很小的“尾巴”块：

```asm
.Lthen:
  ...
  j       .Ltail

.Lelse:
  ...
  j       .Ltail

.Ltail:
  addi    a0, a0, -1
  mulw    a0, a0, a1
  tail    foo
```

`.Ltail` 被 `.Lthen` 和 `.Lelse` 共享，每个前驱都要执行一次 `j .Ltail`。

尾复制会把 `.Ltail` 的内容复制到每个前驱末尾：

```asm
.Lthen:
  ...
  addi    a0, a0, -1
  mulw    a0, a0, a1
  tail    foo

.Lelse:
  ...
  addi    a0, a0, -1
  mulw    a0, a0, a1
  tail    foo
```

（示例假设启用了 RISC-V M 扩展，所以有 `mulw`；`tail foo` 是尾调用伪指令。）

这样：

- `.Lthen → .Ltail`、`.Lelse → .Ltail` 两条跳转消失了；
- 原来的 `.Ltail` 块如果不再有前驱，就可以删除；
- 如果布局合适，复制出来的代码还能和后继形成 fallthrough，进一步省掉跳转。

代价是 `.Ltail` 的指令被复制了多份，代码体积增大。

这个例子是寄存器分配后的布局驱动尾复制，所以可以复制含有 `tail` 调用的块；寄存器分配前的 `EarlyTailDuplicate` 会拒绝复制 call/return。

这里的“尾巴”通常是一个**共享的小块**：函数出口、返回块、epilogue、清理代码，或者多个分支汇合后的公共后继。

> 注意：尾复制不是“尾调用优化（tail call）”，也不是“尾合并（tail merging）”。尾合并是它的反向操作。

## 二、为什么有效

尾复制的收益主要来自四处：

1. **消除无条件跳转**
   每个被复制的后继边都少了一次 `j`，在热路径上收益明显。

2. **制造 fallthrough**
   复制后，前驱的末尾直接就是尾巴块的代码。如果布局把后继块紧跟在后面，原本的 `j` 也可以变成顺序执行。

3. **消除跳板块**
   如果“尾巴”只是一个空块或只有一条 `j`，复制甚至不需要复制任何真实指令，只要把前驱的边重定向到最终目标——相当于块级跳转串联（block threading）。

4. **撤销不划算的尾合并**
   尾合并为了减小体积会把相同尾部合并成一个共享块，但热路径上这会多出跳转。晚期的尾复制可以把热路径重新拆开。

代价同样明确：

- 代码体积增大，I-cache 压力上升；
- 复制发生在寄存器分配前时，可能增加寄存器压力，导致 spill；
- 复制包含 PHI 的块时，需要额外插入拷贝；
- 复制过多可能让 CFG 变得不适合结构化控制流。

所以 LLVM 对尾巴块的大小、指令类型、前驱/后继数量都有严格限制。

## 三、尾复制 vs 尾合并

这两个名字很像，方向正好相反：

| | 尾合并（tail merging） | 尾复制（tail duplication） |
| --- | --- | --- |
| 做什么 | 把相同的尾部合并成一个共享块 | 把共享的尾部复制到各前驱 |
| 目标 | 减小代码体积 | 减少跳转、增加 fallthrough |
| 代价 | 可能增加跳转、减少顺序执行 | 代码体积增大 |
| LLVM 中的实现 | `BranchFolding` 的尾合并 | `TailDuplication` / `TailDuplicator` |
| 适用倾向 | `-Os` / 体积敏感 | `-O2` / `-O3` / 热路径 |

LLVM 的管线顺序也很有意思：

- 寄存器分配前的 `EarlyTailDuplicate`；
- 寄存器分配后的 `BranchFolding` 先做尾合并；
- 然后 `TailDuplicate` 再做尾复制，把不划算的合并拆回去。

所以它们不是互斥的，而是“先合并、再按热度决定要不要拆开”。

## 四、LLVM 中的实现

### 4.1 两个 pass，一个工具类

核心文件：

- `llvm/lib/CodeGen/TailDuplication.cpp`：pass 包装；
- `llvm/include/llvm/CodeGen/TailDuplication.h`：`EarlyTailDuplicatePass`、`TailDuplicatePass`；
- `llvm/lib/CodeGen/TailDuplicator.cpp`：真正的复制引擎；
- `llvm/include/llvm/CodeGen/TailDuplicator.h`：`TailDuplicator` 接口。

LLVM 里有两个尾复制 pass：

| Pass | 运行阶段 | 特点 |
| --- | --- | --- |
| `EarlyTailDuplicatePass` | 寄存器分配前，Machine SSA 形式 | 可以更新 PHI/虚拟寄存器；避免复制 call/return |
| `TailDuplicatePass` | 寄存器分配后 | 没有 PHI；可以复制 return；在 `BranchFolding` 之后运行 |

它们在管线中的位置大致是：

```text
EarlyTailDuplicate
  → OptimizePHIs
  → StackColoring
  → ...
  → 寄存器分配
  → BranchFolding（尾合并）
  → TailDuplicate（尾复制）
  → MachineCopyPropagation
```

晚期尾复制在 `TargetPassConfig::addMachineLateOptimization()` 中加入；如果目标要求结构化控制流（`requiresStructuredCFG()`，例如 NVPTX、R600），它就**不会**运行，因为复制可能让 CFG 变得不可规约或增大体积。

此外，`MachineBlockPlacement` 也会直接使用 `TailDuplicator`，让代码布局和尾复制协同工作，见 4.4 节。

### 4.2 什么时候会触发

`TailDuplicator::tailDuplicateBlocks()` 会跳过入口块，遍历函数中的基本块，并在有变化时反复执行，直到不再变化。后文把当前待复制的共享后继块称为 `TailBB`（Tail Basic Block），把它的前驱称为 `PredBB`。对每个块，判断流程大致是：

```text
对每个块 TailBB:
    IsSimple = isSimpleBB(TailBB)
    if (!shouldTailDuplicate(IsSimple, TailBB))
        跳过

    if (IsSimple)
        duplicateSimpleBB: 只重定向前驱的边
    else
        对每个前驱 PredBB:
            if (canTailDuplicate(PredBB, TailBB))
                复制 TailBB 的指令
```

`isSimpleBB()` 决定走哪条路径，`shouldTailDuplicate()` 做通用代价检查，`canTailDuplicate()` 是普通尾巴对每个前驱的额外检查。

#### 4.2.1 简单尾巴：只改边，不复制代码

```cpp
bool TailDuplicator::isSimpleBB(MachineBasicBlock *TailBB) {
  if (TailBB->succ_size() != 1)
    return false;
  if (TailBB->pred_empty())
    return false;
  MachineBasicBlock::iterator I = TailBB->getFirstNonDebugInstr(true);
  if (I == TailBB->end())
    return true;
  return I->isUnconditionalBranch();
}
```

翻译成条件：

- 只有一个后继；
- 至少有一个前驱；
- 块里第一条**非调试**指令就是无条件跳转；或者块是空的（只有调试/元数据指令）。

这种块没有任何实际计算，只是一个“跳板”：

```asm
.Ltramp:
  j .Ldest
```

复制它不需要复制这条 `j`，只要把“去 `.Ltramp`”的边改成“去 `.Ldest`”。RISC-V 例子：

```asm
Pred:
  beqz    a0, .Ltramp
  j       .Lother

.Ltramp:
  j       .Ldest
```

重定向后：

```asm
Pred:
  beqz    a0, .Ldest
  j       .Lother
```

注意 `Pred` 有两个后继，但这里仍然安全：**只改了“去 `.Ltramp`”这一条边的目标，没有把任何代码塞进 Pred**，所以另一条边不受影响。这就是“简单尾巴是例外”的含义。

#### 4.2.2 普通尾巴：真正复制指令

如果尾巴块不是简单跳板，就要把它的指令复制到前驱末尾。这时约束会严格很多。

**（1）不能 fallthrough**

`canFallThrough()` 表示块末尾可以自然落到布局上的下一个块。正常模式下直接跳过这种块，原因有三点：

- pass 的目标是消除“跳到尾巴块”的无条件分支；
- 能 fallthrough 的块没有这种跳转可删；
- 复制它还可能打乱布局。

```cpp
if (!LayoutMode && TailBB.canFallThrough())
  return false;
```

RISC-V 例子。TailBB 以 `j` 结尾，不能 fallthrough，可以考虑复制：

```asm
.Ltail:
  addi    a0, a0, 1
  j       .Ldone
```

TailBB 以条件分支结尾，不跳时自然落到布局后继 `.Lnext`，`canFallThrough()` 为真，正常模式下跳过：

```asm
.Ltail:
  addi    a0, a0, 1
  beqz    a0, .Lother
.Lnext:
  ...
```

这里只关心 TailBB 自己的出口；前驱 `PredBB` 的约束是另一条检查，见（7）。

布局模式（`LayoutMode=true`）例外，因为此时块的最终顺序还没定，`canFallThrough()` 的结果不可靠。

**（2）不能是单块自环**

```cpp
if (TailBB.isSuccessor(&TailBB))
  return false;
```

块的后继是自己，复制到自己没有意义，还可能让后续处理陷入循环，所以直接拒绝。

**（3）大小不能超过阈值**

统计时不数 PHI 和 meta 指令，bundle 按 bundle 大小算。

 **meta 指令**是标记为 `MCID::Meta`、不产生可执行机器码的指令，例如 `DBG_VALUE`、`CFI_INSTRUCTION`、`KILL`、`IMPLICIT_DEF`、`EH_LABEL` 等；**bundle** 是 VLIW/GPU 后端把多条必须一起发射的指令打成的包（如 Hexagon），`getBundleSize()` 返回包内真实指令数，所以一个 4 条指令的 bundle 会按 4 计，而不是 1。

| 情况 | 阈值 |
| --- | --- |
| 普通情况 | 2 条指令 |
| `-Os` 或该块被判为冷 | 1 条 |
| 寄存器分配前的间接分支 | 20 条 |
| 寄存器分配后的 computed goto | 至少 10 条 |

为什么只有 2 条？因为复制会增加代码体积，只有**非常小**的尾巴，省下的分支才划算。

RISC-V 的布局模式在 `-O3` 下会把阈值提高到 6（`TailDupAggressiveThreshold`），所以第 5 节的 `if.end` 有 5 条指令时，`-O2` 不复制、`-O3` 会复制。

**（4）不能包含不可复制的指令**

`shouldTailDuplicate()` 会逐条检查 TailBB 的指令：

- `MI.isNotDuplicable()`：例如 Darwin 的 CFI（compact unwind 不能处理多个 prologue），以及目标相关的不可复制指令；
- **convergent 指令**：复制会引入新的控制依赖，语义可能改变；
- **寄存器分配前的 call**：call 是寄存器分配的屏障，复制后可能增加 spill；
- **寄存器分配前的 return**：return 在 PEI 之后可能展开成很多指令，提前复制会严重膨胀；
- `INLINEASM_BR`：复制后插入 COPY 的位置有问题，暂时直接拒绝。

**（5）PHI 爆炸保护**

条件大致是：

```text
寄存器分配前
并且 TailBB 的前驱数 > 16
并且 TailBB 的后继数 > 16
并且 TailBB 或它的后继里存在 PHI
→ 拒绝
```

一个既有大量前驱、又有大量后继、还带 PHI 的块，被复制到所有前驱后，可能让 PHI 的操作数数量爆炸，编译时间和代码体积都失控。寄存器分配后已经没有 PHI，所以不受这条限制。

**（6）子寄存器 PHI 的临时规避**

如果后继 PHI 中，对应 TailBB 的那个操作数带 subreg，就暂时不复制。否则复制可能生成缺少 subreg 的非法操作数，这是一个保守的 workaround。

**（7）前驱约束：为什么前驱只能有一个后继**

这是语义正确性的核心。`canTailDuplicate()` 要求前驱：

- 最多只有一个后继；
- 分支可分析；
- 不是条件分支。

用 RISC-V 看反例：

```asm
Pred:
  bnez    a0, .Ltail
  j       .Lother

.Ltail:
  addi    a0, a0, 1
  ret
```

`Pred` 有两条边：`a0 != 0` 去 `.Ltail`，否则去 `.Lother`。如果把 `.Ltail` 的代码复制进 `Pred`，`addi/ret` 会变成 `Pred` 的尾部代码，两条路径都会经过它，原本去 `.Lother` 的路径就错了。所以这种前驱必须拒绝。

安全的形状是“前驱的所有执行都必然去 TailBB”：

```asm
Pred:
  j       .Ltail        ; 唯一后继是 .Ltail
```

或者：

```asm
Pred:
  addi    a0, a0, 1
  ; 自然 fallthrough 到 .Ltail
.Ltail:
  ...
```

这两种情况下，把 TailBB 的代码内联到前驱末尾是安全的。如果确实只想在条件分支的某一条边上复制，需要先做**边分裂**（split critical edge），插入一个中间块；`TailDuplicator` 这条路径不做这件事。

#### 4.2.3 寄存器分配前后的差别

同样是普通尾巴，pre-RA 和 post-RA 的行为不同：

- **寄存器分配前，非简单块**：
  `shouldTailDuplicate()` 最后会调用 `canCompletelyDuplicateBB()`，要求**所有前驱**都满足“单后继、无条件分支”。只要有一个前驱不满足，整个块就不复制。
- **寄存器分配后**：
  `shouldTailDuplicate()` 返回 true，然后 `tailDuplicate()` 逐个前驱调用 `canTailDuplicate()`，可以只复制给部分前驱，保留 TailBB 给剩下的前驱。

所以同一个块，pre-RA 可能是“全有或全无”，post-RA 可能是部分复制。

回到第 5 节的 RISC-V 例子：`if.end` 有 5 条指令，`-O2` 阈值 2 拒绝，`-O3` 布局阈值 6 通过；前驱 `if.then`、`if.else` 都只有 `if.end` 一个后继，且分支是无条件的，所以两个前驱都能复制。

### 4.3 复制过程

对每个合法前驱，`TailDuplicator::tailDuplicate()` 大致做这些事：

1. 删除前驱末尾的无条件跳转；
2. 把 TailBB 的指令逐条复制到前驱末尾；
3. 复制时给虚拟寄存器换新名字，并处理 PHI：

   ```cpp
   for (MachineInstr &MI : *TailBB) {
     if (MI.isPHI())
       processPHI(&MI, TailBB, PredBB, ...);
     else
       duplicateInstruction(&MI, TailBB, PredBB, ...);
   }
   ```

4. 把需要的 COPY 指令插到前驱的终止指令之前；
5. 更新 CFG：删除前驱到 TailBB 的边，换成 TailBB 的后继；
6. 更新前驱的终止指令，尽量把跳转变成 fallthrough；
7. 如果 TailBB 的所有前驱都被复制完了，删除 TailBB。

寄存器分配前的非简单块要求**所有**前驱都满足条件才复制，否则不做；寄存器分配后可以只复制一部分前驱，保留 TailBB 给剩下的前驱。这样避免了复制到一半时 PHI 变得复杂。

### 4.4 布局驱动的尾复制

所谓“布局驱动”，是指尾复制不是由一个独立 pass 在固定布局上做，而是在 `MachineBlockPlacement` 构造基本块顺序的过程中，根据“复制后能否让热路径 fallthrough”来决定是否复制、复制到哪些前驱。独立 pass 是布局已定后的局部改写；布局驱动则是布局和复制一起决定。

`MachineBlockPlacement` 也持有 `TailDuplicator`，并以布局模式（`LayoutMode=true`）使用它：

- 布局时判断块能否 fallthrough 的信息还不稳定，所以布局模式会忽略部分基于当前布局的判断；
- 它更关注“复制后能否制造更多 fallthrough”；
- 有 profile 数据时，会从热前驱中选择性地复制（`findDuplicateCandidates`），甚至只复制一部分前驱；
- 阈值由 `-tail-dup-placement-threshold` 控制（默认 2）；RISC-V 还会在 `-O3` 下通过 `RISCVInstrInfo::getTailDuplicateSize()` 返回 `TailDupAggressiveThreshold`，通用 RISC-V 的默认值是 6。I-cache 惩罚由 `-tail-dup-placement-penalty` 控制（默认 2%）。

独立 pass 和布局驱动的阈值不是一回事：独立 pass 的 `-tail-dup-size` 默认仍是 2；RISC-V 的 6 只用于布局阶段。

注意布局模式的关注点和独立 pass 不完全一样：独立 pass 主要处理单后继、以无条件跳转结尾的尾巴块；布局驱动则可能复制有多个后继的块，用来改善热路径的布局。

## 五、RISC-V 上的真实例子

`llvm/test/CodeGen/RISCV/riscv-tail-dup-size.ll` 正好展示了 RISC-V 的阈值差异。IR 简化后是：

```llvm
entry:
  %cmp = icmp sgt i32 %n, 0
  br i1 %cmp, label %if.then, label %if.else

if.then:
  %va = load i32, ptr @a
  %mul = mul nsw i32 %va, %n
  br label %if.end

if.else:
  %vb = load i32, ptr @b
  %div = sdiv i32 %vb, %n
  br label %if.end

if.end:
  %phi = phi i32 [ %mul, %if.then ], [ %div, %if.else ]
  %vc = load i32, ptr @c
  %add = add nsw i32 %phi, -1
  %arg = mul i32 %add, %vc
  %ret = tail call i32 @foo(i32 %arg)
  ret i32 %ret
```

`if.end` 是一个典型的共享尾巴，包含 5 条机器指令：`lui`、`lw`、`addi`、`mulw`、`tail foo`。

`-O2` 时，RISC-V 的布局尾复制阈值是 2，`if.end` 太大，不复制：

```asm
# %bb.0: # %entry
  sext.w  a1, a0
  blez    a1, .LBB0_2
# %bb.1: # %if.then
  lui     a1, %hi(a)
  lw      a1, %lo(a)(a1)
  mul     a0, a1, a0
  j       .LBB0_3
.LBB0_2: # %if.else
  lui     a1, %hi(b)
  lw      a1, %lo(b)(a1)
  divw    a0, a1, a0
.LBB0_3: # %if.end
  lui     a1, %hi(c)
  lw      a1, %lo(c)(a1)
  addi    a0, a0, -1
  mulw    a0, a0, a1
  tail    foo
```

`-O3` 时，RISC-V 的 `TailDupAggressiveThreshold` 默认是 6，`if.end` 被复制到两个前驱：

```asm
# %bb.0: # %entry
  sext.w  a1, a0
  blez    a1, .LBB0_2
# %bb.1: # %if.then
  lui     a1, %hi(a)
  lw      a1, %lo(a)(a1)
  mul     a0, a1, a0
  lui     a1, %hi(c)
  lw      a1, %lo(c)(a1)
  addi    a0, a0, -1
  mulw    a0, a0, a1
  tail    foo
.LBB0_2: # %if.else
  lui     a1, %hi(b)
  lw      a1, %lo(b)(a1)
  divw    a0, a1, a0
  lui     a1, %hi(c)
  lw      a1, %lo(c)(a1)
  addi    a0, a0, -1
  mulw    a0, a0, a1
  tail    foo
```

两个分支各自带着完整的尾巴，原来的 `.LBB0_3` 共享块消失；代价是 `if.end` 的代码出现两份。

测试用 `-tail-dup-placement-threshold=2` 和 `=6` 分别模拟这两种阈值，验证了上面的差异。

另一个 RISC-V 测试 `redundant-copy-from-tail-duplicate.ll` 关注尾复制之后的 COPY 清理：尾复制可能在前驱中留下多余的 `mv`。这个测试来自提交 `[RISCV][MCP] Remove redundant move from tail duplication`，用来确认 MachineCopyPropagation 能清掉这种冗余拷贝。

## 六、如何观察和调参

观察 early pass 之后的 Machine IR：

```bash
llc -mtriple=riscv64 -mattr=+m -O2 \
    -stop-after=early-tailduplication input.ll -o -
```

观察 late pass：

```bash
llc -mtriple=riscv64 -mattr=+m -O2 \
    -stop-after=tailduplication input.ll -o -
```

查看统计信息（需要带统计支持的构建）：

```bash
llc -mtriple=riscv64 -mattr=+m -stats input.ll -o /dev/null 2>&1 | grep -i tail
```

打开调试输出（需要 assertions 构建）：

```bash
llc -mtriple=riscv64 -mattr=+m -debug-only=tailduplication input.ll -o /dev/null
```

常用参数：

| 参数 | 作用 |
| --- | --- |
| `-tail-dup-size=N` | 允许复制的最大指令数，默认 2 |
| `-tail-dup-indirect-size=N` | 寄存器分配前间接分支块的上限，默认 20 |
| `-tail-dup-pred-size=N` | 前驱数量上限，默认 16 |
| `-tail-dup-succ-size=N` | 后继数量上限，默认 16 |
| `-tail-dup-limit=N` | 最多复制多少个尾巴 |
| `-disable-early-taildup` | 关闭寄存器分配前的尾复制 |
| `-disable-tail-duplicate` | 关闭寄存器分配后的尾复制 |
| `-tail-dup-placement-threshold=N` | 布局驱动的复制阈值，默认 2 |
| `-tail-dup-placement-aggressive-threshold=N` | `-O3` 下的激进阈值，默认 4 |
| `-tail-dup-placement-penalty=N` | 布局复制的 I-cache 惩罚百分比，默认 2 |

这些选项大多是 hidden 的，但 `llc` 仍然可以解析。

RISC-V 的 `RISCVInstrInfo::getTailDuplicateSize()` 在 `-O2` 返回 2，在 `-O3` 返回 `TailDupAggressiveThreshold`（通用 RISC-V 的默认值是 6）。这个值只影响布局驱动的尾复制；独立 pass 仍使用 `-tail-dup-size` 的默认值 2。

复现第 5 节的例子，可以直接用测试文件：

```bash
llc -mtriple=riscv64 -mattr=+m -O2 \
    llvm/test/CodeGen/RISCV/riscv-tail-dup-size.ll -o o2.s
llc -mtriple=riscv64 -mattr=+m -O3 \
    llvm/test/CodeGen/RISCV/riscv-tail-dup-size.ll -o o3.s

diff -u o2.s o3.s
grep -c "tail foo" o2.s   # O2: 1
grep -c "tail foo" o3.s   # O3: 2
```

也可以用 `-tail-dup-placement-threshold` 强制阈值：

```bash
llc -mtriple=riscv64 -mattr=+m -O2 -tail-dup-placement-threshold=6 \
    llvm/test/CodeGen/RISCV/riscv-tail-dup-size.ll -o - | grep -c "tail foo"
```

## 七、注意事项

1. **默认只复制非常小的块**
   `-tail-dup-size=2` 意味着绝大多数块都不会被复制。它优化的是“共享的跳板/尾巴”，不是随便复制大段代码。

2. **体积敏感时更保守**
   `-Os` 下阈值降到 1 条指令；因为复制至少要用一条分支的代价去换。

3. **寄存器分配前避免 call/return**
   call 会形成寄存器分配屏障，复制后可能增加 spill；return 在 PEI 之后可能展开成大量指令，提前复制会严重膨胀。

4. **convergent 指令不能复制**
   复制 convergent 指令会引入新的控制依赖，破坏语义；`shouldTailDuplicate` 会直接拒绝。

5. **结构化控制流目标会关掉晚期尾复制**
   NVPTX、R600 等设置 `requiresStructuredCFG()` 的后端不运行 `TailDuplicatePass`，避免复制破坏结构化 CFG 或增大体积。

6. **PHI 和子寄存器有额外限制**
   前驱/后继过多时可能产生大量 PHI；带 subreg 的 PHI 目前有临时规避。这些限制都写在 `shouldTailDuplicate()` 里。

7. **尾复制与尾合并的冲突是有意安排的**
   `BranchFolding` 先按体积合并，`TailDuplicate` 再按热度拆开。两者由不同的阈值和 profile 驱动，最终是代码体积与执行效率的折中。

## 八、小结

- **尾复制**：把多个前驱共享的小尾巴块复制到各前驱，删除跳转、制造 fallthrough。
- 它是 **Machine IR 层** 的优化，在寄存器分配前后各有一个 pass；`MachineBlockPlacement` 也会调用同一个复制引擎。
- 触发条件严格：块要小、要能以无条件跳转结尾、前驱要单后继、不能有 convergent/call/return 等障碍。
- 收益是更少的分支和更好的布局；代价是代码体积、I-cache 和可能的寄存器压力。
- 它和**尾合并**方向相反，LLVM 通过“先合并、后复制”在体积和性能之间做权衡。

## 九、参考资料

- LLVM 源码：
  - `llvm/lib/CodeGen/TailDuplication.cpp`
  - `llvm/include/llvm/CodeGen/TailDuplication.h`
  - `llvm/lib/CodeGen/TailDuplicator.cpp`
  - `llvm/include/llvm/CodeGen/TailDuplicator.h`
  - `llvm/lib/CodeGen/MachineBlockPlacement.cpp`
  - `llvm/lib/CodeGen/TargetPassConfig.cpp`
  - `llvm/include/llvm/Passes/CodeGenPassBuilder.h`
- RISC-V 后端：
  - `llvm/lib/Target/RISCV/RISCVInstrInfo.cpp`（`getTailDuplicateSize()`）
  - `llvm/lib/Target/RISCV/RISCVProcessors.td`（`TailDupAggressiveThreshold`）
- LLVM 测试：
  - `llvm/test/CodeGen/RISCV/riscv-tail-dup-size.ll`
  - `llvm/test/CodeGen/RISCV/redundant-copy-from-tail-duplicate.ll`