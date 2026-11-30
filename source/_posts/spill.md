---
title: LLVM 如何避免 Spill：寄存器压力控制链
date: 2026-11-23 21:30:00
categories:
  - 编译器
tags:
  - LLVM
  - 寄存器分配
  - Spill
  - 编译器优化
---

Spill（溢出）的本质是：在某个程序点，同时需要驻留物理寄存器的值，超过了硬件能提供的寄存器数量，寄存器分配器只能把一部分值放到栈上，在需要时再 load 回来。

LLVM 避免 Spill 的方式，不是等 Greedy RA 发现寄存器不够了再去补救，而是一条从前端到后端的**寄存器压力控制链**：

> **能消除的活跃值就消除（Copy Coalescing），能缩短的活跃区间就缩短（Sinking / Splitting），必须保留的长区间就让它“便宜”（Spill Weight），实在不行用重算代替存储（Rematerialization），最后只溢出最不痛的那一个。**

这篇文章按这条链的顺序展开，最后给出 LLVM 源码位置和主要 pass 流程。文中源码位置基于本地 LLVM 22 主干。

<!-- more -->

---

## 一、Spill 不是一次“失败”

在 SSA 和 Machine IR 里，每个虚拟寄存器（vreg）都有一段**活跃区间**（live interval）：从它被定义开始，到最后一次使用结束。

寄存器分配器的任务，是把这些活跃区间映射到有限的物理寄存器上。如果某个程序点上同时活跃的区间数量超过了可分配的物理寄存器数量，就产生了**寄存器压力**（register pressure）。压力无法被分配器化解时，只能把一些区间放到栈上：

- 在定义点附近插入 `store`，叫 **spill**；
- 在使用点之前插入 `load`，叫 **reload**。

Spill 不是“编译器写错了”，而是物理约束下的一种选择。问题只在于：**能不能让这个选择尽量少、尽量便宜。**

LLVM 的策略贯穿整条编译流水线：

| 阶段 | 主要手段 | 目的 |
| --- | --- | --- |
| 活跃值削减 | Copy Coalescing、Sinking、GlobalMerge | 从源头减少同时活跃的值 |
| Pre-RA 调度 | RegPressureTracker、压力感知调度 | 防止调度人为拉长区间 |
| Greedy RA | Spill Weight、Eviction、Splitting、Remat | 按代价分级处理 |
| Spill 落地 | SpillPlacement、InlineSpiller | 把 spill/reload 放在最便宜的位置 |
| Post-RA | StackSlotColoring、CopyPropagation | 回收栈槽和残余 COPY |

下面按这条链依次展开。

## 二、第一环：减少不必要的活跃值

很多寄存器压力并不是程序真的需要同时保留那么多值，而是**多余的 COPY 和过长的活跃区间**人为推高了峰值。

### 2.1 Copy Coalescing：让 COPY 消失

在 Machine IR 里，COPY 很常见：

- PHI 消除会在前驱边上插入 COPY；
- TwoAddressInstruction 等阶段也会产生 COPY。

如果 COPY 的源和目标最终被分配到不同的物理寄存器，这条 COPY 就会变成真实的 `mov`，而且**同一个值会以两份身份同时占用两个寄存器**。这会直接推高压力。

`RegisterCoalescer` 的目标就是尽可能把 COPY 的源和目标合并到同一个虚拟寄存器（或同一个物理寄存器），让 COPY 消失。源码位置：

- `llvm/lib/CodeGen/RegisterCoalescer.cpp`

在优化管线里，它位于 PHI 消除和 TwoAddressInstruction 之后、Greedy RA 之前：

```text
PHIElimination
  → TwoAddressInstruction
  → RegisterCoalescer
  → RenameIndependentSubregs
  → MachineScheduler（Pre-RA）
  → Greedy RA
```

Coalescing 不是万能的：寄存器类约束、子寄存器、跨块 COPY、活跃区间冲突都可能让它失败。但它是减少“无谓双份占用”的第一道关口。

### 2.2 MachineSink 与地址下沉：让值晚出生

一个值的活跃区间越短，它和其他值重叠的概率越低。`MachineSink` 会把指令下沉到离使用点更近的后继块，避免在不需要它的路径上提前占用寄存器。

源码位置：

- `llvm/lib/CodeGen/MachineSink.cpp`

这个 pass 不只是看依赖关系，它还会检查目标块的寄存器压力：如果下沉会让目标块的某类寄存器超过限制，就放弃下沉。相关逻辑在 `registerPressureExceedsLimit()`、`getBBRegisterPressure()` 等函数里。

