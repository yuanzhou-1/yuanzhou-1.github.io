---
title: SIMD 向量化：从 RISC-V RVV 看编译器如何生成向量指令
date: 2026-11-30 10:00:00
categories:
  - 编译器
tags:
  - LLVM
  - RISC-V
  - SIMD
  - 向量化
  - 编译器优化
---

SIMD 向量化的目标很直接：把“每次处理一个元素”的标量循环，改写成“每次处理一组元素”的向量指令。

在 RISC-V 上，这套能力来自 **V 扩展（RVV）**。例如：

```c
for (int i = 0; i < n; ++i)
  c[i] = a[i] + b[i];
```

向量化后，核心代码会变成：

```asm
vsetvli a3, a2, e32, m1, ta, ma
vle32.v v8, (a1)
vle32.v v9, (a0)
vadd.vv v8, v8, v9
vse32.v v8, (a4)
```

一条 `vadd.vv` 同时完成多个 `i32` 的加法，具体处理多少个元素由 `vsetvli` 设置的 `vl` 决定。

这篇文章讲清楚三件事：SIMD 向量化的基本概念、LLVM 如何判断并生成向量化代码、在 RISC-V 上如何观察和手动控制。

<!-- more -->

---

## 一、什么是向量化

### 1.1 从标量迭代到向量迭代

标量循环每次处理一个元素：

```c
for (int i = 0; i < n; ++i)
  c[i] = a[i] + b[i];
```

向量化之后，循环的“一步”处理一组元素：

```c
for (int i = 0; i < n; i += vl) {
  // 一次 load 一组 a[i..i+vl)
  // 一次 add
  // 一次 store 到 c[i..i+vl)
}
```

固定宽度 SIMD 的 `vl` 是编译期常量；RVV 的 `vl` 由 `vsetvli` 在运行时决定，编译器用**可伸缩向量**（scalable vector）来描述这种宽度未知的向量。

### 1.2 RVV 的几个关键词

| 概念 | 含义 |
| --- | --- |
| `VLEN` | 一个向量寄存器的位数，例如 128/256/1024，对编译器是未知常量 |
| `SEW` | 元素宽度（e8/e16/e32/e64） |
| `LMUL` | 寄存器组倍数（m1/m2/m4/m8，及分数 mf2/mf4/mf8） |
| `VL` | 一条向量指令实际处理的元素数，由 `vsetvli` 设置 |

LLVM 用 `<vscale x n x ty>` 表示 RVV 向量，其中 `vscale = VLEN / 64`：

- `ty` 对应 SEW；
- `n` 对应 LMUL；
- `<vscale x 2 x i32>` 对应 SEW=32、LMUL=1；
- `<vscale x 4 x i32>` 对应 LMUL=2。

`vsetvli` 的语义可以概括为：

```text
vl = min(AVL, VLMAX)
VLMAX = (VLEN / SEW) * LMUL
```

其中 AVL 是程序希望处理的元素数。

### 1.3 尾部处理

RVV 的 `vsetvli` 可以把 `vl` 设置成小于 `VLMAX`，所以一次向量指令可以处理“不满一个向量”的尾部：

- 尾部元素不参与运算（`ta` tail agnostic）；
- 循环可以直接按 `vl` 前进，不必单独写标量尾部。

LLVM 也可能根据 LMUL 和代价模型生成标量尾声，或者使用 EVL/尾折叠（`llvm.experimental.get.vector.length` + VP load/store）来处理尾部。

## 二、向量化的三种方式

### 2.1 编译器自动向量化

程序员写普通循环，编译器自动识别并生成向量指令。这是最常见的方式，也是本文重点。

LLVM 的自动向量化由几个 pass 分工完成，下一章会展开。

### 2.2 RVV intrinsics

直接使用 RISC-V 向量内建函数：

```c
#include <riscv_vector.h>

void add_i32(int *c, const int *a, const int *b, size_t n) {
  size_t vl = vsetvl_e32m1(n);
  vint32m1_t va = vle32_v_i32m1(a, vl);
  vint32m1_t vb = vle32_v_i32m1(b, vl);
  vint32m1_t vc = vadd_vv_i32m1(va, vb, vl);
  vse32_v_i32m1(c, vc, vl);
}
```

这段代码只演示一个向量块；完整循环需要按 `vl` 前进并处理剩余元素。

### 2.3 OpenMP SIMD / pragma

也可以给编译器提示：

```c
#pragma omp simd
for (int i = 0; i < n; ++i)
  c[i] = a[i] + b[i];
```

需要 `-fopenmp-simd`。

Clang 还支持：

