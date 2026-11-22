---
title: TableGen 讲解与语法：LLVM 后端里那张"代码生成的代码"
date: 2026-11-20 21:20:00
tags:
  - LLVM
  - TableGen
  - Backend
categories:
  - 编译器
---

TableGen 是 LLVM 自带的一门"用来生成代码的 DSL"。后端写指令、写寄存器、写选择模式时，面对的是大量**结构高度重复**的声明——如果全部手写，光一个指令集就能堆出几万行几乎一模一样的 C++。TableGen 把这种重复抽成"描述 + 规则"，再由 `llvm-tblgen` 编译成 `.inc` 头文件，供 C++ 侧直接 `#include`。

<!-- more -->

## 一、TableGen 解决什么问题

后端代码里有两类东西很难手写维护：

1. **枚举与表格**：每个指令一个枚举值、一个打印名、一个操作数列表、一个汇编串……它们天然适合用"表"描述。
2. **模式匹配**：DAG 到指令的匹配规则成千上万，每条都是"IR 的某个结构 → 某条指令"的映射。

TableGen 的想法是：把"表"本身写出来，让 `tblgen` 替你展开成 C++。它和 C 宏不同——宏只是文本替换，TableGen 有真正的**类型**（类型、记录、类、多类、列表、DAG），能在编译期做校验和推导。

一句话：**TableGen = 用声明式语法描述数据结构，再用模板生成代码。**

## 二、最基础的三个概念

### 2.1 记录（Record）

一切 TableGen 声明的最终产物都是一个 **Record**（记录）。你可以把它想成一个"带名字的 struct 实例"，里面是一堆**字段 = 值**。

### 2.2 类（class）与定义（def）

- `class` 是"模板/抽象描述"，不会被实例化出来。
- `def` 是"具体的定义"，最终会变成一条记录。

```tablegen
// class：定义形状
class Register<bits<5> Num, string Name> {
  bits<5> num = Num;
  string name = Name;
  string asm = !strconcat("r", Name);
}

// def：实例化
def R0 : Register<0, "0">;
def R1 : Register<1, "1">;
```

这里 `Register` 是类，`R0`、`R1` 是定义。`def R0 : Register<0, "0">` 意思是"按 `Register` 的形状创建一个叫 `R0` 的记录，参数分别是 `0` 和 `"0"`"。

### 2.3 多类（multiclass）与 defm

`multiclass` 是"一次生成多个 def 的宏"，用 `defm` 展开。它特别适合生成"一族"指令——比如同一操作的不同位宽、不同地址空间。

```tablegen
multiclass CVT_TO_GENERIC<string Str, bit Supports32 = 1> {
  def "" : Inst<(outs B32:$dst), (ins B32:$src), "cvta." # Str # ".u32">;
  def _64 : Inst<(outs B64:$dst), (ins B64:$src), "cvta." # Str # ".u64">;
}

foreach space = ["local", "shared", "global"] in {
  defm Cvta_#space : CVT_TO_GENERIC<space>;
}
```

这会展开出 `Cvta_local`、`Cvta_local_64`、`Cvta_shared`、`Cvta_shared_64`……一套指令。注意这里用了两个还没讲到的语法：`#`（字符串拼接）和 `foreach`（循环）。

## 三、数据类型

TableGen 内建的数据类型：

| 类型 | 写法 | 说明 |
| --- | --- | --- |
| `bit` | `0` / `1` | 单比特 |
| `bits<N>` | `{0, 1, 1}` | N 位位段 |
| `int` | `42` | 有符号整数 |
| `string` | `"foo"` | 字符串 |
| `code` | `[{ ... }]` | 代码块，原样嵌入生成的 C++ |
| `list<X>` | `[a, b, c]` | 元素类型为 X 的列表 |
| `dag` | `(op a, b)` | DAG 节点，指令选择的输入 |
| `class`/`def` 名 | `Register<...>` | 记录的引用 |

一个容易踩的坑：**`bits<N>` 的索引方向和手写的相反**。`bits<5>{0,1,1}` 的 `0` 是最低位还是最高位？TableGen 里下标 `bits[0]` 是**最低有效位**（LSB）。

### 3.1 `dag` 类型详解

`dag` 是 TableGen 里最特殊、也最"有结构"的一种类型。它的中文含义是 **directed acyclic graph（有向无环图）**，但你在写后端时更多是把一个 `dag` 当成"**一棵带名字的树节点**"来理解。

