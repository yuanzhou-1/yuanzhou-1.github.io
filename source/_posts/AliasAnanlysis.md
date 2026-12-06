一句话总结
---
title: LLVM 别名分析：MayAlias、TBAA 与 noalias
date: 2026-12-01 10:00:00
categories:
  - 编译器
tags:
  - LLVM
  - 别名分析
  - AliasAnalysis
  - TBAA
  - 编译器优化
---

别名分析（alias analysis）回答一个看似简单、实际很难的问题：

> **两个内存访问，可能访问同一块内存吗？**

如果编译器能证明“不会”，它就可以放心地重排、删除、合并这些访问；如果只能回答“可能会”，它就必须保守地保留原来的顺序。很多优化——GVN、DSE、LICM、循环向量化——的正确性都建立在别名分析之上。

这篇文章讲清楚 LLVM 的别名分析接口、几种主要实现、TBAA/`noalias` 元数据、它在优化中的应用，以及如何观察和调试。源码位置基于本地 LLVM 22 主干。

<!-- more -->

---

## 一、什么是别名分析

### 1.1 别名与内存范围

两个指针“别名”，是指它们可能指向同一块内存。更准确地说，别名分析比较的是**内存范围**，而不只是指针值：

```c
int a[8];
int *p = &a[0];
int *q = &a[4];
```

如果两次访问都是 4 字节：

- `p` 的字节范围是 `[0, 4)`；
- `q` 的字节范围是 `[16, 20)`；
- 两者不重叠 → `NoAlias`。

如果访问范围部分重叠，例如：

```c
char *p = (char *)a;       // 字节偏移 0
char *q = (char *)a + 2;   // 字节偏移 2
// 两次 4 字节访问：[0, 4) 和 [2, 6)
```

→ `PartialAlias`。

### 1.2 四种别名结果

LLVM 的 `AliasResult` 有四种：

| 结果 | 含义 |
| --- | --- |
| `NoAlias` | 两个内存范围不会重叠 |
| `MayAlias` | 可能重叠，也可能不重叠；无法证明 |
| `PartialAlias` | 会重叠，但只是部分重叠 |
| `MustAlias` | 两个访问从同一地址开始（通常也覆盖同一范围） |

`MayAlias` 是最保守的结果：不是“它们一定别名”，而是“编译器无法证明不别名”。这是别名分析作为 **may-analysis** 的本质。

### 1.3 为什么难

指针可能来自：

- GEP 偏移、数组下标；
- `phi`、`select`；
- 指针类型转换、`inttoptr`；
- 函数参数、返回值；
- 堆分配、全局变量、栈分配；
- 内联汇编或外部函数。

编译器要在这些来源之间推断“是否可能重叠”，所以别名分析通常是**保守但不完备**的：能证明 `NoAlias` 就返回 `NoAlias`，否则返回 `MayAlias`。

## 二、LLVM 的别名分析接口

### 2.1 MemoryLocation

LLVM 用 `MemoryLocation` 描述一次内存访问：

- 指针（`Ptr`）；
- 大小（`LocationSize`，可以未知）；
- AA 元数据标签（TBAA、alias scope、noalias 等）。

相关源码：

- `llvm/include/llvm/Analysis/MemoryLocation.h`
- `llvm/lib/Analysis/MemoryLocation.cpp`

`MemoryLocation::get(LoadInst)`、`get(StoreInst)`、`get(Instruction *)` 会从 load/store/atomic 等指令中提取这些信息；对 call/memcpy，还有 `getForArgument()`、`getForSource()`、`getForDest()`。

### 2.2 AliasResult 与 ModRefInfo

别名查询返回 `AliasResult`；此外还有 **Mod/Ref** 信息：

| `ModRefInfo` | 含义 |
| --- | --- |
| `NoModRef` | 不读也不写 |
| `Ref` | 可能读 |
| `Mod` | 可能写 |
| `ModRef` | 可能读写 |

`ModRefInfo` 常用于调用点：一个函数调用会不会读写某块内存？`AAResults::getModRefInfo` 负责回答。

### 2.3 AAResults：多个 AA 的聚合

`AAResults` 是客户端使用的聚合接口：