```c
#pragma clang loop vectorize(enable)
for (int i = 0; i < n; ++i)
  c[i] = a[i] + b[i];
```

## 三、LLVM 的向量化

LLVM 的自动向量化主要由几个 pass 完成：

| Pass | 作用 |
| --- | --- |
| `LoopVectorize` | 循环向量化 |
| `SLPVectorizer` | 基本块内的 SLP 向量化 |
| `LoadStoreVectorizer` | 合并连续的 load/store |
| `VectorCombine` | 组合/扩展部分向量操作 |

### 3.1 LoopVectorize：循环向量化

`LoopVectorize` 负责把循环的多次迭代打包成向量迭代。核心源码：

- `llvm/lib/Transforms/Vectorize/LoopVectorize.cpp`
- `llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp`
- `llvm/lib/Analysis/LoopAccessAnalysis.cpp`
- `llvm/lib/Transforms/Vectorize/VPlan.h` / `VPlanRecipes.cpp` / `VPlanTransforms.cpp`

它主要分为三个阶段：合法性检查、代价模型、生成向量 IR。

**（1）合法性检查**

一个循环要向量化，通常需要满足：

- **没有无法处理的循环携带依赖**：

  ```c
  a[i] = a[i - 1] + 1;   // 通常不能直接向量化
  ```

  真正的循环携带依赖不能靠运行时检查解决，通常只能重构算法（例如改成前缀和）。

- **内存访问可以被证明安全**：

  ```c
  for (int i = 0; i < n; ++i)
    c[i] = a[i] + b[i];  // c 可能和 a/b 重叠
  ```

  如果编译器无法证明 `c` 不和 `a`、`b` 重叠，它可能生成运行时别名检查、versioning，或者放弃向量化。

  用 `__restrict` / `restrict` 可以帮助消除别名：

  ```c
  void add(int *__restrict c, const int *__restrict a,
           const int *__restrict b, int n) {
    for (int i = 0; i < n; ++i)
      c[i] = a[i] + b[i];
  }
  ```

- **控制流可以处理**：

  ```c
  c[i] = a[i] > 0 ? a[i] * 2 : a[i] + 1;
  ```

  LLVM 会尝试把 `if` 转成向量 select 或 masked 操作（if-conversion）。如果控制流太复杂，向量化会失败或变得不划算。

- **归约和归纳变量可识别**：

  ```c
  sum += a[i];
  ```

  会被识别成向量归约。浮点归约通常需要允许重排（fast-math），否则严格的浮点顺序会阻止向量化。归纳变量 `i` 本身不是障碍，LLVM 会为它生成向量归纳变量。

- **其他限制**：trip count 需要可分析，或能通过运行时检查处理；循环体里的函数调用需要可内联、可向量化，或者有向量库版本；数据类型需要能放进向量寄存器；不能有不可向量化的副作用。

对 RISC-V 来说，RVV 的 masked/VP 操作让 `if` 和尾部更容易表达，但 gather/scatter 和复杂控制流仍然要看代价。

**（2）代价模型**

“能向量化”不等于“值得向量化”。`LoopVectorizationCostModel` 会结合 `TargetTransformInfo` 估算：

- 不同 `VF` / `UF` / LMUL 下的指令数；
- 向量指令和标量指令的相对代价；
- `vsetvli`、标量尾声、EVL 尾折叠的开销；
- 运行时别名检查的开销；
- shuffle、gather/scatter、masked 操作；
- 寄存器压力和代码体积。

在 RVV 上，VF 以 `vscale` 为单位；实际每轮处理多少个元素，还要看运行时 `vl`。`RISCVTargetTransformInfo` 会参与 VF/LMUL 选择和成本估算；`--riscv-v-register-bit-width-lmul=1|2|4|8` 可以限制/指定 LMUL。

代价模型不是“越宽越好”：

- 更宽的 LMUL 会增加寄存器压力（RVV 只有 32 个向量寄存器）；
- `vsetvli` 本身有开销，短循环可能不划算；
- gather/scatter 可能比标量访问更贵；
- 别名检查在短循环里可能占主导；
- 标量尾声/尾折叠可能抵消主循环的收益。

如果向量化不划算，代价模型可以选择 `VF=1`，也就是**不向量化**。

**（3）VPlan 与代码生成**

`LoopVectorize` 的大致流程是：

```text
Loop
  → 合法性检查（依赖、别名、控制流、归约、归纳变量）
  → 代价模型选择 VF/UF/LMUL
  → 构建 VPlan（recipe 化）
  → VPlan 变换/优化
  → 生成向量 IR（target-independent scalable vector）
  → RISC-V 后端 lowering 到 vsetvli/vle/vadd/vse
```

