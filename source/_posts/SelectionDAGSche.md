---
title: SelectionDAG 阶段的指令调度：DAG、列表调度与 MachineScheduler 的分工
date: 2026-12-07 14:00:00
categories:
  - 编译器
tags:
  - RISC-V
  - NVIDIA
  - LLVM
  - SelectionDAG
  - 指令调度
---

LLVM 的代码生成并不是“IR 直接变成机器指令”，中间会经过 **SelectionDAG**：先把每个基本块降成一张有向无环图（DAG），做合法化和组合，再把 DAG 里的节点按某种顺序发射成 Machine IR。

**SelectionDAG 调度**就发生在“DAG 已经构建好、还没有发射成 Machine IR”这个阶段。它和后面的 `MachineScheduler` 是两次不同层次的调度：

- DAG 调度：在 ISel 阶段，按基本块给 DAG 节点排序；
- MachineScheduler：在 Machine IR 上，按调度区域再做一次调度。

这篇文章讲清楚 SelectionDAG 调度在做什么、有哪些调度器、RISC-V 和 NVIDIA/NVPTX 各自怎么用，以及如何观察。

<!-- more -->

---

## 一、SelectionDAG 调度的位置

LLVM 的 CodeGen 大致是：

```text
LLVM IR
  → SelectionDAGBuilder（按基本块构建 DAG）
  → DAG combine / legalize
  → DAG 调度（本文主题）
  → InstrEmitter（按调度顺序发射 MachineInstr）
  → Machine IR
  → MachineScheduler
  → 寄存器分配
  → ...
```

几个关键点：

- **SelectionDAG 是按基本块构建的**：每个基本块一张 DAG，所以 DAG 调度是**块内调度**，不跨基本块；
- DAG 的节点既包括目标无关的 `ISD::ADD`、`ISD::LOAD`，也包括目标相关的机器节点；
- DAG 里的边不只有数据依赖，还有 **chain**（内存/控制顺序）和 **glue**（必须绑在一起的多指令模式）；
- DAG 调度决定节点发射顺序，`InstrEmitter` 按这个顺序生成 MachineInstr；
- 之后 `MachineScheduler` 还可以在 Machine IR 上再排一次。

所以 DAG 调度不是最终指令顺序，它是**第一次、块内的调度**。

---

## 二、DAG 调度在调度什么

### 2.1 SUnit 与依赖

调度器把 DAG 节点包装成 **SUnit**。

先分清两个概念：

| | SDNode | SUnit |
| --- | --- | --- |
| 所属 | SelectionDAG | ScheduleDAG |
| 作用 | 描述“算什么” | 描述“怎么调度” |
| 内容 | 操作/值、operands/results、chain/glue | 包着 SDNode，额外记录 SDep、latency、Depth/Height、资源等 |

大多数可调度的 SDNode 对应一个 SUnit；常量、寄存器、`GlobalAddress`、`FrameIndex` 等被动节点会被 `isPassiveNode()` 跳过，不产生 SUnit。调度器排序的是 SUnit 图，`InstrEmitter` 再按这个顺序发射 MachineInstr。

依赖边主要有三类：

| 依赖 | 含义 |
| --- | --- |
| 数据依赖 | 一个节点的结果被另一个节点使用 |
| chain 依赖 | load/store、call 等内存或副作用顺序 |
| glue 依赖 | 某些目标指令模式要求节点相邻/绑定 |

调度必须在这些依赖的约束下重排节点。比如：

```text
load  ──data──> add
  │
  └──chain──> store
```

`add` 必须等 `load`，`store` 又受 chain 约束；调度器只能在允许的范围内把无关节点插进来。

### 2.2 时间与资源模型

目标后端通过 `SchedModel` 或 `InstrItinerary` 提供：

- 每条指令的延迟（latency）；
- 使用哪些功能单元、占用多少周期；
- 发射宽度（issue width）；
- 某些指令的转发/旁路信息。

DAG 调度器用这些信息计算关键路径、资源和就绪时间。

### 2.3 列表调度

`ScheduleDAGRRList` 是 LLVM 里最常用的 DAG 调度器之一，核心是**列表调度（list scheduling）**：

- 维护一个“就绪节点”集合；
- 每次从就绪集合中按优先级挑一个节点发射；
- 优先级通常考虑关键路径长度、寄存器压力、延迟等；
- 发射后更新依赖和资源占用，把新的就绪节点加入集合。

