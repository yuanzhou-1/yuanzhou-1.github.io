---
title: SIMT 分歧与 SIMD 掩码：从 warp divergence 到 RISC-V RVV
date: 2026-12-01 14:00:00
categories:
  - 编译器
tags:
  - LLVM
  - RISC-V
  - SIMT
  - GPU
  - 分歧分析
---

SIMT 的核心假设是：一组线程（warp/wavefront）在**收敛**状态下执行同一条指令，每个 lane 用自己的数据。

但真实程序里总会有条件分支、循环和提前退出。不同线程可能走不同路径，这就是 **SIMT 分歧（divergence）**：

> 一个 warp 里的线程，因为条件不同而不再执行相同的指令流。

分歧不是错误，但它会降低 warp 的利用率。硬件需要把不同路径串行化，而编译器需要静态分析哪些值、哪些分支可能发散。

这篇文章以 **RISC-V RVV** 的显式向量/掩码模型为主线，并用 NVIDIA、AMD 的 SIMT 模型做对比，讲清楚：

1. SIMT 分歧在硬件上怎么处理；
2. RISC-V RVV 为什么没有“warp 分歧”，而是用 mask；
3. LLVM 的 `UniformityAnalysis` 如何分析 GPU 分歧；
4. 如何观察分歧、如何在 RISC-V 上写掩码向量代码。

<!-- more -->

---

## 一、SIMT 分歧是什么

### 1.1 收敛与分歧

一个 NVIDIA warp 有 32 个线程，AMD wavefront 有 64 或 32 个 lane。收敛时：

- 所有 active thread 的逻辑 PC 相同；
- 硬件取一条指令，所有 lane 用自己的寄存器执行；
- 没有额外的掩码切换。

一旦条件依赖于 per-thread 数据：

```cuda
int i = blockIdx.x * blockDim.x + threadIdx.x;
if (i % 2 == 0)
  c[i] = a[i] * 2;
else
  c[i] = a[i] + 1;
```

分歧是指控制流不同，同一个 warp 里，偶数线程走 `then`，奇数线程走 `else`。硬件不能同时取两条指令，只能把两条路径**串行化**：

```text
then 段：偶数 lane active，奇数 lane masked
else 段：奇数 lane active，偶数 lane masked
```

每一段只有一部分 lane 有效，这就是分歧的代价。


## 二、硬件怎么处理 SIMT 分歧

### 2.1 Active mask 与路径串行化

硬件为每个 warp 维护一个 **active mask**（执行掩码）。遇到分歧分支时：

1. 计算条件，得到满足条件的 lane 集合；
2. 用 mask 只让一部分 lane 执行 `then`；
3. 再让另一部分 lane 执行 `else`；
4. 在**重汇合点**恢复完整 mask。

这就是“两条路径串行执行”的硬件含义：warp 发射两段指令流，但每个 lane 只在自己那条路径上 active。

### 2.2 SIMT stack

为了知道“另一条路径从哪里继续”和“什么时候重汇合”，GPU 通常维护一个 **SIMT stack**：

- 分歧分支：push 一个条目，记录重汇合 PC、active mask 等；
- 路径执行完：pop 条目，切换到另一条路径；
- 重汇合点：恢复之前的 mask。

传统 GPU 常把**直接后支配点（immediate post-dominator）**当作重汇合点；循环、不可规约控制流需要更复杂的处理。

### 2.3 Volta 与 AMD wavefront

NVIDIA Volta 之后引入了 **Independent Thread Scheduling**：

- 每个线程有独立的 PC 和调用栈；
- 分歧路径可以更细粒度地交错；
- 但 warp 仍然是发射单位，分歧仍然有代价。

AMD 的 wavefront 模型类似：用 exec mask 管理 active lane，分歧分支需要保存/恢复执行掩码；不同代际的 wavefront 宽度和调度细节不同。

## 三、RISC-V RVV：用掩码而不是 warp 分歧

### 3.1 RVV 的 mask 与 VL

RISC-V 的 V 扩展（RVV）是**显式 SIMD**，没有 warp、没有 SIMT stack、也没有 per-thread PC。

RVV 用：

- `vsetvli` 设置 `vl`、SEW、LMUL 和 `ta`/`ma`；
- `v0` 作为掩码寄存器；
- masked 指令用 `v0.t` 控制哪些 lane 生效；
- `vmerge`/`vcompress` 等指令做选择/压缩。

例如：