- `llvm/include/llvm/Analysis/AliasAnalysis.h`
- `llvm/lib/Analysis/AliasAnalysis.cpp`

它内部持有多个 AA 实现，查询时按注册顺序依次询问：

```cpp
AliasResult Result = AliasResult::MayAlias;
for (const auto &AA : AAs) {
  Result = AA->alias(LocA, LocB, AAQI, CtxI);
  if (Result != AliasResult::MayAlias)
    break;
}
```

也就是说：

- 第一个返回非 `MayAlias` 的实现决定结果；
- 如果所有实现都返回 `MayAlias`，最终才是 `MayAlias`。

所以 **AA 的注册顺序会影响精度和编译时间**：更精确、更便宜的 AA 通常放在前面。默认管线大致按 `BasicAA → ScopedNoAliasAA → TypeBasedAA → GlobalsAA（模块级）` 的顺序注册。

一个 pass 里常见的查询写法：

```cpp
AliasResult AR = AA.alias(MemoryLocation::get(LI),
                          MemoryLocation::get(SI));
if (AR == AliasResult::NoAlias) {
  // 可以重排、消除或合并这两个访问
}
```

## 三、LLVM 的主要 AA 实现

LLVM 的别名分析不是单个算法，而是一组实现，由 `AAResults` 组合。不同实现负责不同来源的信息；`AAResults` 按注册顺序查询，第一个非 `MayAlias` 的结果生效。

### 3.1 BasicAA：无状态的基础分析

`BasicAliasAnalysis.cpp` 是默认管线里的第一道 AA。它的文件头称它为 **stateless**：不维护跨查询、跨过程的状态，每次查询主要根据指针表达式和 IR 结构现场推导。

BasicAA 会先用 `getUnderlyingObject` 追溯指针的底层对象（alloca、global、heap 分配、函数参数等），再决定是否比较 GEP 偏移。

它覆盖的典型情况包括：

- **不同底层对象**：两个不同的 `alloca`、两个不同的全局变量、`alloca` 与 global 等，通常直接 `NoAlias`。
- **同一对象上的 GEP 偏移**：`DecomposeGEPExpression` 把 GEP 拆成“常量偏移 + 变量 × 系数”，再结合访问大小判断区间是否重叠。
- **`phi` / `select` / 指针转换**：把分析分发到各分支，或剥离无影响的 cast。
- **捕获（capture）信息**：不逃逸的 alloca 不可能被外部指针指向，因此与外部内存不别名。
- **Mod/Ref**：全局常量不会被修改；`readonly` + `noalias` 的参数在函数执行期间可视为不变。

GEP 偏移的例子：

```llvm
%p = getelementptr inbounds i32, ptr %a, i64 %i
%q = getelementptr inbounds i32, ptr %p, i64 4

%x = load i32, ptr %p   ; 字节范围 [4*i, 4*i+4)
%y = load i32, ptr %q   ; 字节范围 [4*i+16, 4*i+20)
```

`%q` 相对 `%p` 偏移 16 字节，两个 4 字节访问不重叠，BasicAA 可以给出 `NoAlias`。

如果换成两个未知变量：

```llvm
%p = getelementptr i32, ptr %a, i64 %i
%q = getelementptr i32, ptr %a, i64 %j
```

无法证明 `i != j` 时，BasicAA 只能返回 `MayAlias`。

BasicAA 的局限：

- 它不依赖 TBAA / scoped alias 元数据，主要看指针结构；
- 不做跨过程状态分析；
- 遇到未知函数返回值、复杂 `inttoptr`、超出搜索深度的表达式时，会保守返回 `MayAlias`。

### 3.2 ScopedNoAliasAA：作用域内的 noalias 元数据

`ScopedNoAliasAA.cpp` 实现基于 `!alias.scope` 和 `!noalias` 元数据的别名分析：

- `llvm/lib/Analysis/ScopedNoAliasAA.cpp`

它把别名信息组织成 **scope + domain**：

- 一个 **scope** 是一组内存访问的标签；
- 一个 **domain** 把可比较的 scope 分组；
- `!alias.scope` 表示“这个访问属于哪些 scope”；
- `!noalias` 表示“这个访问不与哪些 scope 别名”。