它有几个变种：

| 调度器 | 特点 |
| --- | --- |
| `list-burr` | bottom-up，寄存器压力优先 |
| `source` | 尽量保持 DAG/源码顺序 |
| `list-hybrid` | 延迟和寄存器压力折中 |
| `list-ilp` | 更偏向 ILP |
| `fast` | 快速、简单的调度 |
| `vliw-td` | VLIW 目标 |
| `linearize` | 按 DAG 拓扑顺序线性化，不做资源调度 |

相关源码：

- `llvm/lib/CodeGen/SelectionDAG/ScheduleDAGSDNodes.cpp`
- `llvm/lib/CodeGen/SelectionDAG/ScheduleDAGRRList.cpp`
- `llvm/lib/CodeGen/SelectionDAG/ScheduleDAGFast.cpp`
- `llvm/lib/CodeGen/SelectionDAG/ScheduleDAGVLIW.cpp`
- `llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp`

`ScheduleDAGSDNodes::BuildSchedGraph()` 负责从 DAG 构建 SUnit 图；`EmitSchedule()` 负责按调度结果发射指令。

---

## 三、调度器怎么选

`llc` 提供隐藏选项：

```bash
llc -pre-RA-sched=source ...
llc -pre-RA-sched=list-burr ...
llc -pre-RA-sched=list-ilp ...
llc -pre-RA-sched=fast ...
```

### 3.1 source 调度

`source` 是 `ScheduleDAGRRList` 的一个变种，注册描述是：

> Similar to list-burr but schedules in source order when possible.

实现上：

- 使用 `SrcRegReductionPriorityQueue`（`SrcOrder=true`）；
- 优先级函数 `src_ls_rr_sort` 优先选择 `SDNode::getIROrder()` 更小的节点；
- `getIROrder()` 是 SelectionDAG 节点创建时的 IR 顺序，大致对应源码/IR 顺序；
- 如果 source order 无法决定，就回退到 `BURRSort`（寄存器压力优先）；
- `createSourceListDAGScheduler` 把 `NeedLatency` 设为 false，所以它不做周期级的延迟/冒险调度；
- 它仍然严格尊重数据、chain、glue 依赖；依赖不允许时，source 顺序会被打破。

所以 `source` 不是“按源码顺序原样发射”，而是：

> 在拓扑合法的前提下尽量保持 IR 顺序；必要时按寄存器压力调整。

和 `linearize` 的区别：

- `linearize`：只做 DAG 线性化/拓扑排序，不做资源/寄存器压力调度；
- `source`：仍然是列表调度，只是优先级偏向 IR 顺序。

什么时候用 `source`：

- `-O0`；
- 目标启用了 MachineScheduler，希望把真正的调度留给它；
- 目标显式选择 `Sched::Source`（NVPTX 默认就是）；
- 调试、减少编译时间，或避免 DAG 调度制造额外的寄存器压力。

### 3.2 默认选择

`createDefaultScheduler()` 的选择逻辑大致是：

1. 先看目标是否提供了自己的 `getDAGScheduler()`；
2. 在 `-O0`，或者目标启用了 `MachineScheduler` 且使用默认调度选择时，使用 `source` 顺序调度；
3. 否则根据 `TargetLowering::getSchedulingPreference()` 选择：
   - `Sched::RegPressure` → `list-burr`
   - `Sched::Hybrid` → `list-hybrid`
   - `Sched::VLIW` → `vliw-td`
   - `Sched::Fast` → `fast`
   - `Sched::ILP` → `list-ilp`
   - `Sched::Source` → `source`

注意：**`source` 不是“不调度”**。它仍然遵守 DAG 依赖，只是尽量保持原来的节点顺序。

### 3.3 为什么很多目标默认 source

现代 LLVM 的一个趋势是：很多目标在 DAG 阶段用 `source` 顺序，把真正的延迟/寄存器压力调度交给后面的 `MachineScheduler`。原因包括：

- MachineScheduler 能看到 Machine IR 的活跃区间和更准确的寄存器压力；
- DAG 阶段过早重排可能拉长活跃区间，反而增加 spill；
- source 顺序更稳定，便于调试和对比；
- 对 OoO 或靠 warp 隐藏延迟的硬件，DAG 阶段的激进调度收益有限。