#### 基本语法

```tablegen
(operator arg0, arg1, arg2, ...)
```

- **`operator`（操作符）**：位于括号内第一个位置，是整个节点的"标签"。它可以是一个 `def`/类实例的名字，也可以是 `outs`、`ins`、`set` 这类特殊标记。
- **后面的 `arg0, arg1, ...`（参数/操作数）**：是节点的子节点，可以是 `dag`（嵌套成树）、记录引用、`bits`、`int` 等。

举个最直白的例子，一个"加"节点：

```tablegen
(add i32:$a, i32:$b)
```

它表示一个以 `add` 为操作符、带两个子节点 `i32:$a` 和 `i32:$b` 的 DAG。

#### 参数里的类型与 `$` 命名

每个参数通常写成 `类型:$名字` 的形式：

```tablegen
(add GPR32:$a, GPR32:$b)
```

- `GPR32` 是**类型约束**：这个子节点必须是一个 GPR32 寄存器的值。
- `$a` 是**变量名（var）**：给这个子节点起个名字，方便在同一模式里其他地方引用（比如把 `$a` 同时用在 `outs` 和 `Pattern` 里）。
- 也可以只有名字不带类型约束，或者只有类型不带名字，甚至什么都不带。

> 注意：`$` 名字**必须先在 `outs`/`ins`（或模式里）声明过**，后面才能引用，否则 tblgen 会报"找不到"的错误。这一点在第七节"常见坑速查"里也有提到。

#### 嵌套：dag 组成树

`dag` 的子节点本身也可以是 `dag`，这样一层套一层就构成了一棵模式树，正好对应 IR/SelectionDAG 里的表达式结构：

```tablegen
(mul GPR32:$a, (add GPR32:$b, GPR32:$c))
```

这表示"`$a` 乘以（`$b` 加 `$c`）"这样的一个乘法表达式，其中加法的结果作为乘法的右操作数。

#### 在指令定义中的实际用途

`dag` 最常见的两个使用场景，一个是**操作数列表**，一个是**匹配模式**。

**① 操作数列表 `outs` / `ins`**

`outs`（输出）和 `ins`（输入）本身就是 `dag`，只是它们的操作符是固定的 `outs` / `ins` 标记，后面列出一组带 `$` 名字的寄存器：

```tablegen
class Inst<dag outs, dag ins, string asmstr> {
  dag OutOperandList = outs;
  dag InOperandList = ins;
  string AsmString = asmstr;
}

def ADD : Inst<(outs GPR32:$dst), (ins GPR32:$a, GPR32:$b), "add $dst, $a, $b">;
```

这里 `(outs GPR32:$dst)` 声明"这条指令输出一个叫 `$dst` 的 GPR32 寄存器"，`(ins GPR32:$a, GPR32:$b)` 声明"输入 `$a`、`$b` 两个 GPR32"。`$dst`、`$a`、`$b` 这些名字随后在汇编串 `"add $dst, $a, $b"` 里被引用。

**② 匹配模式 `Pattern`**

指令选择的 `Pattern` 是一个 `list<dag>`，描述"这条指令匹配什么样的 SelectionDAG 结构"：

```tablegen
def ADD : Inst<(outs GPR32:$dst), (ins GPR32:$a, GPR32:$b), "add $dst, $a, $b",
               [(set GPR32:$dst, (add GPR32:$a, GPR32:$b))]>;
```

这里 `Pattern` 是 `[(set ...)]`，里面又套了一个 `dag`。`(add GPR32:$a, GPR32:$b)` 表示匹配 IR 里的一个加法节点，`(set GPR32:$dst, ...)` 表示把加法结果"写入" `$dst`。tblgen 会把这些模式交给 SelectionDAGISel 的匹配器，编译成一张自动机（详见第七节）。

#### 为什么 `outs`/`ins` 也叫 dag

可能你会疑惑：`(outs GPR32:$dst)` 看起来只是"一堆寄存器"，为什么也叫 `dag`？

因为在 TableGen 眼里，`outs` 就是那个 `dag` 的**操作符**，后面每个 `GPR32:$dst` 都是它的一个**子节点**。把操作数列表、匹配模式统一成 `dag`，是为了让后端能对"指令的形状"做统一的解析和遍历——这也是为什么指令类里 `outs`、`ins` 的字段类型都是 `dag` 而不是 `list`。

#### 小结