```asm
vsetvli a3, a2, e32, m1, ta, ma
vle32.v v8, (a0)
vmsgt.vx v0, v8, zero        ; v0 = (a[i] > 0)
vmul.vx v9, v8, 2
vadd.vi v10, v8, 1
vmerge.vvm v8, v10, v9, v0   ; mask ? mul : add
vse32.v v8, (a1)
```

这里没有“先执行 then、再执行 else”的分支串行化：两条计算都可以为所有 lane 发射，最后用 mask 选择。被 mask 关闭的 lane 不写回结果。

### 3.2 两种写法：masked 指令与 select

RVV 上处理条件通常有两种写法：

**（1）masked 指令**

```asm
vmsgt.vx v0, v8, zero
vmul.vx v9, v8, 2, v0.t      ; 只有 mask 为真的 lane 写 v9
vadd.vi v10, v8, 1           ; 另一条路径
```

**（2）全量计算 + merge**

```asm
vmsgt.vx v0, v8, zero
vmul.vx v9, v8, 2
vadd.vi v10, v8, 1
vmerge.vvm v8, v10, v9, v0
```

两种写法都没有 SIMT 的“路径串行化 + 重汇合”，但代价不同：

- masked 指令可能仍然占用向量 ALU 的发射槽；
- merge 写法会计算两条路径，适合两条路径都很短的情况；
- 如果条件非常不均匀，GPU 的 SIMT 分歧可能只执行实际走到的路径，而 RVV 可能要为所有 lane 付出两条路径的代价。

### 3.3 RVV 与 SIMT 的代价对比

| 维度 | SIMT（NVIDIA/AMD） | RISC-V RVV |
| --- | --- | --- |
| 控制流 | 每个线程有逻辑 PC | 统一向量 PC |
| 分歧处理 | active mask + 路径串行化 + 重汇合 | mask + select/masked 指令 |
| 分歧代价 | 两条路径串行，lane 利用率下降 | 可能两条路径都计算，或 masked 执行 |
| 尾部 | 线程/边界判断 | `vl` 控制，`ta` 处理尾部 |
| 栈 | SIMT stack | 无 SIMT stack |

所以：

> **SIMT 的分歧是“控制流分歧”，RVV 的 mask 是“数据级谓词”。**

RVV 没有“warp divergence analysis”这个层次；它更需要的是向量化分析、mask 分析和 VL/LMUL 代价模型。

## 四、编译器为什么要做分歧/一致性分析

GPU 编译器需要静态地知道：

- 哪些值是 warp-uniform（所有 lane 相同）；
- 哪些分支条件可能发散；
- 哪些 join 点的 phi 会因为控制分歧而变成发散；
- 哪些循环的出口是发散的（temporal divergence）。

有了这些信息，编译器可以：

- 对 **uniform branch** 使用普通标量分支，避免 SIMT stack push 和 mask 切换；
- 对 divergent branch 使用 SIMT 控制流；
- 决定哪些值可以放在 scalar/SGPR 域，哪些必须放在 vector/VGPR 域；
- 为 divergent `i1` 选择 lane mask 表示；
- 在 phi lowering 时正确合并 lane mask；
- 避免把 convergent 操作搬到错误的分歧上下文中。

在 LLVM 里，这套分析叫 **UniformityAnalysis**（历史上也叫 DivergenceAnalysis）。

RISC-V 后端没有 warp/SIMT 这一层，所以它不走“warp 分歧分析”这条路；RVV 的分歧等价物是 mask 和 `vl`，由向量化/代价模型处理。

## 五、LLVM 的 UniformityAnalysis

### 5.1 固定点迭代

核心源码：

- `llvm/include/llvm/ADT/GenericUniformityInfo.h`
- `llvm/include/llvm/ADT/GenericUniformityImpl.h`
- `llvm/lib/Analysis/UniformityAnalysis.cpp`（IR 层）
- `llvm/lib/CodeGen/MachineUniformityAnalysis.cpp`（Machine IR 层）

算法从“所有值和所有控制流都是 uniform”开始：

1. 从分歧源开始，把某些值标记为 divergent；
2. 沿 def-use 链传播：指令的某个操作数 divergent，结果通常也 divergent；
3. 对分歧控制流做 **sync dependence** 分析：分歧分支的 join 点上的 phi 会变成 divergent；
4. 处理循环出口，标记 **temporal divergence**；
5. 反复迭代，直到不再变化。

核心查询：

