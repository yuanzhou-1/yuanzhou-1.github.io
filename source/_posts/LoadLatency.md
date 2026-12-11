---
title: 访存延迟为什么是变长的？从真实硬件到指令调度机器模型
date: 2026-12-08 10:00:00
categories:
  - 编译器
tags:
  - RISC-V
  - NVIDIA
  - LLVM
  - 指令调度
  - 机器模型
  - 访存延迟
  - 计算机体系结构
---

“访存延迟其实是变长的，但指令调度写机器模型时又会看到固定 latency。”

这句话容易让人困惑：既然真实访存延迟是变长的，为什么编译器机器模型还在用固定值？

核心答案是：**它们用的是不同层次的抽象。**

- 真实硬件：访存延迟是一个分布，受 cache、TLB、DRAM、竞争等影响；
- 编译器机器模型：用固定 latency 做编译期可计算的调度启发式，它不是性能预测器。

这篇文章把这两个层次拆开，重点讲清楚：**指令调度里的 `LoadLatency` 到底代表什么，为什么它可以是一个固定值，以及什么时候不能相信它。**

<!-- more -->

---

## 一、先分清两种“延迟”

“延迟”这个词在不同语境下不是一回事。

| 层次 | 含义 | 是否固定 |
| --- | --- | --- |
| 真实硬件 | 一次 load 从发射到数据可用的实际周期数 | 变长，有分布 |
| 编译器机器模型 | 调度器用来计算依赖距离的 latency | 固定，按指令/微架构分类 |

两者的目的不同：

- 真实硬件关心“这次访问到底要多久”；
- 编译器关心“指令应该排成什么顺序，才能少停顿”。

同样，**机器模型里的固定 latency 也不代表硬件真实延迟**。

---

## 二、真实访存延迟为什么是变长的

### 2.1 Cache 命中层次不同

一次 load 可能命中：

- L1 D-cache；
- L2；
- L3；
- DRAM；
- 甚至需要从其他核/其他 GPU 的内存空间取数据。

不同层次的延迟相差很大。典型量级是：

- L1 命中：几个周期；
- L2：十几个到几十个周期；
- DRAM：几百个周期；
- GPU 全局内存：几百个周期量级，具体取决于架构和访问模式。

这里的数字只是量级，不同 RISC-V 核、不同 NVIDIA GPU 的差异很大。

### 2.2 即使都是“L1 命中”，也可能不同

除了 hit/miss，还有：

- TLB 命中还是 page walk；
- bank/channel 冲突；
- DRAM row buffer 命中还是换行；
- 访存队列是否拥塞；
- 其他核/其他 warp 是否在抢带宽；
- store buffer、writeback、cache 一致性流量；
- 预取是否及时。

所以同一个 `lw` 指令，在程序不同时刻可能对应不同的周期数。真实延迟是一个**分布**，而不是一个常数。

### 2.3 延迟和吞吐要分开

访存还有一个容易混淆的点：

- **延迟**：一次访问多久返回；
- **吞吐/带宽**：单位时间能完成多少次访问。

DRAM 的延迟可能很高，但如果多个访问可以重叠（MLP，memory-level parallelism），吞吐仍然可以很高。

指令调度关心的是“消费者要等多久”，但真正决定程序性能的往往是“有没有足够的独立访存重叠起来”。

---

## 三、指令调度为什么也需要固定 latency

### 3.1 编译器不知道运行时的 cache 状态

编译器在编译期无法知道：

- 这次 load 会命中 L1 还是 DRAM；
- 当时其他线程/其他核在干什么；
- 数据是否在 cache 里；
- TLB 是否命中。

但调度器又必须做决定：

- 这条 load 和它的消费者之间要不要插指令？
- 插几条？
- 会不会因此增加寄存器压力？
- 要不要为了隐藏延迟而重排？

举个具体例子：

```asm
lw   a0, 0(s0)
add  a1, a0, a2
```

调度器看到的是 `lw` 和 `add`。它不知道 `0(s0)` 这次是 L1 命中还是 cache miss，只能按机器模型里的 `LoadLatency` 决定要不要在中间插指令。

- 如果模型是 4 个周期，插两三条无关指令就够了；
- 如果真实延迟是 200 个周期，插几条通常远远不够，需要更多独立工作、预取或并发；
- 顺序核会实打实地停；乱序核/GPU 可以用其他指令或 warp 吸收。

所以编译器做的是“按预期延迟优化”，不是“保证没有停顿”。

### 3.2 机器模型是“调度启发式”

LLVM 的 `SchedModel` 给每条指令或每类指令一个 latency 和资源占用。调度器用它计算：

