---
title: 流水线冒险与指令调度：从 RISC-V 流水线到 NVIDIA GPU
date: 2026-12-07 22:00:00
categories:
  - 编译器
tags:
  - RISC-V
  - NVIDIA
  - LLVM
  - 流水线
  - 指令调度
  - 计算机体系结构
---

流水线（pipeline）是提高处理器吞吐率的经典手段：把一条指令拆成多个阶段，让多条指令在不同阶段重叠执行。

但指令之间并不是完全独立的。如果下一条指令需要上一条指令还没算完的结果，或者两条指令抢同一个硬件资源，流水线就会出现停顿（stall）或气泡（bubble）。这就是**流水线冒险（pipeline hazard）**。

> **一句话回答**：指令调度主要解决的是**数据冒险中的 RAW 延迟**和**结构冒险造成的流水线空闲**——它通过把无关指令填进等待槽来提高 ILP。它不能消除真正的数据依赖，也不是解决控制冒险的根本手段。

这篇文章以经典的 RISC-V 五级流水线为主线，讲清楚三类冒险，以及编译器指令调度到底在解决哪一类问题；同时对比 NVIDIA GPU 的 warp 调度，最后落到 LLVM 的 `MachineScheduler` 和这两个后端的差异。

<!-- more -->

---

## 一、流水线基础

### 1.1 经典五级流水线

RISC-V 的经典教学模型是五级流水线：

```text
IF → ID → EX → MEM → WB
```

| 阶段 | 做什么 |
| --- | --- |
| IF | 取指 |
| ID | 译码、读寄存器 |
| EX | 执行（ALU、地址计算、分支判断） |
| MEM | 访存（load/store） |
| WB | 写回寄存器 |

理想情况下，每个周期都有一条指令进入流水线，**CPI ≈ 1**。

注意：RISC-V 规范并不规定微架构；这里说的是经典五级顺序流水线，实际 RISC-V 核可能是 3 级、7 级、乱序、双发射等。

### 1.2 延迟与吞吐率

- **延迟（latency）**：一条指令从 IF 到 WB 需要多少个周期；
- **吞吐率（throughput）**：每个周期能完成多少条指令；
- **CPI**：平均每条指令花费的周期数。

流水线提高的是吞吐率，不是单条指令的延迟。冒险会让流水线插入气泡，CPI 上升。

---

## 二、三类流水线冒险

### 2.1 结构冒险：硬件资源不够用

结构冒险（structural hazard）是两条指令在同一周期争用同一个硬件资源。

经典例子：

- 取指和 load/store 同时访问同一个存储器端口；
- 多条指令同时使用同一个 ALU/FPU；
- 多周期除法器正在忙，后面的除法指令只能等；
- 寄存器文件读端口不够。

经典五级流水线通常用**分离的 I-cache / D-cache** 来避免取指和访存冲突；如果没有分离，load/store 和 IF 就会发生结构冒险。

解决方式：

- 增加硬件资源（多端口、多个功能单元、分离 cache）；
- 让指令排队/停顿；
- 编译器把指令错开，避免连续挤同一个资源。

### 2.2 数据冒险：数据依赖

数据冒险（data hazard）来自指令之间的数据依赖。常见三种：

| 类型 | 含义 | 典型场景 |
| --- | --- | --- |
| RAW（Read After Write） | 真依赖：后一条读前一条写的结果 | `add a0,...` 后马上 `sub ...,a0,...` |
| WAR（Write After Read） | 反依赖：后一条写前一条要读的寄存器 | 后面的指令覆盖前面还要用的寄存器 |
| WAW（Write After Write） | 输出依赖：两条指令写同一个寄存器 | 乱序/可变延迟下，后写可能先完成 |

#### RAW：最常见的真依赖

```asm
add  a0, a1, a2
sub  a3, a0, a4    # 需要 a0 的新值
```

`sub` 需要 `add` 的结果。EX 阶段算出的结果可以通过**前递/旁路（forwarding/bypassing）**直接送给下一条指令的 EX，通常不需要停顿。

#### Load-use：前递也不够

```asm
lw   a0, 0(s0)
add  a1, a0, a2    # 紧接着使用 load 的结果
```

load 的数据要到 MEM 阶段结束才可用，而下一条 `add` 在 EX 就需要它。即使有前递，通常也要**停顿一个周期**。

这就是编译器调度最典型的优化目标：在 load 和 use 之间塞一条无关指令。