```cpp
bool isDivergent(Value *V);          // 值在定义点是否可能发散
bool isUniform(Value *V);            // 是否证明 uniform
bool isDivergentUse(const Use &U);   // 使用点是否发散
bool hasDivergentTerminator(Block *B);
```

`isDivergent` 是 **may-analysis**：返回 true 表示“可能发散”，不保证一定发散；返回 false 才是“证明 uniform”。

### 5.2 分歧源从哪来

分歧源由目标后端通过 `TargetTransformInfo::getInstructionUniformity()` 定义：

| `InstructionUniformity` | 含义 |
| --- | --- |
| `Default` | 结果 uniform 当且仅当所有操作数 uniform |
| `AlwaysUniform` | 结果永远 uniform |
| `NeverUniform` | 结果永远可能发散 |

NVPTX 的典型分歧源：

- `threadIdx.x/y/z`；
- `__device__` 函数的参数保守视为 divergent；
- kernel 参数、blockIdx 等通常是 uniform。

AMDGPU 类似：workitem id 是 divergent，workgroup id 等通常是 uniform；后端用 divergence 信息选择 SALU/VALU、scalar/vector 分支。

### 5.3 Sync dependence 与 temporal divergence

先理解 **join 点**：它是控制流重新汇合的基本块，通常有多个前驱。最典型的菱形：

```text
        entry
        /   \
     then   else
        \   /
        join
```

SSA 在 join 点用 φ 合并不同路径的值：

```llvm
join:
  %c = phi i32 [ %a, %then ], [ %b, %else ]
```

SIMT 硬件也在 join 点重汇合分歧路径，恢复完整 active mask。

**Sync dependence：汇合时选哪个值取决于分歧路径**

这里的 sync 不是内存同步，也不是 `__syncthreads`，而是指分歧路径在 join 点**重新同步/重汇合**。

```cuda
int c = a;
if (threadIdx.x < 5)
  c = b;
return c;
```

SSA 在 join 点会变成：

```llvm
join:
  %c = phi i32 [ %a, %entry ], [ %b, %then ]
```

即使 `%a`、`%b` 本身是 uniform，`%c` 仍然是 **divergent**：线程有没有进入 `if`，决定了 `%c` 取 `%a` 还是 `%b`。这不是数据依赖，而是控制依赖——φ 的值取决于“线程走了哪条路径”。

对比 uniform 分支：如果条件是 `n < 0` 且 `n` 是 uniform，所有线程走同一条路径，join 点的 φ 仍然是 uniform，不会产生 sync dependence。

LLVM 的 `SyncDependenceAnalysis`（SDA）会从 divergent branch 出发，找到路径重新汇合的 join 块，并把其中的 φ 标记为 divergent。

**Temporal divergence：不同 lane 的迭代进度不同**

```cuda
int x = 0;
for (int i = 0; i < threadIdx.x; ++i)
  x += i;
use(x);
```

不同 lane 的 trip count 不同：`threadIdx.x == 2` 执行 2 次迭代，`threadIdx.x == 10` 执行 10 次。到达 `use(x)` 时，不同 lane 的 `x` 是不同迭代次数的结果，所以 `x` 是 divergent 的。

硬件上，早退出的 lane 会被 mask 掉、等待其他 lane 继续执行；warp 的循环一直执行到所有 active lane 退出，然后重汇合。LLVM 会识别带 divergent exit 的循环，把循环出口处的相关值标记为 divergent。

**三者对比**

| 概念 | 触发条件 | 例子 | 结果 |
| --- | --- | --- | --- |
| join 点 | 多条控制流路径汇合 | 菱形汇合、循环头 | φ 合并不同路径的值 |
| sync dependence | join 点的选择依赖 divergent 分支 | `c = a; if (tid < 5) c = b;` | φ 即使操作数 uniform 也 divergent |
| temporal divergence | 循环 trip count/退出因 lane 而异 | `for (i=0; i<tid; ++i) x += i;` | 循环出口的值 divergent |

一句话：

> **join 是“路径汇合的地方”；sync dependence 是“汇合时选哪个值取决于分歧路径”；temporal divergence 是“不同 lane 到达同一点时迭代进度不同”。**

## 六、典型例子

### 6.1 Uniform branch

```llvm
define i32 @uniform_branch(i32 %a, i32 %b) {
entry:
  %cmp = icmp slt i32 %a, %b
  br i1 %cmp, label %t, label %f

t:
  %x = add i32 %a, %b
  br label %m

f:
  %y = sub i32 %a, %b
  br label %m

m:
  %phi = phi i32 [ %x, %t ], [ %y, %f ]
  ret i32 %phi
}
```