两个访问的例子：

```llvm
!dom = !{!dom, !"D"}
!S1  = !{!S1, !dom, !"S1"}
!S1List = !{!S1}

%a = load i32, ptr %p, !alias.scope !S1List
%b = load i32, ptr %q, !noalias !S1List
```

- `%a` 属于 S1；
- `%b` 声明不碰 S1；
- 在同一个 domain 内，`%b.noalias ⊇ %a.alias`，所以 `%a` 和 `%b` 是 `NoAlias`。

规则（LangRef 原文的意思）：

> 在某个 domain 内，如果一条指令的 `alias.scope` 集合是另一条指令的 `noalias` 集合的子集（或相等），则两个访问不别名。

也就是：`B.noalias` 必须覆盖 `A.alias` 的全部 scope（同一个 domain 内）。只覆盖一部分时，不能下结论。

Domain 的作用是隔离不同来源的 noalias 信息；例如内联时可以用新 domain 组合多份 noalias 属性。

注意：

- 单条指令上的 `!alias.scope !0, !noalias !1` 只是“我属于 0，不碰 1”；要判断它和谁不别名，需要另一条访问提供对应的 `alias.scope` 或 `noalias`。
- 这套元数据可以表达类似 `restrict` 的作用域信息，但比函数参数上的 `noalias` 属性更细粒度。
- 元数据由前端或优化 pass 生成；错误的元数据会导致 miscompile。

### 3.3 TypeBasedAA：TBAA

`TypeBasedAliasAnalysis.cpp` 实现 **Type-Based Alias Analysis（TBAA）**：

- `llvm/lib/Analysis/TypeBasedAliasAnalysis.cpp`

LLVM IR 的内存本身没有类型，LLVM 自己的类型系统不适合直接表达 C/C++ 的严格别名规则。TBAA 通过 `!tbaa` 元数据描述源语言的类型树：

- 不同类型的访问（例如 `int` vs `float`）可能被判定为 `NoAlias`；
- 类型树的不同根节点通常完全不相交；
- 同一棵树上的祖先/后代类型可能别名；
- `char` / `omnipotent char` 可以别名任何类型。

`!tbaa` 通常挂在 load/store 上：

```llvm
%v = load i32, ptr %p, !tbaa !1
store float 0.0, ptr %q, !tbaa !2
```

简化示意：

```llvm
!0 = !{!"Simple C/C++ TBAA"}
!1 = !{!"int", !0}
!2 = !{!"float", !0}
```

现代 LLVM 除了这种标量 TBAA，还支持 **struct-path aware TBAA**，用更复杂的 metadata 描述结构体字段路径。

TBAA 依赖 C/C++ 的严格别名规则：如果程序通过不兼容类型的指针访问同一块内存，行为未定义，编译器可以据此做 `NoAlias` 假设。`-fno-strict-aliasing` 会关闭这类元数据。

### 3.4 GlobalsAA：全局变量的 Mod/Ref

`GlobalsModRef.cpp` 提供模块级的分析：

- `llvm/lib/Analysis/GlobalsModRef.cpp`

它针对**地址没有被取走**的全局变量，提供较精确的别名和 Mod/Ref 信息，并跟踪函数是否只读/不访问内存（类似 `const`/`pure`）。它属于模块级 AA，通常由管线在模块层加入。

例如：

```llvm
@g = global i32 0

define i32 @read() {
  %v = load i32, ptr @g
  ret i32 %v
}

define void @write(i32 %x) {
  store i32 %x, ptr @g
  ret void
}
```

`@g` 的地址没有被取走，GlobalsAA 可以知道 `read` 只读 `@g`、`write` 会写 `@g`；如果 `@g` 被传给未知函数或地址逃逸，分析会保守化。

### 3.5 其他 AA

LLVM 里还有：

- `ScalarEvolutionAliasAnalysis.cpp`：借助 SCEV 判断某些指针表达式的关系；
- `ObjCARCAliasAnalysis.cpp`：面向 Objective-C ARC 的分析；
- 目标后端可以注册 target-specific AA；
- `AliasSetTracker.cpp`：不是 AA 本身，而是用 AA 把内存访问分组成 alias set 的辅助工具。