- 依赖边的延迟；
- 节点的 critical path / height / depth；
- 指令何时可以发射；
- 资源是否冲突。

更具体地说，`TargetSchedModel` 会把一条 `MachineInstr` 映射到某个 sched class，然后查：

- 写延迟（write latency）；
- 读前递（read advance）；
- 功能单元和占用周期；
- 发射宽度。

这些值通常来自微架构手册、厂商调优或基准测试。同一个 ISA 的不同 CPU，`SchedModel` 可能完全不同。

关键是：它回答的是“在这个模型下，哪条指令先发更好”，不是“真实硬件一定会花多少周期”。

### 3.3 Latency、Throughput、Resources 不是一回事

机器模型里至少有三个不同维度：

| 维度 | 含义 | 例子 |
| --- | --- | --- |
| Latency | 生产者到消费者的依赖延迟 | load-to-use、除法结果 |
| Throughput | 单位时间能发射多少条 | 每个周期 2 条 ALU |
| Resources | 用哪些端口/功能单元/队列 | LSU、乘法器、发射槽 |

一条除法指令可能：

- latency 很高，比如 20 个周期；
- 但 throughput 很好，比如每 4 个周期就能接受一条新除法。

如果只看 latency，会以为除法很可怕；实际上如果有多条独立除法，它们可以流水起来。

所以调度器不能只建模“延迟”，还要建模“吞吐”和“资源”。LLVM 的 `MCSchedModel` 里对应有：

- `LoadLatency`、`HighLatency`；
- `IssueWidth`；
- `MicroOpBufferSize`；
- 每个 sched class 的 `ResourceCycles`。

`MicroOpBufferSize` 还能告诉调度器目标是不是乱序：

```cpp
bool isOutOfOrder() const { return MicroOpBufferSize > 1; }
```

乱序核可以用窗口吸收延迟，调度器不必像顺序核那样激进地填槽。

### 3.4 固定 latency 与真实延迟的偏差

固定 latency 和真实延迟的偏差，会以不同方式影响调度：

| 模型估计 | 顺序核 | 乱序核 / GPU |
| --- | --- | --- |
| 偏低 | 运行时出现 load-use 停顿 | OoO 窗口或 warp 切换可以吸收一部分 |
| 偏高 | 过度拉开指令，增加寄存器压力和代码体积 | 可能限制调度自由度，但不一定伤性能 |
| 接近 | 调度和硬件行为比较匹配 | 影响较小，硬件本来就能动态调整 |

这里有一个重要区别：

- 在带硬件互锁（interlock）的通用 CPU 上，latency 估错通常只影响性能，不影响正确性；硬件会检测冒险并停顿。
- 在 VLIW 或没有硬件互锁的静态调度机器上，latency 模型可能影响正确性：编译器必须按模型插入足够的 NOP 或安排槽位，估低了可能读到旧值。

RISC-V 和 NVIDIA GPU 都有硬件冒险处理/动态调度机制，所以 `LoadLatency` 主要是性能参数；但写 VLIW 后端时，必须把 latency 当作正确性约束的一部分。

---

## 四、LLVM 里的 `LoadLatency`

### 4.1 `LoadLatency` 的定义

LLVM 的 `MCSchedModel` 里有：

```cpp
// LoadLatency is the expected latency of load instructions.
unsigned LoadLatency;
static const unsigned DefaultLoadLatency = 4;
```

源码：

- `llvm/include/llvm/MC/MCSchedule.h`

注意注释用的是 **expected latency**（期望延迟），不是“真实延迟”，也不是“最坏延迟”。

`LoadLatency` 还是一个 fallback。`TargetInstrInfo::defaultDefLatency` 的逻辑大致是：

```cpp
if (DefMI.isTransient())
  return 0;
if (DefMI.mayLoad())
  return SchedModel.LoadLatency;
if (isHighLatencyDef(DefMI.getOpcode()))
  return SchedModel.HighLatency;
return 1;
```

也就是说：

- 任何 `mayLoad` 的指令，在没有更具体的 sched class latency 时，默认用 `LoadLatency`；
- 高延迟指令（例如除法）用 `HighLatency`；
- 其他指令默认 1。

默认值 4 只是通用 fallback，不代表某个具体硬件的真实 load 延迟。

### 4.2 SchedModel 如何表达一条指令

机器模型不是只有一个 `LoadLatency` 数字。LLVM 的 sched class 里还有更细的信息。

#### 写延迟

```cpp
struct MCWriteLatencyEntry {
  int16_t Cycles;
  uint16_t WriteResourceID;
};
```