RISC-V 和 NVPTX 都属于这个模式：DAG 阶段用 `source`，主要调度在 MachineScheduler（NVPTX 还有 `ptxas`）。

---

## 四、RISC-V 的例子

RISC-V 后端启用了 `MachineScheduler`（`RISCVSubtarget::enableMachineScheduler()` 返回 true），并且没有覆盖默认的 `enableMachineSchedDefaultSched()`。所以在默认配置下，DAG 阶段通常使用 `source` 调度，实际的重排主要发生在 MachineScheduler。

可以用 `-pre-RA-sched` 强制使用不同的 DAG 调度器做对比：

```bash
# DAG 阶段尽量保持源码顺序
llc -mtriple=riscv64 -O2 -pre-RA-sched=source input.ll -o - > source.s

# DAG 阶段使用寄存器压力优先的列表调度
llc -mtriple=riscv64 -O2 -pre-RA-sched=list-burr input.ll -o - > burr.s

diff -u source.s burr.s
```

一个典型场景：

```asm
lw   a0, 0(s0)
addi s1, s1, 1      # 无关指令，可以填 load-use 间隔
add  a1, a0, a2
```

DAG 调度器可以在 load 和 add 之间放 `addi`；但如果有 chain 依赖（比如 load/store 同一块内存），它能移动的范围就受限。

RISC-V 相关源码：

- `llvm/lib/Target/RISCV/RISCVTargetMachine.cpp`
- `llvm/lib/Target/RISCV/RISCVSubtarget.h`
- `llvm/lib/Target/RISCV/RISCVInstrInfo.cpp`

---

## 五、NVIDIA/NVPTX 的例子

NVPTX 后端也使用 SelectionDAG，默认调度偏好是 `Sched::Source`（除非用 `-nvptx-sched4reg` 改成 `Sched::RegPressure`）：

- `llvm/lib/Target/NVPTX/NVPTXISelLowering.cpp`

所以 NVPTX 的 DAG 阶段也倾向于保持顺序；真正的延迟隐藏主要靠 GPU 的 warp 调度和 occupancy。

另外，NVPTX 生成的是 **PTX**，不是最终 SASS；最终 SASS 的寄存器分配和调度由 `ptxas` 完成。所以 NVIDIA 上的“调度”至少有三层：

1. LLVM 的 SelectionDAG 调度（生成 PTX 前）；
2. LLVM 的 MachineScheduler（生成 PTX 前）；
3. `ptxas` 的 SASS 调度。

对比 RISC-V：`llc` 直接生成汇编，`MachineScheduler` 的结果更接近最终指令序。

| 维度 | RISC-V | NVPTX |
| --- | --- | --- |
| DAG 阶段默认 | `source` 顺序 | `source` 顺序 |
| 主要调度阶段 | MachineScheduler | MachineScheduler + GPU warp 调度 |
| 最终输出 | 汇编 | PTX |
| 最终调度 | 编译器/微架构 | `ptxas` + 硬件 warp scheduler |

---

## 六、DAG 调度 vs MachineScheduler

| 维度 | SelectionDAG 调度 | MachineScheduler |
| --- | --- | --- |
| 阶段 | ISel 内部，发射 MachineInstr 之前 | Machine IR 阶段 |
| 调度对象 | SUnit / DAG 节点 | MachineInstr / SUnit |
| 范围 | 单个基本块的 DAG | 调度区域（通常也是块内，但有更完整的 Machine IR 信息） |
| 依赖 | 数据、chain、glue | 寄存器、内存、liveness |
| 寄存器压力 | 启发式估计 | `RegPressureTracker`/LiveIntervals |
| 目标模型 | `SchedModel` / `InstrItinerary` | `SchedModel` |
| 后续 | InstrEmitter 发射 MI | 寄存器分配 |

DAG 调度的优点是**早**：它在 ISel 阶段就能按目标指令模式排序；缺点是**信息少**：它看到的是 DAG 节点，不是最终 MachineInstr，寄存器压力也只能粗略估计。

MachineScheduler 的优点是**信息更完整**：有 Machine IR、活跃区间、寄存器压力；缺点是它发生在 ISel 之后，某些目标指令模式已经固定。

所以现代 LLVM 经常让 DAG 阶段用 `source` 保持顺序，把优化留给 MachineScheduler。

---

## 七、如何观察