#### WAR / WAW：顺序流水线通常不是问题

在经典五级顺序流水线中：

- 寄存器在 ID 读、在 WB 写；
- 指令按顺序流动，后一条的 WB 不会早于前一条的 ID；

所以 WAR/WAW 通常不会造成停顿。

但在更深流水线、可变延迟、多发射或乱序执行中：

- WAR：后一条写可能早于前一条读；
- WAW：后一条写可能早于前一条写。

解决方式：

- 硬件寄存器重命名（register renaming）从根本上消除 WAR/WAW；
- 记分牌（scoreboard）、Tomasulo 等动态调度；
- 编译器调度在一定程度上把相关指令拉开，但它不是消除 WAR/WAW 的主要机制。

### 2.3 控制冒险：分支改变取指方向

控制冒险（control hazard）来自分支、跳转和异常：处理器在还不知道分支结果时，已经取了下一条指令。

```asm
      beq  a0, zero, L1
      addi a1, a1, 1
      ...
L1:
      ...
```

如果 `beq` 在 EX 阶段才解析，而后面的 `addi` 已经进入流水线，那么：

- 分支跳转时，已经取入的错误路径指令要被 flush；
- 分支不跳时，可以继续。

解决方式：

- **分支预测**：静态/动态预测、BTB、返回地址栈；
- **推测执行**：预测后继续执行，错了再回滚；
- **延迟槽（delay slot）**：有些 ISA（如 MIPS）在分支后固定执行一条指令，编译器负责填；
- **代码布局**：把热路径排成 fallthrough。

RISC-V **没有分支延迟槽**。所以 RISC-V 上不存在“填延迟槽”这类调度任务；分支代价主要靠预测、flush 和代码布局处理。

---

## 三、指令调度解决的是哪类问题

### 3.1 直接回答

指令调度（instruction scheduling）主要解决：

1. **数据冒险中的 RAW 延迟**：在生产者与消费者之间插入无关指令，填满等待周期；
2. **结构冒险造成的流水线空闲**：把会争用同一资源的指令错开；
3. **部分控制冒险**：在带延迟槽的 ISA 上填延迟槽，或通过代码布局减少分支代价。

它**不能**：

- 消除真正的数据依赖（RAW 是程序语义，调度只能隐藏延迟）；
- 从根本上解决分支预测失败（那是预测/推测/布局的问题）；
- 替代缓存、预取、内存带宽优化；
- 在乱序机器上替代寄存器重命名（WAR/WAW 主要靠重命名）。

### 3.2 一张表看清

| 冒险 | 硬件手段 | 编译器手段 |
| --- | --- | --- |
| 结构冒险 | 多端口、多单元、分离 cache、停顿 | 指令调度错开资源 |
| RAW 数据冒险 | 前递、停顿、动态调度 | **指令调度**填流水线等待槽，循环展开，软件流水 |
| WAR/WAW | 寄存器重命名、记分牌、乱序 | 调度拉开距离（辅助） |
| 控制冒险 | 分支预测、推测、flush | 代码布局、延迟槽填充（RISC-V 无）、if-conversion |

指令调度解决哪类冒险：

> **主要解决数据冒险中的 RAW 延迟和结构冒险造成的流水线空闲；对控制冒险只有辅助作用；WAR/WAW 在乱序机器上主要靠硬件重命名。**

---

## 四、RISC-V 调度例子

### 4.1 填 load-use 间隔

未调度：

```asm
lw   a0, 0(s0)
add  a1, a0, a2      # load-use：通常停 1 拍
```

调度后：

```asm
lw   a0, 0(s0)
addi s1, s1, 1       # 无关指令，填入 load 的等待槽
add  a1, a0, a2
```

`addi` 和 `lw` 没有依赖，也不抢 load 的端口，可以安全地放到中间。

### 4.2 填 ALU 延迟

```asm
add  a0, a1, a2
xor  a3, a4, a5      # 无关指令
and  a6, a0, a3      # 依赖 add 和 xor
```

如果 `and` 依赖 `add`，把 `xor` 放在中间可以让 `add` 的结果有更多时间前递；但 `and` 也依赖 `xor`，所以这里 `xor` 不能无限延后。

### 4.3 循环展开与软件流水

循环展开（loop unrolling）可以制造更多独立指令，让调度器有东西可填：