如果 `%a`、`%b` 都是 uniform，`%cmp` 也是 uniform：整个 warp 走同一条路径，控制流不发散。GPU 后端可以使用普通标量分支，不需要 SIMT stack。

### 6.2 Sync dependence

```llvm
bb1:
  %tid = call i32 @llvm.nvvm.read.ptx.sreg.tid.y()
  %cond = icmp slt i32 %tid, 5
  br i1 %cond, label %bb2, label %bb3

bb2:
  br label %bb3

bb3:
  %c = phi i32 [ %a, %bb1 ], [ %b, %bb2 ]
  ret i32 %c
```

`%a`、`%b` 本身是 uniform，但 `%c` 是 **divergent**：走 `bb2` 还是 `bb1` 取决于 `%tid`，不同 lane 在 `bb3` 看到的 `%c` 不同。

### 6.3 混合：发散区域里的 uniform 值

```cuda
int c = 0;
if (threadIdx.x >= 5) {   // divergent
  c = (n < 0 ? a : b);    // n 是 uniform，所以这里的 c 仍然 uniform
}
// 经过外层 join 后，c 变成 divergent
return c;
```

- 内层 `(n < 0 ? a : b)` 的条件是 uniform，所以在该区域内 `c` 仍然是 uniform；
- 外层 join 的 phi 合并了“没有进入 if 的 0”和“进入 if 的 c”，而进入与否依赖 `threadIdx.x`，所以最终 `c` 是 divergent。

### 6.4 Temporal divergence

```cuda
int x = 0;
for (int i = 0; i < threadIdx.x; ++i)
  x += i;
use(x);
```

不同 lane 的 trip count 不同。到达 `use(x)` 时，不同 lane 的 `x` 是不同迭代次数的结果——这就是 temporal divergence。

### 6.5 RISC-V 的掩码对照

同样的条件计算在 RVV 上不需要线程级重汇合：

```asm
vsetvli a3, a2, e32, m1, ta, ma
vle32.v v8, (a0)
vmsgt.vx v0, v8, zero
vmul.vx v9, v8, 2
vadd.vi v10, v8, 1
vmerge.vvm v8, v10, v9, v0
vse32.v v8, (a1)
```

没有 SIMT stack，也没有“两条路径串行执行”的线程 PC；mask 直接决定每个 lane 取哪个结果。

## 七、分歧分析驱动的优化

### 7.1 Uniform branch 的标量化

如果条件被证明 uniform，GPU 后端可以：

- 使用普通标量分支，而不是 SIMT 控制流；
- 避免 push/pop SIMT stack；
- 避免对 mask 做不必要的保存/恢复；
- 让 SALU 而不是 VALU 处理相关计算。

AMDGPU 会做 scalar 分支与 vector 分支、SALU 与 VALU 的选择；NVPTX 也会利用 uniform 信息简化控制流。

### 7.2 Divergence-driven instruction selection

AMDGPU 有大量 divergence-driven 指令选择逻辑：同一个 IR 操作，如果操作数是 uniform，可以选择 SALU 指令；如果是 divergent，则必须选择 VALU 指令。

### 7.3 Divergent i1 与 lane mask

在 SIMT 机器上，一个 `i1` 在语义上是“每个线程一个布尔值”：

- **uniform i1**：所有线程相同，可以放在一个标量寄存器/条件码里；
- **divergent i1**：不同线程不同，不能用一个标量寄存器表示。

`divergent i1` 的常见表示是 **lane mask**：一个 bit 对应一个 lane。例如 4 个 lane：

```text
lane:      0  1  2  3
p (bb1):   1  0  1  0   -> mask 0b0101
q (bb2):   0  1  0  1   -> mask 0b1010

c = phi(p, q)
  lane 从 bb1 来 -> 取 p 的 bit
  lane 从 bb2 来 -> 取 q 的 bit
  -> 结果是 p/q 按 lane 合并
```

于是：

- `and i1` -> mask 按位与；
- `or i1` -> 按位或；
- `xor/not i1` -> 按位异或/取反；
- `phi i1` -> 按路径合并 mask；
- `br i1 %c` -> 用 mask 更新 exec mask，决定哪些 lane 走哪条路径。

`AMDGPUGlobalISelDivergenceLowering` 和 `SILowerI1Copies` 做的就是这类 lowering：在 GlobalISel 或 SDAG 路径上，把 divergent i1 phi/COPY 变成 lane mask 的 phi/按位操作，并处理 temporal divergence。