### 7.1 打开 DAG 调度日志

```bash
llc -mtriple=riscv64 -O2 \
    -debug-only=pre-RA-sched input.ll -o /dev/null
```

需要 assertions/debug 构建。

### 7.2 查看 DAG 图

```bash
llc -mtriple=riscv64 -O2 \
    -view-sched-dags input.ll -o /dev/null
```

还可以看：

- `-view-isel-dags`
- `-view-dag-combine1-dags`
- `-view-legalize-dags`
- `-view-sunit-dags`

这些选项会调用 Graphviz；可以用 `-filter-view-dags=<function>` 只看某个函数。

### 7.3 查看 ISel 之后的 Machine IR

```bash
llc -mtriple=riscv64 -O2 \
    -stop-after=finalize-isel input.ll -o isel.mir
```

对比不同 `-pre-RA-sched` 下的 MIR 顺序，就能看出 DAG 调度的影响。

### 7.4 NVPTX

```bash
llc -mtriple=nvptx64-nvidia-cuda -O2 \
    -debug-only=pre-RA-sched input.ll -o /dev/null
```

---

## 八、局限与常见误解

**“DAG 调度是全局调度。”**

不是。SelectionDAG 按基本块构建，DAG 调度是块内的；跨基本块的调度要靠后面的 MachineScheduler、block placement 等。

**“source 调度等于不调度。”**

不是。`source` 仍然遵守数据/chain/glue 依赖，只是尽量保持节点顺序。

**“DAG 调度决定最终指令顺序。”**

不一定。后续 MachineScheduler 还会重排；NVPTX 还有 `ptxas`。

**“DAG 调度可以随便移动 load/store。”**

不能。chain 依赖会限制内存操作的相对顺序；别名分析也会影响后续 MachineScheduler 的重排。

**“有了 MachineScheduler 就不需要 DAG 调度。”**

DAG 阶段至少要做拓扑排序和指令发射；`source` 顺序本身就是一种调度选择。而且某些目标/场景仍然依赖 DAG 阶段的 list scheduling。

**“GlobalISel 也走 SelectionDAG 调度。”**

不。GlobalISel 绕过 SelectionDAG，使用自己的 IRTranslator、Legalizer、RegBankSelect、InstructionSelect 和 MachineScheduler 流程。

---

## 九、总结

- SelectionDAG 调度发生在 ISel 内部、MachineInstr 发射之前，是按基本块的 DAG 调度。
- 它处理数据、chain、glue 依赖，用 `SchedModel`/`InstrItinerary` 的延迟和资源信息做列表调度。
- 常见调度器：`source`、`list-burr`、`list-hybrid`、`list-ilp`、`fast`、`vliw-td`、`linearize`。
- RISC-V 默认启用 MachineScheduler，DAG 阶段通常用 `source`，主要调度交给 MachineScheduler。
- NVPTX 默认也是 `source`，最终 SASS 调度由 `ptxas` 和硬件 warp 调度完成。
- DAG 调度信息少、范围小；MachineScheduler 信息更完整。现代 LLVM 常让 DAG 阶段保持顺序，把优化留给 MachineScheduler。

---

## 十、参考资料

- LLVM 源码：
  - `llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp`
  - `llvm/lib/CodeGen/SelectionDAG/ScheduleDAGSDNodes.cpp`
  - `llvm/lib/CodeGen/SelectionDAG/ScheduleDAGRRList.cpp`
  - `llvm/lib/CodeGen/SelectionDAG/ScheduleDAGFast.cpp`
  - `llvm/lib/CodeGen/SelectionDAG/ScheduleDAGVLIW.cpp`
  - `llvm/lib/CodeGen/SelectionDAG/InstrEmitter.cpp`
  - `llvm/lib/CodeGen/MachineScheduler.cpp`
  - `llvm/lib/Target/RISCV/RISCVSubtarget.h`
  - `llvm/lib/Target/NVPTX/NVPTXISelLowering.cpp`
- LLVM 文档：
  - *Code Generator*：<https://llvm.org/docs/CodeGenerator.html>
  - LLVM LangRef：<https://llvm.org/docs/LangRef.html>
- RISC-V Unprivileged ISA Specification：<https://github.com/riscv/riscv-isa-manual>
- NVIDIA, *PTX ISA*：<https://docs.nvidia.com/cuda/parallel-thread-execution/>