IR 层还有地址计算的下沉：

- `llvm/lib/CodeGen/CodeGenPrepare.cpp` 的 `addr-sink-using-gep` 选项；
- `llvm/lib/Transforms/Scalar/SeparateConstOffsetFromGEP.cpp` 把 GEP 里的常量偏移拆出来，让地址计算更容易下沉。

地址值的活跃区间往往很长。把地址计算推迟到真正使用它的 load/store 附近，可以显著减少同时活跃的地址寄存器数量。

### 2.3 GlobalMerge：多个基址合成一个

当函数同时引用大量全局变量时，每个全局变量的地址都可能需要一个寄存器保存基址，压力会迅速堆积。

`GlobalMerge` 把内部链接（internal linkage）的全局变量合并成一个大对象，之后所有访问都通过“一个基址 + 偏移”完成。源码里的例子很直观：

```c
static int foo[N], bar[N], baz[N];
```

合并后，ARM 代码不再需要三个基址寄存器，而是共用一个基址加不同偏移，相当于“几乎免费地”省下两个寄存器。

源码位置：

- `llvm/lib/CodeGen/GlobalMerge.cpp`

代价是：可能影响调试器、链接器优化，并强制使用带偏移的寻址方式；当各全局变量的使用非常分散时，也可能反而增加压力。所以它是带启发式的优化，而不是无条件合并。

## 三、第二环：Pre-RA 调度的“克制”

指令调度本来可以为了填延迟而自由重排，但 Pre-RA 调度多了一条纪律：

> **不能为了填延迟槽，把值的活跃区间拉长到寄存器分配无法承受。**

### 3.1 MachineScheduler 与 RegPressureTracker

Pre-RA 调度由 `MachineScheduler` 完成（源码：`llvm/lib/CodeGen/MachineScheduler.cpp`）。它使用的 `ScheduleDAGMILive` 持有 `RegPressureTracker`：

- `llvm/include/llvm/CodeGen/RegisterPressure.h`
- `llvm/lib/CodeGen/RegisterPressure.cpp`

`RegPressureTracker` 会在指令边界估算当前活跃 vreg 集合对各类寄存器压力集（pressure set）的占用。调度器在做决策时，会参考“发射这条指令后压力是上升还是下降”：

- 优先调度能**关闭活跃区间**的指令，例如一条指令同时 kill 多个 use；
- 避免为了填延迟而把压力推过目标架构的阈值；
- 在延迟隐藏和寄存器压力之间做取舍。

调度器里的 `-misched-regpressure` 选项（默认开启）控制是否启用压力感知调度。

### 3.2 一个直观例子

假设有一个很晚才会被使用的 load 结果。如果调度器为了填延迟把它提前发射，这个值的活跃区间会被拉长，期间它一直占着一个寄存器。

压力感知调度会倾向于：

- 把 load 放到离使用点更近的位置；
- 或者先调度那些能尽快消耗已有值的指令，让它们的活跃区间尽早结束。

不同目标的调度策略（例如 SystemZ 的 scheduling model）会调整具体偏好，但核心机制都是：**把寄存器压力变化纳入调度代价，而不是只看延迟。**

## 四、第三环：Greedy RA 内部的分级应对

进入 Greedy RA（`llvm/lib/CodeGen/RegAllocGreedy.cpp`）后，压力控制的责任转移到分配器。Greedy RA 不是“一上来就 Spill”，而是一套按代价从小到大逐级升级的策略。

### 4.1 第 0 级：Spill Weight

Greedy RA 在决定“谁该溢出”时，依据的是 **Spill Weight**。权重计算在：

- `llvm/lib/CodeGen/CalcSpillWeights.cpp`
- `llvm/lib/CodeGen/LiveIntervals.cpp` 的 `getSpillWeight()`

核心计算分两步：

```text
UseDefFreq = Σ (isDef + isUse) * blockFrequency
weight     = UseDefFreq / (Size + 25 * SlotIndex::InstrDist)
```

也就是：每次定义/使用贡献一份权重，按所在基本块的执行频率加权；最后按区间长度 `Size` 归一化，并给很短的区间加一个常数（25 条指令的距离），避免过度依赖 SlotIndex 的偶然间隙。

这带来两个效果：

- **循环体内频繁使用的短区间**权重高，溢出它会在热路径上制造大量访存；
- **跨整个函数但只在少数位置使用的长区间**权重低，溢出它只付出少量访存。

`CalcSpillWeights` 还会做两件事：