对比 RISC-V RVV：RVV 的 mask 是显式向量值（`v0` 或虚拟 mask 寄存器），不是“每个线程一个 i1”的 SIMT 表示；两者在“用 bit 表示 lane 条件”上相似，但执行模型不同。

### 7.4 RISC-V 的 masked vectorization

RVV 上条件计算通常由向量化 pass 生成：

- `llvm.masked.load/store`；
- VP intrinsic（`llvm.vp.*`）；
- mask 比较指令（`vmsgt` 等）；
- `vmerge` / `vcompress`。

RISC-V 没有 SIMT 的 lane mask lowering，但有类似的 mask 寄存器/虚拟向量 mask 处理。

### 7.5 Convergent 操作

warp 内的 shuffle、ballot、barrier 等操作，正确性依赖于“哪些线程一起执行”。例如：

```cuda
if (threadIdx.x < 16) {
  __syncthreads();   // 只有部分线程到达 barrier：未定义/可能死锁
}
```

这类操作叫 **convergent**：它们进行的是“内存模型之外”的线程间通信/同步，参与线程集合会被控制流隐式影响。常见的例子包括：

- warp/subgroup 的 shuffle、ballot、broadcast；
- barrier / `__syncthreads`；
- 需要屏幕空间导数或 subgroup 通信的 texture sample 等操作。

LLVM 用两层机制约束：

- **`convergent` 属性**：标记函数或调用点，告诉优化器不要把它搬到会改变参与线程集合的位置，例如不要下沉进分歧分支、不要随意复制或跨控制流移动；
- **convergence control token**：`llvm.experimental.convergence.entry` / `.anchor` / `.loop` 产生 token，convergent 调用通过 `convergencectrl` bundle 绑定到 token，精确表达“这次执行属于哪次收敛执行”。

示意：

```llvm
%anchor = call token @llvm.experimental.convergence.anchor()
%ballot = call i64 @subgroupBallot(i1 true) [ "convergencectrl"(token %anchor) ]
```

（`@subgroupBallot` 是文档里的示意名，具体名字由目标后端决定，例如 NVVM 的 shuffle/barrier intrinsic。）

**分歧分析 vs convergent**：

| | 分歧分析 | convergent |
| --- | --- | --- |
| 性质 | 静态 may-analysis | 语义/正确性约束 |
| 回答 | 哪些值/分支可能 divergent | 哪些操作不能改变参与线程集合 |
| 作用 | 指导优化（SALU/VALU、uniform branch） | 禁止会破坏收敛语义的变换 |

分歧分析说“这个分支可能 uniform”，并不等于“可以随便移动 barrier/shuffle”；`convergent` 是硬约束。

RISC-V RVV 没有 SIMT 的 warp 级 shuffle/barrier；它的 mask 是显式向量值，通常不涉及这种 convergent 语义。

## 八、如何观察

### 8.1 GPU 的 UniformityAnalysis

对 NVPTX/AMDGPU IR：

```bash
opt -passes='print<uniformity>' -disable-output diverge.ll
```

输出形如：

```text
UniformityInfo for function 'uniform_branch':
ALL VALUES UNIFORM
```

或者：

```text
UniformityInfo for function 'sync':
DIVERGENT:   %cond =
DIVERGENT:   br i1 %cond,
DIVERGENT:   %c =
```

调试输出（需要 assertions 构建）：

```bash
opt -passes='print<uniformity>' -debug-only=uniformity -disable-output diverge.ll
```

相关测试：

- `llvm/test/Analysis/UniformityAnalysis/NVPTX/diverge.ll`
- `llvm/test/Analysis/UniformityAnalysis/AMDGPU/`

### 8.2 RISC-V 的向量化观察

```bash
opt -mtriple=riscv64 -mattr=+v \
    -passes=loop-vectorize \
    -S add.ll -o -
```

查看汇编：

```bash
llc -mtriple=riscv64 -mattr=+v add.ll -o -
```

Clang remarks：

```bash
clang --target=riscv64 -march=rv64gcv -O3 \
  -Rpass=loop-vectorize -c add.c
```

RISC-V 相关测试：

- `llvm/test/Transforms/LoopVectorize/RISCV/`
- `llvm/test/CodeGen/RISCV/rvv/`

## 九、如何减少分歧

### 9.1 把 uniform 分支提到外面

