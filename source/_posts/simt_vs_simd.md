---
title: SIMD 与 SIMT：从向量指令到 GPU 线程束
date: 2026-11-27 12:00:00
categories:
  - 编译器
tags:
  - SIMD
  - SIMT
  - GPU
  - LLVM
  - 并行计算
---

数据并行是同一套操作作用到大量数据上。SIMD 和 SIMT 是两种把数据并行暴露给硬件的方式：

> **SIMD 让程序员或编译器显式操作“向量”；SIMT 让程序员写“标量线程”，由硬件把线程组织成 warp/wavefront 一起执行。**

这篇文章先分别讲清楚 SIMD 和 SIMT 的执行模型，再对比它们的控制流、内存、性能和编程方式，最后落到 LLVM 中的向量化与 GPU 后端。

<!-- more -->

---

## 一、SIMD：一条指令，多个数据

SIMD（Single Instruction, Multiple Data）的核心是**向量寄存器**：一个寄存器里装着多个数据元素（lane），一条指令同时作用于这些 lane。

例如 `c[i] = a[i] + b[i]`，在 AVX2 上可以一次处理 8 个 `i32`：

```c
#include <immintrin.h>

void add_i32(int *c, const int *a, const int *b, int n) {
  for (int i = 0; i + 8 <= n; i += 8) {
    __m256i va = _mm256_loadu_si256((const __m256i *)(a + i));
    __m256i vb = _mm256_loadu_si256((const __m256i *)(b + i));
    __m256i vc = _mm256_add_epi32(va, vb);
    _mm256_storeu_si256((__m256i *)(c + i), vc);
  }
  // 处理尾部
}
```

一条 `_mm256_add_epi32` 指令，同时完成了 8 个整数加法。

### 1.1 向量宽度的常见形态

| 架构 | 典型向量宽度 |
| --- | --- |
| SSE | 128 bit（4 × i32） |
| AVX2 | 256 bit（8 × i32） |
| AVX-512 | 512 bit（16 × i32） |
| ARM NEON | 128 bit |
| ARM SVE | 128–2048 bit，可伸缩 |
| RISC-V V | 可伸缩（VLEN） |

固定宽度的 ISA 需要处理“尾部”和掩码；可伸缩向量（SVE、RVV）可以在不重新编译的情况下适配不同硬件宽度，但循环控制和掩码语义更复杂。

### 1.2 控制流：掩码与谓词

SIMD 的 lane 通常没有各自独立的程序计数器。遇到条件分支时，常见做法是：

- 用**掩码寄存器**或谓词寄存器关闭不满足条件的 lane；
- 或者用 blend/select 在两条结果之间选择。

AVX-512 的 `k` 掩码就是典型例子：

```c
__mmask16 mask = _mm512_cmpgt_epi32_mask(va, _mm512_setzero_si512());
vc = _mm512_mask_add_epi32(vc, mask, va, vb);
```

被 mask 关闭的 lane 不参与运算。它等价于“谓词执行”，但不是“每个 lane 有独立的控制流”。

### 1.3 编程方式

CPU 上使用 SIMD 主要有几种方式：

- **Intrinsics**：直接写 `_mm256_*`、`_mm512_*`、`sv*`、`v*` 等内建函数；
- **编译器自动向量化**：LLVM 的 `LoopVectorize`、`SLPVectorizer` 等把标量循环/基本块转成向量指令；
- **OpenMP SIMD**：`#pragma omp simd` 提示编译器向量化；
- **ISPC**：用 SPMD 风格写程序，编译器把它映射到 SIMD。

自动向量化不是万能的：循环携带依赖、别名、未知 trip count、复杂控制流都可能阻止向量化。很多编译器需要运行时别名检查或版本化（vectorized + scalar fallback）。

## 二、SIMT：一条指令，多个线程

SIMT（Single Instruction, Multiple Threads）是 GPU 常用的执行模型。程序员写的是**每个线程的标量代码**，硬件把一组线程组织成 warp（NVIDIA）或 wavefront（AMD），在它们收敛时用一条指令驱动多个线程。

CUDA 里的向量加法：

```cuda
__global__ void add_i32(int *c, const int *a, const int *b, int n) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  if (i < n)
    c[i] = a[i] + b[i];
}
```

启动方式：

```cuda
int threads = 256;
int blocks = (n + threads - 1) / threads;
add_i32<<<blocks, threads>>>(c, a, b, n);
```