- 对可重物化（rematerializable）的区间，把总权重乘以 `0.5`，让它们更倾向于被 spill；
- 给看起来像循环归纳变量更新的指令额外加权。

### 4.2 第 1 级：Eviction——用“换人”代替“溢出”

当没有空闲寄存器时，Greedy RA 会先尝试**驱逐**一个权重更低的已分配区间：

- `RegAllocGreedy.cpp` 的 `tryEvict()` / `evictInterference()`；
- 驱逐选择由 `RegAllocEvictionAdvisor` 提供。

驱逐本身可能引发级联：被驱逐的区间去抢别人的寄存器，别人再被驱逐。Greedy RA 用 **cascade 编号**来防止无限循环：

> 被驱逐的区间会获得新的 cascade 编号，只能被更新的 cascade 驱逐。

所以驱逐不是免费的：它可能产生新的待分配区间，最终仍然需要 split 或 spill。Greedy RA 会结合 Spill Weight 和分配代价来决定是否值得驱逐。

### 4.3 第 2 级：Live Range Splitting

如果一个区间太长、和太多其他区间重叠，直接分配或直接溢出都不划算。Greedy RA 会尝试**拆分**它。

源码位置：

- `llvm/lib/CodeGen/SplitKit.cpp` / `SplitKit.h`
- `llvm/lib/CodeGen/RegAllocGreedy.cpp`

`SplitKit` 支持在基本块边界、活跃穿越块、单条指令周围拆分区间。拆分的核心价值是：

> **让区间的一部分留在寄存器里，只把最不划算的那一段推到栈上。**

循环内的部分权重高，优先保留；循环外或冷路径的部分权重低，允许溢出。这比“整个区间一刀切”精细得多。

Greedy RA 还会在拆分时尝试**放宽寄存器类约束**：如果拆分后某些片段能使用更大的合法寄存器类（`getLargestLegalSuperClass`），原本因为子寄存器约束而无法分配的区间会获得更多选择。相关逻辑在 `RegAllocGreedy.cpp` 的 split 决策部分。

### 4.4 第 3 级：Rematerialization——用“重算”代替“存储”

如果某个值重新计算比从栈上 load 更便宜，溢出就没有意义。LLVM 的 remat 支持：

- `TargetInstrInfo::isReMaterializable()` 判断指令是否可重物化；
- `LiveRangeEdit::canRematerializeAt()` 检查操作数在 use 点是否可用；
- `LiveRangeEdit::rematerializeAt()` 在需要的位置重新生成指令；
- `CalcSpillWeights` 会把可重物化区间的权重乘 `0.5`，使它们成为更优先的 spill 候选。

典型可重物化的值包括常量、简单的地址计算、以及一些无副作用的指令。

需要注意：目前 LLVM 对“非平凡 remat”（指令本身带有虚拟寄存器 use）的支持仍然有限，`CalcSpillWeights.cpp` 里还留着相关 FIXME。不要把它理解成“所有计算都能重算”。

### 4.5 第 4 级：Spill / Reload 落地

当上述手段都无法让区间获得寄存器时，才真正插入 spill/reload。这里还有两个关键组件：

**SpillPlacement**（`llvm/lib/CodeGen/SpillPlacement.cpp`）

它决定 spill/reload 放在哪些边或块上。源码把它建模成一个 Hopfield 网络：

- 每条边 bundle 是一个节点；
- 基本块频率构成偏置；
- 能量函数表示“spill 代码的期望执行频率”。

网络收敛后，得到的是期望代价较低的 spill 区域。

**InlineSpiller**（`llvm/lib/CodeGen/InlineSpiller.cpp`）

它负责真正插入 spill/reload：

- 在定义点附近插入 spill，在使用点附近插入 reload；
- 尽量把 reload 折叠进使用它的指令（folded loads）；
- 统计 `NumSpills`、`NumReloads`、`NumRemats` 等指标。

Spill 是整条链的兜底，不是默认行为。Greedy RA 会尽量先用 eviction、splitting、remat 化解压力，最后才落到这里。

## 五、第四环：目标特定优化与 Post-RA 收尾

### 5.1 Pre-RA：X86 的 LEA 优化

x86 的 `lea` 可以用一条指令完成“基址 + 索引 × 比例 + 位移”的地址计算，不需要先把中间结果放进寄存器。

`X86OptimizeLEAs`（`llvm/lib/Target/X86/X86OptimizeLEAs.cpp`）做两件事：

1. 删除同一基本块内只差位移的冗余 LEA；
2. 用已有的 LEA 定义寄存器替换 load/store 指令中的地址计算。