| 要点 | 说明 |
| --- | --- |
| 写法 | `(operator arg0, arg1, ...)` |
| 操作符 | `def`/类实例名，或 `outs`/`ins`/`set` 等特殊标记 |
| 子节点 | 可以嵌套 `dag`，也可为寄存器、`bits`、`int` 等 |
| `类型:$名字` | 给子节点加类型约束 + 变量名 |
| 用途 | 操作数列表（`outs`/`ins`）、匹配模式（`Pattern`） |

## 四、操作符与表达式

### 4.1 字符串拼接 `#`

```tablegen
"cvta." # Str # ".u32"   // 结果是 "cvta.local.u32"
```

`#` 不只用于字符串，也用于 `bits<N>` 的连接和 `list` 的连接。

### 4.2 let：局部覆盖字段

想在某个类内部临时改字段，用 `let`：

```tablegen
class Foo {
  int a = 1;
  int b = 2;
}

def Bar {
  let a = 10;
}
```

等价于：

```tablegen
def Bar : Foo { let a = 10; }
```

`let ... in` 则是对**一系列**定义批量生效，在 multiclass 里很常见。

### 4.3 带参的类：模板（template）

类的参数列表就是模板参数，可以带默认值：

```tablegen
class Inst<dag outs, dag ins, string asmstr, list<dag> pattern = []> {
  dag OutOperandList = outs;
  dag InOperandList = ins;
  string AsmString = asmstr;
  list<dag> Pattern = pattern;
}
```

实例化时按位置传参：`Inst<(outs GPR32:$dst), (ins GPR32:$src), "add">`。

## 五、条件、循环与断言

### 5.1 `foreach`

```tablegen
foreach i = [0, 1, 2, 3] in {
  def Reg#i : Register<i, !cast<string>(i)>;
}
```

生成 `Reg0`、`Reg1`、`Reg2`、`Reg3`。

### 5.2 `if`（TableGen 7 之后引入）

```tablegen
def X {
  string a = if<true, "yes", "no">;
}
```

### 5.3 `assert`

```tablegen
assert !eq(Num, 0), "寄存器编号不能为 0";
```

`assert` 在编译期做检查，失败会让 `llvm-tblgen` 报错——这是让"表"安全起来的关键手段。

## 六、bang 操作符（`!` 开头）

`!` 开头的都是编译期函数，是 TableGen 里最"编程"的部分。常用几个：

| 操作符 | 作用 |
| --- | --- |
| `!strconcat(a, b)` | 字符串拼接（比 `#` 更显式） |
| `!cast<T>(x)` | 类型转换 |
| `!eq(a, b)` / `!ne(a, b)` | 比较 |
| `!add(a, b)` / `!mul(a, b)` | 算术 |
| `!listconcat(a, b)` | 列表拼接 |
| `!foreach(pat, list, expr)` | 列表映射 |
| `!filter(pred, list)` | 列表过滤 |
| `!foldl(init, list, expr)` | 列表归约 |
| `!if(cond, t, f)` | 条件表达式 |

```tablegen
def Max : int !if(!gt(3, 5), 3, 5);   // 5
```

## 七、DAG 与指令选择

指令选择里最核心的字段是 `Pattern`，它是一个 `dag`，描述"这条指令匹配什么样的 SelectionDAG 结构"。这也是 TableGen 语法里最特别、最难理解的部分。

```tablegen
def ADD : Inst<(outs GPR32:$dst), (ins GPR32:$a, GPR32:$b),
               "add $dst, $a, $b",
               [(set GPR32:$dst, (add GPR32:$a, GPR32:$b))]>;
```

这里 `(add GPR32:$a, GPR32:$b)` 是一个 DAG：`add` 是操作，`GPR32:$a`、`GPR32:$b` 是"参数 + 名字"。`set` 表示"写入"。tblgen 会把这些模式交给 SelectionDAGISel 的匹配器，编译成一张自动机。

`$dst` 这种带 `$` 的是**变量（var）**，在 DAG 里表示"我给它起个名字，后面好引用"，同时约束它的类型。

## 八、include 与代码片段

### 8.1 `include`

```tablegen
include "llvm/IR/DerivedTypes.td"
include "NVPTXInstrFormats.td"
```

### 8.2 `code` 片段：往生成文件里塞原始 C++

```tablegen
class Foo {
  code extra = [{
    // 这里的内容会原样进 .inc
    static const char *getName() { return "foo"; }
  }];
}
```