每个线程只处理一个 `i`，代码看起来是纯标量的；但硬件会把线程按 warp 分组执行。

### 2.1 Warp / Wavefront

| 厂商 | 线程分组 | 常见宽度 |
| --- | --- | --- |
| NVIDIA | warp | 32 |
| AMD GCN/CDNA | wavefront | 64 |
| AMD RDNA | wavefront | 32（或 64，取决于架构） |

warp 内的线程在**收敛（converged）**状态下执行同一条指令的不同 lane。每个线程仍有自己的寄存器状态和逻辑上的程序计数器。

先拆几个词：

- **thread**：程序员视角的执行上下文，有自己的寄存器、栈和执行位置；
- **lane**：硬件 SIMD 宽度里的一个槽位，warp 的一个 lane 上跑一个 thread；
- **converged**：warp 内所有 active thread 的“逻辑 PC”相同，走同一段代码。

可以把一个 warp 想成一组并排的 lane：

```text
warp（32 个线程）
lane 0:  r0..rN = thread 0 的寄存器
lane 1:  r0..rN = thread 1 的寄存器
...
lane 31: r0..rN = thread 31 的寄存器

指令：ADD r1, r2, r3
→ 每个 lane 用自己的 r2、r3 算自己的 r1
```

硬件只取一条 `ADD` 指令，但每个 lane 用自己的寄存器参与运算。所以是“**同一条指令、不同数据**”，而不是“每个线程各取一条指令”。

“逻辑上的程序计数器”也是同一个意思：收敛时所有线程的 PC 相同，硬件可以只维护一个 warp PC；分歧时线程的 PC 不同，硬件用 active mask 和重收敛机制串行执行不同路径（Volta 之后支持更细粒度的 per-thread PC 调度）。

### 2.2 分歧（Divergence）

SIMT 允许不同线程走不同分支：

```cuda
if (a[i] > 0)
  c[i] = a[i] * 2;
else
  c[i] = a[i] + 1;
```

如果同一个 warp 里一部分线程满足条件、另一部分不满足，硬件不能同时执行两条路径，通常会：

1. 用 active mask 只让满足条件的线程执行 `then` 路径；
2. 再让另一部分线程执行 `else` 路径；
3. 在汇合点重新收敛。

用 4 个 lane 举例（真实 warp 是 32）：

| 路径 | active mask | 实际执行的 lane | 其他 lane |
| --- | --- | --- | --- |
| `then` | `0b0011` | lane 0、1 | lane 2、3 被 mask，不产生效果 |
| `else` | `0b1100` | lane 2、3 | lane 0、1 被 mask，不产生效果 |

每个 lane 只执行自己那条路径；整个 warp 把两条路径各走一遍，所以总共产生两段指令流。

这被称为 **warp divergence**。分歧本身不是错误，但会降低 warp 的利用率：两条路径串行执行，lane 被部分浪费。

有些短分支会被编译器 if-convert 成谓词执行：两条指令都会为所有 lane 发射，但每条指令的谓词只让对应 lane 生效。这同样会浪费 lane，但机制不是 active mask 的分支串行化。

### 2.3 收敛与独立线程调度

传统 GPU（Volta 之前）通常在**直接后支配点（immediate post-dominator）**重新汇合分歧路径，依赖 SIMT stack 等机制。

Volta 之后，NVIDIA 引入了 **Independent Thread Scheduling**：

- 每个线程有独立的程序计数器和调用栈；
- 分歧路径可以更灵活地交错执行；
- 仍然以 warp 为单位发射指令，但“warp 永远 lockstep”不再严格成立。

这不改变 SIMT 的基本事实：硬件仍然按 warp 组织执行，分歧仍然有代价，只是调度粒度更细了。

### 2.4 内存合并（Coalescing）

SIMT 的另一个关键点是内存访问：

- 同一个 warp 的线程如果访问连续地址，硬件可以把它们合并成较少的 memory transaction；
- 如果地址分散，就会产生更多 transaction，带宽利用率下降。

所以 GPU 代码通常要求“相邻线程访问相邻数据”。这和 SIMD 要求“连续向量 load/store”是同一个思想的不同表现。

### 2.5 延迟隐藏

CPU 靠乱序执行、分支预测、缓存和 ILP 隐藏延迟；GPU 主要靠**大量并发 warp**：

- 一个 warp 等待内存时，SM 可以切换到另一个 warp；
- occupancy（活跃 warp 数 / 最大 warp 数）越高，隐藏延迟的能力越强；
- 但 occupancy 受寄存器、shared memory、block 大小等限制。