不同 AA 负责不同来源的信息，`AAResults` 把它们组合起来使用。

## 四、元数据与源码属性

### 4.1 `noalias` 参数属性

C 的 `restrict` 通常映射到 LLVM 的 `noalias` 参数属性：

```llvm
define void @add(ptr noalias %c, ptr noalias %a, ptr noalias %b) {
  ...
}
```

大体上，它承诺：在函数执行期间被修改的、通过该指针访问的内存，不会与不基于该指针的访问重叠；这和 C 的 `restrict` 类似，具体语义见 LangRef。前端用 `restrict` / `__restrict` 表达这个意图。

### 4.2 `!alias.scope` 和 `!noalias`

这两个元数据描述的是“访问集合”之间的不别名关系，不是单条指令自己的属性：

```llvm
!dom = !{!dom, !"D"}
!S1  = !{!S1, !dom, !"S1"}
!S1List = !{!S1}

%a = load i32, ptr %p, !alias.scope !S1List
%b = load i32, ptr %q, !noalias !S1List
```

- `%a` 属于 scope S1；
- `%b` 声明不碰 S1；
- 在同一个 domain 内，`%b.noalias ⊇ %a.alias`，所以 `%a` 和 `%b` 不别名。

规则：同一个 domain 内，如果一条指令的 `alias.scope` 集合是另一条指令的 `noalias` 集合的子集（或相等），两个访问就不别名。

Domain 用来隔离不同来源的 scope；例如内联时用新 domain 组合多份 noalias 信息。单条指令可以同时带 `!alias.scope` 和 `!noalias`，但要判断别名关系，需要另一条访问配对。

优化 pass 可以在循环版本化、向量化等场景中生成这些元数据，让后续分析知道“这两组访问互不干扰”。

### 4.3 `!tbaa`

TBAA 元数据通常挂在 load/store 上：

```llvm
%v = load i32, ptr %p, !tbaa !1
store float 0.0, ptr %q, !tbaa !2
```

简化示意：

```llvm
!0 = !{!"Simple C/C++ TBAA"}
!1 = !{!"int", !0}
!2 = !{!"float", !0}
```

`int` 和 `float` 在类型树上不同，可以判定为 `NoAlias`；但如果涉及 `char`/`omnipotent char`，就要保守处理。

**元数据是“承诺”**：错误的 `!tbaa`、`!alias.scope`、`!noalias` 会让编译器做出错误优化。前端和优化 pass 必须保证元数据语义正确。

## 五、AA 在优化中的应用

### 5.1 GVN：load 消除和 store 转发

```c
*p = 1;
*q = 2;
int x = *p;
```

如果 `p` 和 `q` 可能别名，编译器不能假设 `*p` 还是 1：它可能被 `*q = 2` 完全或部分改写。

如果 AA 返回 `NoAlias(p, q)`，编译器就可以：

- 消除对 `*p` 的重新 load；
- 把 `x` 直接替换成 1；
- 后续 DSE 也可以利用这个信息。

### 5.2 DSE：死存储消除

DSE 要删的是“写入之后、被覆盖或再也没人读”的 store。

正确的条件是：**后面的 store 必须确定覆盖前面的 store**（MustAlias，且写范围覆盖），前面的 store 才是死的。例如：

```c
*p = 1;
*p = 2;      // 同一地址，第二条完全覆盖第一条
```

或者：

```c
*p = 1;
*q = 2;      // q 与 p MustAlias，且写入范围覆盖
```

如果 `p` 和 `q` **不会别名**（NoAlias），第二条 store 根本不会碰 `*p`，第一条仍然有效：

```c
*p = 1;
*q = 2;
int x = *p;  // p/q NoAlias 时，x 一定是 1
```

所以 DSE 对别名结果的用法是：

- MustAlias：在写范围覆盖时，后面的 store 可以杀死前面的 store；
- MayAlias：可能覆盖，也可能不覆盖，保守处理；
- NoAlias：后面的 store 不会覆盖前面的 store，不能因此删除前面的 store。

`llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp` 里判断完全覆盖时会检查 `AA.isMustAlias(KillingPtr, DeadPtr)`。

如果 `*p` 在整个函数里确实没有任何读取，而且这块内存没有其他观察者（例如不逃逸的局部 `alloca`），第一条 store 也可能因为“没人读”而变成死存储；但这与 `p`、`q` 是否别名无关。对于全局变量、逃逸指针或可能被其他线程观察的内存，不能仅凭函数内没有 load 就删除 store。

### 5.3 LICM：把 load 提到循环外

```c
for (int i = 0; i < n; ++i) {
  int v = *p;
  a[i] = v + i;
}
```

如果循环里没有 store 可能改写 `*p`，并且这个 load 可以安全地提前执行（例如不会 trap），load 可以被提升到循环外；这需要 AA 证明循环内的 store 与 `p` 不别名。

### 5.4 循环向量化

```c
for (int i = 0; i < n; ++i)
  c[i] = a[i] + b[i];
```

如果 `c` 可能和 `a`、`b` 重叠，直接向量化可能改变语义，需要依赖检查。LLVM 的 `LoopAccessAnalysis` 会：

- 用 AA 判断依赖；
- 生成运行时别名检查；
- 或者生成向量化 + 标量回退的 versioning。

如果参数有 `restrict`/`noalias`，这些检查可能被省掉。

### 5.5 AliasSetTracker

`AliasSetTracker` 用 AA 把函数内的内存访问分成若干 alias set。同一个 set 里的访问可能互相别名，不同 set 之间不会。一些优化 pass 用它来批量判断“这个循环有没有可能改写某块内存”。

## 六、如何观察和调试

### 6.1 用 aa-eval 打印别名查询结果

LLVM 自带一个 `aa-eval` pass，会枚举函数中的指针/load/store/call，打印别名和 Mod/Ref 查询结果：

```bash
opt -passes=aa-eval \
    -aa-pipeline=basic-aa \
    -print-all-alias-modref-info \
    -disable-output input.ll
```

输出会包含每个查询的结果（`NoAlias`、`MayAlias`、`PartialAlias`、`MustAlias`）以及最后的统计摘要。

### 6.2 指定 AA 管线

```bash
opt -passes=aa-eval \
    -aa-pipeline=basic-aa,tbaa,scoped-noalias-aa \
    -print-all-alias-modref-info \
    -disable-output input.ll
```

可以按需组合：

- 只跑 BasicAA；
- 加上 TBAA；
- 加上 ScopedNoAliasAA；
- 用 `-disable-basic-aa` 隔离掉 BasicAA，观察其他 AA 的结果。

### 6.3 查看元数据相关的查询

对于 TBAA 和 scoped noalias，可以加上：

```bash
opt -passes=aa-eval \
    -aa-pipeline=basic-aa,tbaa,scoped-noalias-aa \
    -evaluate-aa-metadata \
    -print-all-alias-modref-info \
    -disable-output input.ll
```

`-evaluate-aa-metadata` 是隐藏选项，测试里常用它验证元数据是否生效。

### 6.4 调试输出

- `-aa-trace`：打印每次别名查询和结果（需要 assertions/debug 构建）；
- `-debug-only=basicaa`：BasicAA 的调试输出；
- `-debug-only=globalsmodref-aa`：GlobalsAA 的调试输出；
- `-debug-only=aa`：AAResults 聚合层的调试输出。

这些都需要带断言/调试信息的 LLVM 构建。

### 6.5 测试

相关测试目录：

- `llvm/test/Analysis/BasicAA/`
- `llvm/test/Analysis/TypeBasedAliasAnalysis/`
- `llvm/test/Analysis/ScopedNoAliasAA/`
- `llvm/test/Analysis/GlobalsModRef/`

很多测试直接用 `opt -passes=aa-eval -print-all-alias-modref-info` 来断言别名查询结果。

## 七、局限与常见误解

**“MayAlias 就是它们一定别名。”**

不是。`MayAlias` 表示“无法证明不别名”，可能别名，也可能不别名。它是保守结果，不是确定结论。

**“NoAlias 就是两个指针不相等。”**