如果条件只依赖 blockIdx、kernel 参数等 uniform 值，把它放到外层，避免 per-lane 分支。

### 9.2 用 predication / select 代替短分支

两条路径都很短时，可以用 select 或谓词执行，避免真正的分支分歧。代价是两条路径的指令都会发射。

### 9.3 调整数据布局

让同一个 warp 的线程处理性质相近的数据，避免一半线程走快路径、一半走慢路径；RVV 上也可以通过 mask/数据布局减少无效 lane。

### 9.4 用 warp 协作算法

扫描、归约等操作用 warp 级 shuffle/ballot，而不是让每个线程独立做分支很多的循环。

### 9.5 避免发散循环

不同 lane 的 trip count 不同会导致 temporal divergence。可以让 trip count 变成 uniform，或者用固定长度 + 谓词处理尾部。

### 9.6 接受分歧

有些分歧是算法固有的。强行消除可能增加指令数、寄存器压力或损失并行度，需要和 occupancy、指令数、访存一起权衡。

## 十、常见误解

**“分歧分析的结果是运行时一定会分歧。”**

不是。它是静态 may-analysis：`isDivergent` 表示“可能发散”，`isUniform` 才是“证明 uniform”。

**“uniform 值的使用点一定 uniform。”**

不一定。`isDivergentUse` 单独查询：一个 uniform 值在分歧控制流区域内使用，使用点可能是 divergent 的。

**“Volta 之后没有分歧了。”**

Independent Thread Scheduling 让线程 PC 更独立，但 warp 仍然是发射单位，分歧仍然要串行化路径、浪费 lane。

**“RVV 也有 warp 分歧分析。”**

RVV 是显式 SIMD，没有 warp/thread PC/SIMT stack；它处理的是 mask、VL、LMUL 和向量化代价，不是 GPU 的 warp divergence。

**“分歧分析就是 convergent 属性。”**

不是。分歧分析是静态 uniform/divergent 推断；`convergent` 是 IR 语义约束，防止优化破坏 warp 级操作的执行集合。

## 十一、总结

- SIMT 分歧是 warp 内线程走了不同控制流；硬件用 active mask、SIMT stack、重汇合来处理。
- GPU 编译器用 **UniformityAnalysis** 静态推断哪些值和分支是 uniform/divergent；分歧控制流会产生 **sync dependence**，循环出口会产生 **temporal divergence**。
- 分歧分析驱动 uniform branch 标量化、divergence-driven instruction selection、lane mask lowering 和 convergent 操作处理。
- RISC-V RVV 是显式 SIMD：没有 warp 分歧，而是用 mask、`vl`、`vmerge`/masked 指令处理按 lane 的条件；代价模型关注 `vsetvli`、LMUL、尾部和寄存器压力。
- 减少分歧的手段：提升 uniform 分支、predication、数据布局、warp 协作算法、避免发散循环；RVV 上则通过 mask/尾部和 LMUL 调优。

## 十二、参考资料

- LLVM, *Uniformity Analysis*：
  - `llvm/include/llvm/ADT/GenericUniformityInfo.h`
  - `llvm/include/llvm/ADT/GenericUniformityImpl.h`
  - `llvm/lib/Analysis/UniformityAnalysis.cpp`
  - `llvm/lib/CodeGen/MachineUniformityAnalysis.cpp`
- LLVM 测试：
  - `llvm/test/Analysis/UniformityAnalysis/NVPTX/diverge.ll`
  - `llvm/test/Analysis/UniformityAnalysis/AMDGPU/`
- RISC-V 向量：
  - `llvm/docs/RISCV/RISCVVectorExtension.rst`
  - `llvm/lib/Target/RISCV/RISCVISelLowering.cpp`
  - `llvm/lib/Target/RISCV/RISCVInstrInfoV.td`
  - `llvm/test/Transforms/LoopVectorize/RISCV/`
  - `llvm/test/CodeGen/RISCV/rvv/`
- LLVM 文档：
  - *Convergent Operations*：<https://llvm.org/docs/ConvergentOperations.html>
  - LLVM LangRef（`convergent`、convergence control）：<https://llvm.org/docs/LangRef.html>
- NVIDIA, *CUDA C++ Programming Guide*：<https://docs.nvidia.com/cuda/cuda-c-programming-guide/>
- LLVM AMDGPU 使用文档：<https://llvm.org/docs/AMDGPUUsage.html>
- RISC-V Vector Extension 规范：<https://github.com/riscv/riscv-v-spec>