## 三、核心区别

| 维度 | SIMD | SIMT |
| --- | --- | --- |
| 抽象 | 向量寄存器 + lane | 标量线程 + warp/wavefront |
| 谁负责分组 | 程序员或编译器 | 硬件 |
| 控制流 | 掩码/谓词，lane 通常无独立 PC | 每线程逻辑 PC，分歧路径串行化 |
| 寄存器状态 | 一组向量寄存器 | 每线程独立寄存器 |
| 宽度 | 固定或可伸缩向量长度 | warp/wavefront 宽度由架构决定 |
| 内存 | 连续向量 load/store，gather/scatter | 合并访问（coalescing） |
| 延迟隐藏 | ILP、OoO、cache | 多 warp、occupancy |
| 典型硬件 | CPU SIMD 单元 | GPU SM |
| 编程方式 | intrinsics、自动向量化、ISPC、OpenMP SIMD | CUDA、OpenCL、SYCL、HIP |
| 主要效率问题 | 尾部、对齐、gather/scatter、掩码 | 分歧、occupancy、合并访问 |

一句话概括：

> **SIMD 是“数据被放进向量”，SIMT 是“线程被硬件打包成向量”。**

SIMT 的硬件执行方式仍然是 SIMD 风格的，但它向程序员暴露的是线程抽象，而不是向量类型。

## 四、为什么 GPU 选择 SIMT

GPU 选择 SIMT，而不是让程序员直接写 SIMD，主要有几个原因。

### 4.1 编程生产率

程序员写的是每个线程处理一个元素的标量代码，不需要手动把数据打包成 `<8 x i32>`，也不需要管理向量尾部。硬件负责把相邻线程组合成 warp。

### 4.2 允许分歧

真实程序里经常有条件分支。SIMD 需要把分支改写成掩码或 select；SIMT 允许线程直接走不同路径，硬件用 active mask 和重收敛来处理，代价是利用率下降。

### 4.3 可扩展性

同一份 CUDA 代码可以运行在不同 warp 宽度、不同 SM 配置的 GPU 上。硬件隐藏了向量宽度，软件不需要针对每种宽度重新编译。

### 4.4 资源与延迟隐藏

每个线程有独立寄存器，SM 可以同时驻留大量 warp。一个 warp 停等内存时，切换到另一个 warp，从而隐藏长延迟。这是 GPU 吞吐优先设计的基础。

不过，SIMT 并没有让程序员完全摆脱 SIMD 思维：

- 相邻线程要尽量访问连续地址（coalescing）；
- 要尽量减少 warp 分歧；
- 要控制寄存器和 shared memory，保持足够的 occupancy；
- 要保证有足够的并行度。

## 五、代码对比

### 5.1 标量循环

```c
for (int i = 0; i < n; ++i)
  c[i] = a[i] + b[i];
```

### 5.2 CPU SIMD（AVX2）

```c
for (int i = 0; i + 8 <= n; i += 8) {
  __m256i va = _mm256_loadu_si256((const __m256i *)(a + i));
  __m256i vb = _mm256_loadu_si256((const __m256i *)(b + i));
  _mm256_storeu_si256((__m256i *)(c + i), _mm256_add_epi32(va, vb));
}
```

### 5.3 GPU SIMT（CUDA）

```cuda
__global__ void add_i32(int *c, const int *a, const int *b, int n) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  if (i < n)
    c[i] = a[i] + b[i];
}
```

### 5.4 ISPC：SPMD 风格的 SIMD

```ispc
export void add_i32(uniform int c[], uniform int a[],
                    uniform int b[], uniform int n) {
  foreach (i = 0 ... n)
    c[i] = a[i] + b[i];
}
```

ISPC 用 `foreach` 表达“每个 program instance 处理一个元素”，编译器把它映射到 CPU SIMD。它介于 SIMD 和 SIMT 之间：

- 编程风格像 SIMT/SPMD；
- 执行模型是 CPU SIMD；
- 用 mask 处理分歧。

## 六、性能关注点

### 6.1 SIMD 侧

- **向量宽度利用率**：是否吃满 128/256/512 bit，还是只用了低半部分；
- **尾部处理**：`n` 不是向量宽度整数倍时的 scalar/掩码尾部；
- **对齐**：对齐 load/store 通常更快；
- **gather/scatter**：非连续访问在 SIMD 上代价高；
- **掩码**：AVX-512 的 mask 很自然，AVX2 常需要 blend，额外指令；
- **自动向量化条件**：别名、trip count、循环携带依赖、复杂控制流；
- **寄存器压力**：宽向量会占用更多寄存器，可能降低频率或导致 spill。