- `Cycles`：这个定义的延迟；
- `WriteResourceID`：使用哪个写资源；
- 一条指令可能有多个定义（多个结果），每个定义都有自己的延迟。

#### 读前递

```cpp
struct MCReadAdvanceEntry {
  unsigned UseIdx;
  unsigned WriteResourceID;
  int Cycles;
};
```

`ReadAdvance` 表示某个 use 可以提前读，从而**减少有效 latency**。这通常用来建模前递/旁路：

```text
原始 latency: 4
某个 use 可以提前 1 拍读 → 有效 latency 3
```

#### TableGen 里的表达

目标后端通常用 TableGen 描述：

- `WriteRes`：写延迟和资源；
- `ReadAdvance`：读前递；
- `SchedReadWrite` / `SchedRead` / `SchedWrite`：读写集合；
- 指令到 sched class 的映射：把指令和读写集合关联起来。

这些定义会生成 `MCSchedModel` 里的表，`TargetSchedModel` 查询时使用。

#### 查询接口

- `TargetSchedModel::computeOperandLatency(DefMI, DefOperIdx, UseMI, UseOperIdx)`：按 def/use 对计算有效延迟，**首选**；
- `TargetSchedModel::computeInstrLatency(MI)`：估计整条指令的延迟，适合成本估算；
- `TargetInstrInfo::defaultDefLatency`：没有具体模型时的 fallback。

之所以优先用 `computeOperandLatency`，是因为同一条指令的不同 use 可能有不同的前递延迟，不能只用一个全局数字。

#### 其他字段

`MCSchedModel` 里还有：

| 字段 | 作用 |
| --- | --- |
| `IssueWidth` | 每周期最多发射多少条指令 |
| `MicroOpBufferSize` | 乱序窗口/缓冲大小；大于 1 表示乱序 |
| `MispredictPenalty` | 分支预测失败的典型代价 |
| `HighLatency` | 高延迟指令的 fallback latency |
| `LoadLatency` | load 的 fallback/期望延迟 |

调度器同时使用“延迟、吞吐、资源”三类信息，而不是只看一个 latency。

### 4.3 RISC-V 目标模型里的取值

RISC-V 不同 CPU 的调度模型会设置不同的 `LoadLatency`，例如：

- `RISCVSchedRocket.td`：`LoadLatency = 3`
- `RISCVSchedSiFive7.td`：`LoadLatency = 3`
- `RISCVSchedSiFiveP400.td`：`LoadLatency = 4`，注释是 “Cycles for loads to access the cache”
- `RISCVSchedTTAscalonD8.td`：`LoadLatency = 4`，注释是 “Optimistic load latency”
- `RISCVSchedSpacemitX60.td`：`LoadLatency = 3`，注释是 “worse case: >= 3”

这些注释很能说明问题：

- 有的是“访问 cache 的周期数”；
- 有的是“乐观延迟”；
- 有的是“最坏情况至少 3”。

它们不是同一个东西，但都被压缩成一个用于调度的固定值。

### 4.4 `llvm-mca` 的说明

LLVM 的 `llvm-mca` 文档写得很直接：

> The LSUnit does not know anything about cache hierarchy and memory types.

> For loads, the scheduling model provides an "optimistic" load-to-use latency (which usually matches the load-to-use latency for when there is a hit in the L1D).

也就是说：

- `llvm-mca` 的 load/store 单元不知道 cache 层次；
- 它用的是机器模型里的“乐观 load-to-use latency”；
- 这个值通常对应 **L1D 命中** 的情况；
- 它也不知道 store-to-load forwarding、内存类型等细节。

所以 `llvm-mca` 的输出不是“真实程序在硬件上的周期数”，而是“在这个固定模型下的静态估计”。

相关源码/文档：

- `llvm/docs/CommandGuide/llvm-mca.rst`
- `llvm/include/llvm/MC/MCSchedule.h`
- `llvm/lib/CodeGen/TargetInstrInfo.cpp`

### 4.5 写机器模型时怎么选 `LoadLatency`

写调度模型时，`LoadLatency` 不是“越真实越好”，而是“越适合调度启发式越好”。

实用原则：

- 用目标微架构的 **L1 命中延迟** 作为 load-to-use 基准，不要用 DRAM 延迟；
- 对顺序核可以适当保守，但不要用最坏情况，否则调度器会过度拉开指令、增加寄存器压力；
- 对乱序核，latency 的精确性没那么关键，发射宽度、乱序窗口和寄存器压力更重要；
- 对 VLIW/无互锁机器，latency 可能影响正确性，必须按最坏情况或硬件要求填 NOP；
- 用基准测试校准，而不是凭感觉填数字；
- 记住 `LoadLatency` 是 fallback；如果具体 load 指令有更精确的 sched class，优先使用具体模型。