```asm
# 原始循环：每次迭代一条 load + add
# 展开后：多条 load 可以重叠，load-use 间隔被其他迭代的指令填满
```

软件流水（software pipelining）更进一步：把不同迭代的指令重叠排布，让循环体像流水线一样工作。代价是寄存器压力、代码体积和 prologue/epilogue 复杂度。

---

## 五、静态调度 vs 动态调度

### 5.1 编译器静态调度

编译器在编译期做调度：

- 构建依赖 DAG；
- 每个节点有权重（关键路径长度）、延迟、资源需求；
- 用 list scheduling 等算法选择“就绪且资源允许”的指令；
- 目标是在不违反依赖的前提下尽量填满流水线。

它依赖：

- 指令延迟模型、功能单元数量；
- 别名分析（判断 load/store 能否重排）；
- 寄存器压力（不能为了填延迟把寄存器用爆）。

### 5.2 硬件动态调度

硬件在运行时调度：

- 记分牌（scoreboard）：记录指令何时可以发射；
- Tomasulo：保留站、寄存器重命名、乱序执行；
- 分支预测 + 推测执行。

动态调度能利用运行时信息，但硬件复杂、功耗高。

### 5.3 NVIDIA 的另一种思路：warp 调度

GPU 也是流水线，但隐藏延迟的主要手段不是把单线程指令排满，而是 **TLP（线程级并行）**：

- 一个 SM 同时驻留多个 warp；
- warp scheduler 每个周期选择一个 ready 的 warp 发射；
- 一个 warp 等待内存时，SM 切换到另一个 warp；
- occupancy（活跃 warp 数）决定隐藏延迟的能力。

每个线程内部仍然有 RAW 依赖和指令延迟，硬件用 scoreboard/停顿来处理；但单线程的 ILP 不再是唯一的延迟隐藏手段。

要注意，LLVM 的 NVPTX 后端生成的是 **PTX**，不是最终的 SASS；PTX→SASS 的最终调度、寄存器分配由 `ptxas` 完成。所以 NVIDIA 上的“指令调度”至少有两层：

1. LLVM 在 Machine IR 上的调度（生成 PTX）；
2. `ptxas` 在 SASS 上的调度。

RISC-V 上 `llc` 直接生成汇编，编译器的 `MachineScheduler` 对最终指令序影响更直接。

对比一下：

| 维度 | RISC-V CPU | NVIDIA GPU |
| --- | --- | --- |
| 执行模型 | 单线程流水线 | SIMT warp |
| 延迟隐藏 | 静态调度、前递、分支预测、cache | 多 warp、warp scheduler、occupancy |
| 冒险处理 | 前递/停顿/预测 | scoreboard、active mask、warp 切换 |
| 编译器调度作用 | 很大 | 有，但被 TLP 部分掩盖；ptxas 参与最终调度 |
| LLVM 后端 | RISC-V 直接生成汇编 | NVPTX 生成 PTX |

它和 CPU 的静态指令调度是互补的：CPU 用 ILP，GPU 用 TLP。

---

## 六、LLVM 中的指令调度

LLVM 的机器指令调度主要在 `MachineScheduler`：

- `llvm/lib/CodeGen/MachineScheduler.cpp`
- `llvm/lib/CodeGen/ScheduleDAGInstrs.cpp`
- `llvm/include/llvm/CodeGen/MachineScheduler.h`

核心概念：

- `ScheduleDAGMILive`：基于 Machine IR 的调度 DAG；
- `RegPressureTracker`：跟踪调度过程中的寄存器压力；
- `MachineSchedStrategy`：调度策略接口，默认是 list scheduling 风格；
- 目标后端通过 TableGen 的 `SchedModel` 提供指令延迟、资源、发射宽度。

`MachineScheduler`（以及后 RA 的 `PostMachineScheduler`）有两个主要运行点：

1. **寄存器分配前**：在虚拟寄存器的 Machine IR 上调度，同时考虑延迟和寄存器压力；
2. **寄存器分配后**：在物理寄存器上做后 RA 调度。

它和寄存器压力的关系很密切：为了填延迟把指令提前，可能拉长活跃区间、增加 spill；调度器需要在 ILP 和寄存器压力之间权衡。

### 6.1 RISC-V 与 NVPTX 的差异