它运行在 `X86PassConfig::addPreRegAlloc()` 中，也就是 **RA 之前**：通过减少地址计算的中间值，直接降低进入 RA 时的寄存器压力。

（注意：它不是在 RA 之后“清理”，而是在 RA 之前“减负”。）

### 5.2 Post-RA：栈槽与残余 COPY

寄存器分配完成后，还有一些收尾工作：

- **StackSlotColoring**（`llvm/lib/CodeGen/StackSlotColoring.cpp`）：根据栈槽活跃区间，把不重叠的 spill 槽复用成同一个栈槽，减少栈帧大小；
- **MachineCopyPropagation**（`llvm/lib/CodeGen/MachineCopyPropagation.cpp`）：传播寄存器值，清掉未被 coalescing 消除的残余 COPY；
- **MachineLICM**（后 RA 版本）：把 reload/remat 提升到循环外，减少热路径上的访存。

这些 pass 不改变 RA 的决策，但会降低 spill 的运行时和空间代价。

## 六、LLVM 源码与流程

### 6.1 大致流程

```text
LLVM IR
  GlobalMerge
  CodeGenPrepare（地址下沉 / GEP 拆分）
  Instruction Selection
        │
        ▼
Machine IR
  MachineSink
  PHIElimination
  TwoAddressInstruction
  RegisterCoalescer
  RenameIndependentSubregs
  MachineScheduler（Pre-RA，RegPressureTracker）
        │
        ▼
Greedy RA
  Spill Weight → Evict → Split → Remat → Spill
  SpillPlacement / InlineSpiller
        │
        ▼
  StackSlotColoring
  MachineCopyPropagation
  MachineLICM（Post-RA）
        │
        ▼
  PostRAMachineSinking / ShrinkWrap
  PrologEpilogInserter
        │
        ▼
  BranchFolding / TailDuplicate
  Post-RA Scheduler / BlockPlacement
  AsmPrinter
```

这是一个大致顺序，具体 pass 会因目标、优化级别和 `-regalloc=` 选择而略有不同。

### 6.2 源码索引

| 组件 | 源码 | 作用 |
| --- | --- | --- |
| Copy Coalescing | `llvm/lib/CodeGen/RegisterCoalescer.cpp` | 合并 COPY，减少双份占用 |
| Machine Sinking | `llvm/lib/CodeGen/MachineSink.cpp` | 下沉定义，缩短活跃区间 |
| Global Merge | `llvm/lib/CodeGen/GlobalMerge.cpp` | 合并全局变量，减少基址寄存器 |
| IR 地址下沉 | `llvm/lib/CodeGen/CodeGenPrepare.cpp` | `addr-sink-using-gep` |
| GEP 常量拆分 | `llvm/lib/Transforms/Scalar/SeparateConstOffsetFromGEP.cpp` | 便于地址计算下沉 |
| Pre-RA 调度 | `llvm/lib/CodeGen/MachineScheduler.cpp` | 压力感知调度 |
| 压力跟踪 | `llvm/lib/CodeGen/RegisterPressure.cpp` | `RegPressureTracker` |
| Spill Weight | `llvm/lib/CodeGen/CalcSpillWeights.cpp` | 计算溢出代价 |
| Greedy RA | `llvm/lib/CodeGen/RegAllocGreedy.cpp` | 驱逐、拆分、spill 决策 |
| Live Range Splitting | `llvm/lib/CodeGen/SplitKit.cpp` | 拆分活跃区间 |
| Rematerialization | `llvm/lib/CodeGen/LiveRangeEdit.cpp` | 重物化 |
| Spill 位置 | `llvm/lib/CodeGen/SpillPlacement.cpp` | 选择 spill/reload 区域 |
| Spill 插入 | `llvm/lib/CodeGen/InlineSpiller.cpp` | 插入 spill/reload |
| 栈槽复用 | `llvm/lib/CodeGen/StackSlotColoring.cpp` | 复用 spill 栈槽 |
| 残余 COPY 清理 | `llvm/lib/CodeGen/MachineCopyPropagation.cpp` | 复制传播与 COPY 消除 |
| Post-RA LICM | `llvm/lib/CodeGen/MachineLICM.cpp` | 外提 reload/remat |
| x86 LEA | `llvm/lib/Target/X86/X86OptimizeLEAs.cpp` | 地址计算减负 |
| 管线配置 | `llvm/lib/CodeGen/TargetPassConfig.cpp` | Legacy pass 顺序 |
| 管线配置 | `llvm/include/llvm/Passes/CodeGenPassBuilder.h` | 新 PM pass 顺序 |

### 6.3 如何观察