一句话：

> `LoadLatency` 是给调度器用的“典型 load-to-use 估计”，不是给性能报告用的“真实访存延迟”。

---

## 五、RISC-V 和 NVIDIA 的差异

### 5.1 RISC-V：顺序核更怕 load-use 停顿

在经典 RISC-V 五级顺序流水线里：

```asm
lw   a0, 0(s0)
add  a1, a0, a2
```

load 的数据要到 MEM 阶段结束才可用，`add` 在 EX 就需要它，即使有前递也要停一拍。

如果 load 命中 L1，固定模型里的 3~4 个周期还能描述；如果 miss 到 DRAM，真实延迟可能是几百个周期，指令调度在编译期根本不可能知道。

顺序核能做的：

- 编译器在 load 和 use 之间插无关指令；
- 提前 hoist load；
- 循环展开/软件流水增加 MLP；
- 硬件预取；
- 但无法消除 miss 本身的长延迟。

乱序 RISC-V 核可以用 OoO 窗口吸收一部分延迟，但窗口满了还是会停。

### 5.2 NVIDIA：用 warp 调度隐藏变长延迟

GPU 的全局内存延迟更长、更不确定，但 GPU 的主要手段不是让编译器把单线程指令排得很满，而是：

- 一个 SM 驻留多个 warp；
- warp scheduler 在某个 warp 等待内存时切换到另一个 warp；
- occupancy 足够高时，变长延迟被 TLP 隐藏；
- 最终 SASS 调度由 `ptxas` 完成。

所以 NVIDIA 上“访存延迟变长”并不是靠一个精确的编译期固定值来解决的，而是靠**大量并发 warp** 来吸收。

| 维度 | RISC-V CPU | NVIDIA GPU |
| --- | --- | --- |
| 延迟隐藏 | 编译器调度、前递、OoO、cache | 多 warp、warp scheduler、occupancy |
| 固定模型的作用 | 决定块内指令顺序 | 影响 PTX/SASS 调度，但 TLP 更主导 |
| 访存延迟特点 | L1/L2/DRAM 分层，顺序核容易暴露 | 全局内存延迟高，靠并发隐藏 |
| 最终调度 | 编译器/微架构 | `ptxas` + 硬件 warp scheduler |

---

## 六、总结

- 真实访存延迟是变长的：cache 层次、TLB、DRAM、竞争、队列都会影响它。
- 编译器机器模型用固定 latency 是为了让调度器在编译期可计算；它是启发式，不是性能预测。
- LLVM 的 `LoadLatency` 注释是 “expected latency”，RISC-V 模型里常见值是 2~4，很多注释直接写着 “optimistic” 或 “access the cache”。
- `llvm-mca` 不知道 cache 层次，使用的是乐观的 L1D 命中延迟。
- RISC-V 顺序核更依赖静态调度，但也无法消除 cache miss；NVIDIA GPU 主要靠 warp 调度和 occupancy 隐藏变长延迟。
- 在带硬件互锁的机器上，**固定 latency 通常只影响性能，不影响正确性**；VLIW/无互锁机器例外，latency 模型可能影响正确性。

---

## 七、参考资料

- LLVM `MCSchedModel::LoadLatency`：`llvm/include/llvm/MC/MCSchedule.h`
- LLVM `llvm-mca` 文档：`llvm/docs/CommandGuide/llvm-mca.rst`
- LLVM RISC-V 调度模型：
  - `llvm/lib/Target/RISCV/RISCVSchedRocket.td`
  - `llvm/lib/Target/RISCV/RISCVSchedSiFive7.td`
  - `llvm/lib/Target/RISCV/RISCVSchedSiFiveP400.td`
  - `llvm/lib/Target/RISCV/RISCVSchedTTAscalonD8.td`
  - `llvm/lib/Target/RISCV/RISCVSchedSpacemitX60.td`
- J. L. Hennessy, D. A. Patterson, *Computer Architecture: A Quantitative Approach*.
- NVIDIA, *CUDA C++ Programming Guide*：<https://docs.nvidia.com/cuda/cuda-c-programming-guide/>
- NVIDIA, *PTX ISA*：<https://docs.nvidia.com/cuda/parallel-thread-execution/>
- RISC-V Unprivileged ISA Specification：<https://github.com/riscv/riscv-isa-manual>