`code` 类型（`[{ ... }]` 语法）是后端往生成的头文件里注入自定义 C++ 的通道，常配合 `subtarget` feature 谓词使用。

## 九、为什么要用 `tablegen`（而不是手写）

把上面串起来看，TableGen 的价值在三层：

1. **去重**：一个 multiclass 展开几十条指令，只写一次。
2. **约束**：类型系统 + `assert` 把大量错误提前到生成期，而不是等 C++ 编译或运行期。
3. **关联**：指令的枚举、操作数、汇编串、匹配模式写在**同一处**，不会像手写那样散落三处导致不一致。

代价是：调试生成代码时，你看到的是 tblgen 展开后的 `.inc`，不是直接写的 `.td`，初学时会觉得"断点没法打在源头上"。

## 十、结合 NVPTX 后端看一个实际场景

以 NVPTX 后端里的 `cvta`（地址空间转换指令，PTX 的 convert address）为例，对照着看每一步的 TableGen 语法。它定义在 `llvm/lib/Target/NVPTX/NVPTXIntrinsics.td` 中：

```tablegen
// 1) 类：定义 NVPTX 指令的通用形状
class BasicNVPTXInst<dag outs, dag ins, string asmstr, list<dag> pattern = []>
    : Instruction<outs, ins, asmstr, pattern, []>;

// 2) multiclass：把"cvta 到各地址空间"这一族一次性展开
multiclass NG_TO_G<string Str, bit Supports32 = 1, list<Predicate> Preds = []> {
  def "" : BasicNVPTXInst<(outs B32:$result), (ins B32:$src),
                          "cvta." # Str # ".u32">, Requires<Preds>;
  def _64 : BasicNVPTXInst<(outs B64:$result), (ins B64:$src),
                           "cvta." # Str # ".u64">, Requires<Preds>;
}

// 3) foreach：枚举地址空间，分别实例化
foreach space = ["local", "shared", "global"] in {
  defm Cvta_#space : NG_TO_G<space>;
}

// 4) 谓词（feature）在 .inc 里变成 C++ 里的条件
defm Cvta_shared_cluster : NG_TO_G<"shared::cluster", false, [hasClusters]>;
```

展开后 `llvm-tblgen` 会生成 `NVPTXGenInstrInfo.inc`，里面有：

```cpp
enum {
  NVPTX::Cvta_local,
  NVPTX::Cvta_local_64,
  NVPTX::Cvta_shared,
  NVPTX::Cvta_shared_64,
  NVPTX::Cvta_global,
  NVPTX::Cvta_global_64,
};
```

后端的 `NVPTXISelDAGToDAG.cpp` 或 `NVPTXAsmParser.cpp` 再直接引用这些枚举和 `getOperationName` 之类的访问器，不需要自己去维护编号和字符串的对应关系——这就是"一处描述、处处一致"。

> 说明：以上 NVPTX 片段是演示性质的简化写法，用于展示语法；实际 NVPTX 后端的 `.td` 以仓库内 `llvm/lib/Target/NVPTX/` 为准。

## 十一、常见坑速查

| 现象 | 原因 |
| --- | --- |
| `bits<N>` 顺序不对 | `bits[0]` 是最低位，别按数组直觉 |
| multiclass 里 `def` 不带名字 | 需要用 `defm` 才能展开，裸 `def` 在 multiclass 里不是这么用的 |
| `#` 拼接 string 报类型错误 | 两边的类型要一致，先 `!cast<string>` 或直接用 `!strconcat` |
| DAG 里 `$dst` 找不到 | `$` 名字必须在 `outs`/`ins` 里声明过 |
| 生成文件里找不到某个枚举 | 可能被 `Requires<[...]>` 的 feature 谓词门控了，feature 没开就不生成 |

## 十二、一句话总结

TableGen 是 LLVM 后端里把"重复的指令/寄存器/匹配规则"抽象成声明式表格、再由 `llvm-tblgen` 展开成 C++ 的 DSL——`class`/`def`/`multiclass` 负责组织，`bits`/`list`/`dag` 负责类型，`#`、`foreach`、`!` 操作符负责编译期计算，最终产物是可直接 `#include` 的 `.inc` 文件；学会它，等于掌握了读懂任何一个 LLVM 后端 `.td` 树的钥匙。

---

>  官方仓库`llvm/docs/TableGen/` 下有 `LangRef.rst`（语法全解）、`BackEnds.rst`、`ProgRef.rst`可供参考


一句话总结一下