- **RISC-V**：`RISCVTargetMachine` 提供目标调度模型，`MachineScheduler` 的调度结果会直接影响最终汇编；前递、停顿、分支预测由具体微架构实现。
- **NVPTX**：同样使用 `MachineScheduler`，但 GPU 的延迟隐藏主要靠 warp 调度；NVPTX 禁用了 legacy 的 `PostRAScheduler`（`llvm/lib/Target/NVPTX/NVPTXTargetMachine.cpp`），最终 SASS 调度由 `ptxas` 完成。

相关源码：

- `llvm/lib/Target/RISCV/RISCVTargetMachine.cpp`
- `llvm/lib/Target/NVPTX/NVPTXTargetMachine.cpp`

### 6.2 观察调度

查看调度 DAG（需要带调试支持的构建）：

```bash
llc -mtriple=riscv64 -O2 \
    -misched-print-dags input.ll -o /dev/null
```

打开调度器调试日志：

```bash
llc -mtriple=riscv64 -O2 \
    -debug-only=machine-scheduler input.ll -o /dev/null
```

NVPTX 后端同样可以观察 Machine IR 调度：

```bash
llc -mtriple=nvptx64-nvidia-cuda -O2 \
    -debug-only=machine-scheduler input.ll -o /dev/null
```

`-enable-misched` 默认开启；`-misched=<strategy>` 可以选择调度策略。

---

## 七、局限与常见误解

**“调度可以消除数据依赖。”**

不能。RAW 是程序语义，调度只能把无关指令填到等待槽里，不能改变“后一条必须等前一条结果”的事实。

**“调度可以解决分支预测失败。”**

不能。分支预测失败靠预测器、推测执行、代码布局；RISC-V 没有延迟槽，也不存在填延迟槽的调度。

**“指令排得越开越好。”**

不一定。过度调度会增加寄存器压力、代码体积，甚至导致 spill；寄存器压力可能抵消延迟隐藏的收益。

**“有了乱序执行就不需要编译器调度了。”**

乱序硬件能动态重排，但编译器调度仍然能改善代码质量，尤其是在取指带宽、寄存器重命名资源有限时。

**“RISC-V 也有延迟槽。”**

没有。RISC-V 的分支/跳转没有延迟槽；这一点和 MIPS 不同。

---

## 八、总结

- 流水线冒险分三类：结构冒险、数据冒险（RAW/WAR/WAW）、控制冒险。
- 指令调度主要解决 **RAW 延迟**和**结构冒险造成的流水线空闲**；对控制冒险只有辅助作用。
- WAR/WAW 在顺序五级流水线中通常不构成问题；在乱序/可变延迟机器上主要靠寄存器重命名。
- RISC-V 没有分支延迟槽，所以调度重点是 load-use、ALU 延迟、多周期功能单元和资源冲突。
- NVIDIA GPU 主要靠 warp 调度和 occupancy 隐藏延迟；LLVM NVPTX 生成 PTX，最终 SASS 调度由 `ptxas` 完成。
- LLVM 的 `MachineScheduler` 用 `ScheduleDAGMILive`、`RegPressureTracker` 和目标 `SchedModel` 做 list scheduling，在 ILP 和寄存器压力之间权衡。

---

## 九、参考资料

- J. L. Hennessy, D. A. Patterson, *Computer Architecture: A Quantitative Approach*.
- D. A. Patterson, J. L. Hennessy, *Computer Organization and Design: The RISC-V Edition*.
- RISC-V Unprivileged ISA Specification：<https://github.com/riscv/riscv-isa-manual>
- NVIDIA, *CUDA C++ Programming Guide*：<https://docs.nvidia.com/cuda/cuda-c-programming-guide/>
- NVIDIA, *PTX ISA*：<https://docs.nvidia.com/cuda/parallel-thread-execution/>
- LLVM 源码：
  - `llvm/lib/CodeGen/MachineScheduler.cpp`
  - `llvm/lib/CodeGen/ScheduleDAGInstrs.cpp`
  - `llvm/include/llvm/CodeGen/MachineScheduler.h`
  - `llvm/include/llvm/CodeGen/RegisterPressure.h`
  - `llvm/lib/Target/RISCV/RISCVTargetMachine.cpp`
  - `llvm/lib/Target/NVPTX/NVPTXTargetMachine.cpp`
- LLVM 文档：
  - *Code Generator*：<https://llvm.org/docs/CodeGenerator.html>
  - LLVM LangRef：<https://llvm.org/docs/LangRef.html>