查看 spill/reload 统计（需要带统计支持的构建）：

```bash
llc -mtriple=x86_64 -O2 -stats input.ll -o /dev/null 2>&1 \
  | grep -iE "spill|reload|evict|remat"
```

常见统计量：

- `Number of spilled live ranges`
- `Number of spills inserted`
- `Number of reloads inserted`
- `Number of interferences evicted`
- `Number of rematerialized defs for spilling`

打开 Greedy RA 的调试日志（需要 assertions 构建）：

```bash
llc -mtriple=x86_64 -O2 -debug-only=regalloc input.ll -o /dev/null
```

其他有用的调试类型：

```bash
llc -mtriple=x86_64 -O2 -debug-only=calcspillweights input.ll -o /dev/null
llc -mtriple=x86_64 -O2 -debug-only=machine-sink input.ll -o /dev/null
llc -mtriple=x86_64 -O2 -debug-only=spill-code-placement input.ll -o /dev/null
```

停在寄存器分配之后，查看 Machine IR：

```bash
llc -mtriple=x86_64 -O2 -stop-after=greedy input.ll -o regalloc.mir
```

对比不同分配器：

```bash
llc -mtriple=x86_64 -O2 -regalloc=greedy input.ll -o greedy.s
llc -mtriple=x86_64 -O2 -regalloc=basic  input.ll -o basic.s
```

加上 `-verify-machineinstrs` 可以在调试时验证 Machine IR 的合法性。

## 七、总结

Spill 不是某一个 pass 的“失败”，而是整条压力控制链在物理约束下的最后选择：

| 环节 | 核心动作 | 对 Spill 的影响 |
| --- | --- | --- |
| Copy Coalescing / Sinking / GlobalMerge | 消除冗余活跃值、缩短区间、合并基址 | 从源头降低峰值压力 |
| Pre-RA 调度 | 压力感知，优先关闭区间，克制延迟填充 | 防止调度人为制造压力 |
| Spill Weight | 让“大而少用”的区间成为溢出候选 | 保证溢出的是最便宜的区间 |
| Eviction | 驱逐权重更低的区间，给更值得的区间腾位置 | 用“换人”代替“溢出” |
| Live Range Splitting | 分段处理，只溢出最不划算的片段 | 避免整个区间被迫落地 |
| Rematerialization | 重算代替存储 | 彻底消除某些 spill slot |
| SpillPlacement / InlineSpiller | 把 spill/reload 放在便宜的位置 | 降低 spill 的运行时代价 |
| StackSlotColoring / CopyPropagation | 复用栈槽、清理残余 COPY | 降低空间和指令开销 |

**真正被 Spill 的，是这条链走完之后仍然无法容纳的那一部分活跃值。** 编译器的工作不是“消灭所有 Spill”，而是确保每一个 Spill 都是当前约束下代价最低的选择。

## 八、参考资料

- LLVM 源码：
  - `llvm/lib/CodeGen/RegisterCoalescer.cpp`
  - `llvm/lib/CodeGen/MachineSink.cpp`
  - `llvm/lib/CodeGen/GlobalMerge.cpp`
  - `llvm/lib/CodeGen/CodeGenPrepare.cpp`
  - `llvm/lib/Transforms/Scalar/SeparateConstOffsetFromGEP.cpp`
  - `llvm/lib/CodeGen/MachineScheduler.cpp`
  - `llvm/lib/CodeGen/RegisterPressure.cpp`
  - `llvm/lib/CodeGen/CalcSpillWeights.cpp`
  - `llvm/lib/CodeGen/LiveIntervals.cpp`
  - `llvm/lib/CodeGen/RegAllocGreedy.cpp`
  - `llvm/lib/CodeGen/SplitKit.cpp`
  - `llvm/lib/CodeGen/LiveRangeEdit.cpp`
  - `llvm/lib/CodeGen/SpillPlacement.cpp`
  - `llvm/lib/CodeGen/InlineSpiller.cpp`
  - `llvm/lib/CodeGen/StackSlotColoring.cpp`
  - `llvm/lib/CodeGen/MachineCopyPropagation.cpp`
  - `llvm/lib/CodeGen/MachineLICM.cpp`
  - `llvm/lib/Target/X86/X86OptimizeLEAs.cpp`
  - `llvm/lib/CodeGen/TargetPassConfig.cpp`
  - `llvm/include/llvm/Passes/CodeGenPassBuilder.h`
- LLVM 文档：
  - `llvm/docs/CodeGenerator.rst`（在线：<https://llvm.org/docs/CodeGenerator.html>）