VPlan 是 LLVM 表示向量化计划的中间结构，相关源码在：

- `llvm/lib/Transforms/Vectorize/VPlan.h`
- `llvm/lib/Transforms/Vectorize/VPlanRecipes.cpp`
- `llvm/lib/Transforms/Vectorize/VPlanTransforms.cpp`
- `llvm/lib/Transforms/Vectorize/VPRecipeBuilder.h`

生成的向量 IR 是目标无关的，例如：

```llvm
%va = load <vscale x 2 x i32>, ptr %gep.a, align 4
%vb = load <vscale x 2 x i32>, ptr %gep.b, align 4
%vc = add <vscale x 2 x i32> %va, %vb
store <vscale x 2 x i32> %vc, ptr %gep.c, align 4
```

具体的 `vsetvli`、LMUL、寄存器分配，由 RISC-V 后端决定。

### 3.2 SLPVectorizer：基本块向量化

`SLPVectorizer` 面向基本块内的独立标量指令：

```c
a[0] = b[0] + c[0];
a[1] = b[1] + c[1];
a[2] = b[2] + c[2];
a[3] = b[3] + c[3];
```

它可以把这四条独立的加法打包成一条向量加法。SLP 和 LoopVectorize 是互补的：

- LoopVectorize 处理循环的跨迭代并行；
- SLP 处理同一基本块内的指令级并行。

此外：

- `LoadStoreVectorizer` 合并相邻的多个 load/store；
- `VectorCombine` 组合、扩展、折叠部分向量操作。

它们不负责完整的循环向量化，但会改善向量化前后的 IR。

### 3.3 RISC-V 后端如何落地

LoopVectorize 输出的是目标无关的可伸缩向量 IR：

- `<vscale x n x ty>` 中，`ty` 对应 SEW，`n` 对应 LMUL；
- `vscale = VLEN / 64`；
- `<vscale x 2 x i32>` 对应 SEW=32、LMUL=1。

RISC-V 后端负责：

- 选择最终的 LMUL；
- 生成 `vsetvli`，设置 `vl`、SEW、LMUL 和 `ta`/`ma`；
- 决定尾部策略：标量尾声，或者 EVL/VP intrinsic 的尾折叠；
- 把可伸缩向量 IR lowering 成 `vle*.v` / `vadd.vv` / `vse*.v`。

相关源码：

- `llvm/lib/Target/RISCV/RISCVTargetTransformInfo.cpp`
- `llvm/lib/Target/RISCV/RISCVISelLowering.cpp`
- `llvm/lib/Target/RISCV/RISCVInstrInfoV.td`
- `llvm/docs/RISCV/RISCVVectorExtension.rst`

## 四、一个 RISC-V 例子

### 4.1 C 源码

```c
void add(int *__restrict c, const int *__restrict a,
         const int *__restrict b, int n) {
  for (int i = 0; i < n; ++i)
    c[i] = a[i] + b[i];
}
```

### 4.2 向量化后的 IR（简化）

以 SEW=32、LMUL=1 为例，核心循环大致是：

```llvm
vector.ph:
  %vscale = call i64 @llvm.vscale.i64()
  %vf = mul i64 %vscale, 2
  br label %vector.body

vector.body:
  %index = phi i64 [ 0, %vector.ph ], [ %index.next, %vector.body ]
  %gep.a = getelementptr inbounds i32, ptr %a, i64 %index
  %gep.b = getelementptr inbounds i32, ptr %b, i64 %index
  %gep.c = getelementptr inbounds i32, ptr %c, i64 %index

  %va = load <vscale x 2 x i32>, ptr %gep.a, align 4
  %vb = load <vscale x 2 x i32>, ptr %gep.b, align 4
  %vc = add <vscale x 2 x i32> %va, %vb
  store <vscale x 2 x i32> %vc, ptr %gep.c, align 4

  %index.next = add i64 %index, %vf
  %cmp = icmp eq i64 %index.next, %n.vec
  br i1 %cmp, label %middle.block, label %vector.body
```

这是简化示意，省略了 `n.vec` 的计算、尾部/EVL 处理和中间块。

### 4.3 RISC-V 汇编

后端会 lowering 成 RVV 指令：

```asm
.LBB0_1:
  vsetvli  a3, a2, e32, m1, ta, ma   ; a3 = 本轮处理的元素数
  vle32.v  v8, (a1)
  vle32.v  v9, (a0)
  vadd.vv  v8, v8, v9
  vse32.v  v8, (a4)

  sub      a2, a2, a3
  slli     a3, a3, 2
  add      a0, a0, a3
  add      a1, a1, a3
  add      a4, a4, a3
  bnez     a2, .LBB0_1
```