不一定。LLVM 的文档特别指出：两个指向常量内存的指针即使值相等，也可以同时是 `NoAlias` 和 `MustAlias`，因为常量内存不会被写，不存在写依赖。`NoAlias` 表达的是“不存在会互相影响的内存依赖”，不是简单的指针值比较。

**“AA 就是 points-to 分析。”**

LLVM 的 `AliasAnalysis` 接口主要回答两两内存范围是否别名，以及 Mod/Ref；它不提供完整的 points-to 集合。某些实现内部会用 points-to 思想，但接口不是 points-to 分析。

**“TBAA 总是安全的。”**

TBAA 依赖源语言的严格别名规则。如果程序违反规则，编译器可以假设 `NoAlias`；这时“错误优化”是程序未定义行为的结果，不是编译器 bug。用 `-fno-strict-aliasing` 可以关闭这类假设。

**“MemorySSA 就是别名分析。”**

不是。MemorySSA 是内存的 def-use/依赖表示，它构建时会使用别名分析，但它本身不回答“两个指针是否别名”。两者是不同层次的东西。

**“元数据可以随便加。”**

`!tbaa`、`!alias.scope`、`!noalias` 都是语义承诺。错误的元数据会直接导致 miscompile。手工写 IR 或写 pass 时要特别小心。

## 八、总结

- 别名分析回答“两个内存范围是否可能重叠”，返回 `NoAlias` / `MayAlias` / `PartialAlias` / `MustAlias`。
- LLVM 用 `MemoryLocation` 描述访问，用 `AAResults` 聚合多个 AA 实现。
- 常见实现：
  - `BasicAA`：无状态的基础分析；
  - `ScopedNoAliasAA`：`!alias.scope` / `!noalias`；
  - `TypeBasedAA`：TBAA / 严格别名；
  - `GlobalsAA`：全局变量的 Mod/Ref。
- `noalias` 参数属性、`restrict`、TBAA 元数据都是给编译器的“不别名承诺”。
- AA 是 GVN、DSE、LICM、循环向量化等优化的正确性基础；错误的 `NoAlias` 会直接导致 miscompile。
- 观察手段：`opt -passes=aa-eval -aa-pipeline=... -print-all-alias-modref-info`、`-aa-trace`、`-debug-only=basicaa` 等。

## 九、参考资料

- LLVM, *Alias Analysis*：`llvm/docs/AliasAnalysis.rst`（在线：<https://llvm.org/docs/AliasAnalysis.html>）
- LLVM LangRef（`noalias`、`!tbaa`、`!alias.scope` 等）：<https://llvm.org/docs/LangRef.html>
- LLVM 源码：
  - `llvm/include/llvm/Analysis/AliasAnalysis.h`
  - `llvm/lib/Analysis/AliasAnalysis.cpp`
  - `llvm/include/llvm/Analysis/MemoryLocation.h`
  - `llvm/lib/Analysis/MemoryLocation.cpp`
  - `llvm/lib/Analysis/BasicAliasAnalysis.cpp`
  - `llvm/lib/Analysis/ScopedNoAliasAA.cpp`
  - `llvm/lib/Analysis/TypeBasedAliasAnalysis.cpp`
  - `llvm/lib/Analysis/GlobalsModRef.cpp`
  - `llvm/lib/Analysis/ScalarEvolutionAliasAnalysis.cpp`
  - `llvm/lib/Analysis/ObjCARCAliasAnalysis.cpp`
  - `llvm/lib/Analysis/AliasSetTracker.cpp`
  - `llvm/lib/Analysis/AliasAnalysisEvaluator.cpp`
  - `llvm/lib/Analysis/LoopAccessAnalysis.cpp`
  - `llvm/lib/Transforms/Scalar/GVN.cpp`
  - `llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp`
  - `llvm/lib/Transforms/Scalar/LICM.cpp`
- LLVM 测试：
  - `llvm/test/Analysis/BasicAA/`
  - `llvm/test/Analysis/TypeBasedAliasAnalysis/`
  - `llvm/test/Analysis/ScopedNoAliasAA/`
  - `llvm/test/Analysis/GlobalsModRef/`