### 6.2 SIMT 侧

- **分歧**：warp 内分支越多，串行化越严重；
- **occupancy**：活跃 warp 是否足够隐藏延迟；
- **coalescing**：相邻线程是否访问相邻地址；
- **同步**：`__syncthreads`、barrier 会阻塞整个 block；
- **寄存器/shared memory 限制**：占用越多，可驻留 warp 越少；
- **warp 效率**：active lane / 总 lane。

### 6.3 共同点

两者最终都受**内存带宽**和**算术强度**约束。即使向量化或 SIMT 并行做得很好，如果数据供不上，性能仍然上不去。

## 七、LLVM 中的 SIMD 与 SIMT

### 7.1 SIMD：LLVM IR 的向量类型与向量化 pass

LLVM IR 直接支持固定长度向量：

```llvm
%sum = add <8 x i32> %a, %b
```

也支持可伸缩向量（SVE、RVV 等）：

```llvm
%sum = add <vscale x 4 x i32> %a, %b
```

相关源码：

- `llvm/lib/Transforms/Vectorize/LoopVectorize.cpp`
- `llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp`
- `llvm/lib/Transforms/Vectorize/VPlan.cpp`
- `llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp`

相关 pass 名字：

- `loop-vectorize`
- `slp-vectorizer`
- `load-store-vectorizer`

LLVM 还提供了 masked load/store、gather/scatter 和向量归约等 intrinsic，例如 `llvm.masked.load`、`llvm.masked.gather`、`llvm.vector.reduce.add`。

### 7.2 SIMT：GPU 后端

SIMT 在 LLVM 中主要体现为 GPU 后端：

- `llvm/lib/Target/NVPTX/`
- `llvm/lib/Target/AMDGPU/`

每种 GPU 有自己的地址空间、warp/wavefront 约定、特殊寄存器和 intrinsic。一个 CUDA kernel 在 LLVM IR 里仍然是一堆标量线程代码；warp 是硬件执行时的分组，不是 LLVM IR 里的向量类型。

在更高层，MLIR 提供了：

- `vector` dialect：显式向量运算；
- `gpu` dialect：grid/block/thread 抽象；
- 以及到 NVVM、ROCDL、SPIR-V 的转换路径。

这也体现了 SIMD 与 SIMT 的分层：**SIMD 是向量抽象，SIMT 是线程/执行抽象，二者可以在不同 IR 层表达。**

## 八、常见误解

**“SIMT 就是 SIMD 加线程。”**

不完全是。SIMT 的硬件执行确实有 SIMD 风格，但它还包含：

- 每个线程独立的寄存器状态；
- 动态 active mask；
- 分歧路径的串行化与重收敛；
- 内存合并；
- 以 warp 为单位的调度。

这些是单纯 SIMD 抽象里没有的。

**“warp 永远 lockstep。”**

Volta 之前大体如此；Volta 之后的 Independent Thread Scheduling 允许更细粒度的线程调度。但 warp 仍然是发射单位，分歧仍然有代价。

**“SIMD 不能有分支。”**

SIMD 可以用掩码/谓词处理分支，AVX-512 甚至提供了很自然的 mask 寄存器。只是它没有“每个 lane 独立 PC”的任意控制流。

**“GPU 不需要关心向量化。”**

SIMT 隐藏了显式向量类型，但 warp 效率仍然取决于：

- 相邻线程是否访问连续内存；
- warp 内是否分歧；
- occupancy 是否足够。

所以 GPU 程序员仍然需要“像 SIMD 一样思考”。

## 九、总结

- **SIMD**：一条指令作用于多个 lane，程序员/编译器显式使用向量；控制流靠掩码/谓词；典型于 CPU。
- **SIMT**：程序员写标量线程，硬件把线程组织成 warp/wavefront 一起执行；控制流靠 active mask 和重收敛；典型于 GPU。
- SIMT 的硬件执行是 SIMD 风格的，但抽象层次不同：**SIMD 向量化数据，SIMT 向量化线程**。
- 两者的性能关注点相通：连续访问、减少无效 lane、控制寄存器压力、保证足够并行度。

理解这两者的区别，有助于判断一段代码应该用 CPU 向量化、GPU kernel，还是用 ISPC 这类 SPMD-on-SIMD 的方案。