一条 `vadd.vv` 处理 `vl` 个 `i32`；`vsetvli` 根据剩余元素数动态设置 `vl`。实际编译器输出还会包含 preheader、寄存器分配和可能的 LMUL 调整，这里只保留核心形态。

## 五、如何观察和控制

### 5.1 Clang 优化备注

```bash
clang --target=riscv64 -march=rv64gcv -O3 \
  -Rpass=loop-vectorize \
  -Rpass-missed=loop-vectorize \
  -Rpass-analysis=loop-vectorize \
  -c add.c
```

- `-Rpass=loop-vectorize`：成功时打印；
- `-Rpass-missed=loop-vectorize`：失败时打印原因；
- `-Rpass-analysis=loop-vectorize`：打印分析细节。

### 5.2 用 opt 直接跑

```bash
opt -mtriple=riscv64 -mattr=+v \
    -passes=loop-vectorize \
    -S add.ll -o -
```

只跑 SLP：

```bash
opt -mtriple=riscv64 -mattr=+v \
    -passes=slp-vectorizer -S add.ll -o -
```

### 5.3 控制 LMUL

```bash
opt -mtriple=riscv64 -mattr=+v \
    -passes=loop-vectorize \
    --riscv-v-register-bit-width-lmul=1 \
    -S add.ll -o -
```

可以尝试 `lmul=1/2/4/8`，观察生成的可伸缩向量类型和 `vsetvli` 序列。

### 5.4 pragma 与关闭向量化

```c
#pragma clang loop vectorize(enable)
for (int i = 0; i < n; ++i)
  c[i] = a[i] + b[i];
```

关闭自动向量化：

```bash
clang --target=riscv64 -march=rv64gcv -O2 \
  -fno-vectorize -fno-slp-vectorize -c add.c
```

### 5.5 相关测试

- `llvm/test/Transforms/LoopVectorize/RISCV/lmul.ll`
- `llvm/test/Transforms/LoopVectorize/RISCV/tail-folding-*.ll`
- `llvm/test/Transforms/LoopVectorize/RISCV/reductions.ll`
- `llvm/test/CodeGen/RISCV/rvv/`

## 六、性能注意

- **内存带宽**：memory-bound 循环的向量化收益可能有限；
- **`vsetvli` 开销**：短循环里，设置向量长度的成本可能超过收益；
- **LMUL 选择**：更宽的 LMUL 不一定更快，可能增加寄存器压力；
- **尾部/尾折叠**：标量尾声或 EVL 处理都有成本；
- **gather/scatter**：非连续访问可能比标量还慢；
- **别名检查**：运行时 alias check 在短循环里可能很贵。

正确做法是：看 remarks 确认是否向量化、看汇编确认 `vsetvli`/`vle`/`vadd`/`vse` 的形态、跑 benchmark 确认是否真的更快。

## 七、总结

- SIMD 向量化把标量循环改写成“一次处理一组元素”的向量循环。
- RVV 用 `VLEN`、`SEW`、`LMUL`、`VL` 描述向量执行；LLVM 用 `<vscale x n x ty>` 表示可伸缩向量。
- LoopVectorize 做合法性检查、代价模型和向量 IR 生成；SLP 处理基本块内并行。
- RISC-V 后端把可伸缩向量 IR lowering 成 `vsetvli`/`vle*.v`/`vadd.vv`/`vse*.v`。
- 观察手段：Clang 的 `-Rpass`、`opt -passes=loop-vectorize`、`--riscv-v-register-bit-width-lmul`。

## 八、参考资料

- RISC-V Vector Extension 规范：<https://github.com/riscv/riscv-v-spec>
- LLVM, *RISC-V Vector Extension*：`llvm/docs/RISCV/RISCVVectorExtension.rst`
- LLVM, *Auto-Vectorization in LLVM*：<https://llvm.org/docs/Vectorizers.html>
- LLVM LangRef（可伸缩向量）：<https://llvm.org/docs/LangRef.html>
- LLVM 源码：
  - `llvm/lib/Transforms/Vectorize/LoopVectorize.cpp`
  - `llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp`
  - `llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp`
  - `llvm/lib/Target/RISCV/RISCVTargetTransformInfo.cpp`
  - `llvm/lib/Target/RISCV/RISCVISelLowering.cpp`
  - `llvm/lib/Target/RISCV/RISCVInstrInfoV.td`
- RVV intrinsics 文档：<https://github.com/riscv-non-isa/rvv-intrinsic-doc>