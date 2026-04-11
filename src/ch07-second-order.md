## 第七章 二阶类型系统：多态与抽象

> 本章整合自 Cardelli《Type Systems》§4 和 TAPL 第23-29章。二阶类型系统引入了类型量化，是现代多态语言（ML、Haskell、Java泛型）的理论基础。

> **阅读提示**：本章的信息密度高于前几章。7.1节（参数化多态）是最核心的内容，务必结合编程语言对照理解 \\(\forall X.T\\) 的含义。7.2节（存在类型）和7.3节（类型算子）是扩展阅读，初读时理解直觉即可，不必纠结形式化细节。本章的关键收获是：理解 \\(\forall\\) 和 \\(\exists\\) 如何分别在类型层面实现"泛化"和"隐藏"。

一阶类型系统中的类型是固定的（如 `Bool → Bool`），不能表达"对任意类型都适用"的函数。第6章的积类型、和类型等都是具体的——每对类型参数都产生一个不同的类型。二阶类型系统通过**类型量化**解决了这个问题，允许编写真正多态的函数。

### 7.1 参数化多态（Parametric Polymorphism）

参数化多态允许函数对"任意类型"进行抽象，用全称量化 \\(\forall X.T\\) 表示。

**System F（二阶Lambda演算）的语法扩展：**

$$T ::= \ldots \mid X \mid \forall X.T$$
$$t ::= \ldots \mid \Lambda X.t \mid t\ [T]$$

- \\(\Lambda X.t\\)：类型抽象，将类型参数 \\(X\\) 绑定为抽象
- \\(t\ [T]\\)：类型应用，将具体类型 \\(T\\) 代入

> **类比理解**：\\(\lambda x.t\\) 是对**值**的抽象（把值参数化），\\(\Lambda X.t\\) 是对**类型**的抽象（把类型参数化）。相应地，\\(t_1\ t_2\\) 是对**值**的应用，\\(t\ [T]\\) 是对**类型**的应用。大写 \\(\Lambda\\) 和方括号 \\([\ ]\\) 是特意设计的，用以区分值层面和类型层面的操作。

**类型规则：**

$$\frac{\Gamma, X \vdash t : T}{\Gamma \vdash \Lambda X.t : \forall X.T} \text{(TAbs)} \quad \frac{\Gamma \vdash t : \forall X.T}{\Gamma \vdash t\ [T'] : [X \mapsto T']T} \text{(TApp)}$$

**示例：多态恒等函数**

$$\Lambda X.\lambda x:X.x : \forall X. X \to X$$

使用时通过类型应用实例化：

$$id\ [\text{Bool}] : \text{Bool} \to \text{Bool}$$
$$id\ [\text{Nat}] : \text{Nat} \to \text{Nat}$$

> 这正是Java泛型 `<T> T id(T x)` 和Haskell `id :: a -> a` 的理论基础。

> **Zig与参数化多态**：Zig的泛型基于 `comptime`（编译期计算），与System F的 \\(\forall X.T\\) 有本质区别：
>
> | 维度 | System F (\\(\forall X.T\\)) | Java泛型 | Zig `comptime T: type` |
> |------|--------------------------|----------|------------------------|
> | 类型参数 | 量化变量 \\(X\\) | 擦除到Object | 编译期值 `type` |
> | 实例化 | 类型应用 \\(t\ [T]\\) | 类型擦除 | 单态化（为每种类型生成代码） |
> | 约束 | 无（可加kind） | extends | `@typeInfo` 编译期检查 |
>
> ```zig
> // Zig的多态恒等函数——comptime T: type 将类型作为编译期参数
> fn identity(comptime T: type, value: T) T {
>     return value;
> }
> // 使用：identity(i32, 42) → 在编译期生成 i32 版本
> ```
>
> Zig的方式更接近C++模板的单态化，但错误信息远比模板清晰——因为Zig在编译期执行的是**普通代码**而非模板元编程。

> **System F的可判定性**：在Church风格（项携带类型注解）下，System F的类型检查是可判定的，因为类型注解提供了足够的信息。然而，在Curry风格（不带类型注解）下，System F的类型推断是**不可判定的**——不存在算法能在有限时间内为任意项推断出最一般类型。这正是实用语言（如ML、Haskell）采用let多态（9.4节）而非完整System F的原因：let多态牺牲了部分表达能力，换取了类型推断的可判定性。

### 7.2 存在类型与数据抽象

存在类型 \\(\exists X.T\\) 表达"存在某个类型 \\(X\\) 使得 \\(T\\) 成立"——它隐藏了具体类型，只暴露接口。

**语法扩展：**

$$T ::= \ldots \mid \exists X.T$$

**直觉理解：** 存在类型像一个"包"（package），包含一个隐藏的类型和一个使用该类型的值。用户只能通过暴露的接口操作，不能直接访问内部类型。

**示例：计数器抽象**

$$\exists C.\{ \text{new}: C, \text{get}: C \to \text{Nat}, \text{inc}: C \to C \}$$

这里 \\(C\\) 是计数的内部表示类型（可能是Nat，也可能是其他实现），用户不知道也不需要知道具体是什么。

**编程语言对照：**

| 语言 | 存在类型的体现 | 隐藏的类型 | 暴露的接口 |
|------|--------------|-----------|-----------|
| ML | `module type SIG = sig type t val create : t ... end` | `t` 的具体类型 | 操作函数 |
| Java | `interface Counter { Object newCounter(); int get(Object c); }` | `Object` 的实际类型 | 方法签名 |
| Rust | `trait Counter { type State; fn new() -> Self::State; fn get(s: &Self::State) -> i32; }` | `State` 的具体类型 | trait方法 |

> 存在类型是**抽象数据类型（ADT）**的理论基础。ML的 `module` 系统和Java的 `interface` 都体现了存在类型的思想。Cardelli指出，参数化多态和存在类型共同构成了数据抽象的完整理论基础。

### 7.3 类型算子

类型算子（type operators）是"以类型为输入、产生类型为输出"的函数，用 \\(\lambda X.T\\) 表示。

**示例：** 定义一个类型算子

$$\text{Pair} = \lambda X.\lambda Y.\{1:X, 2:Y\}$$

那么 \\(\text{Pair}\ [\text{Bool}]\ [\text{Nat}] = \{1:\text{Bool}, 2:\text{Nat}\}\\)。

> 类型算子使得类型层面的计算成为可能，是高阶类型系统的基础。System Fω（TAPL第29章）将类型算子和多态结合，提供了极其强大的类型抽象能力。

**本章小结：**
1. \\(\forall X.T\\)（参数化多态）：对**任意类型**抽象——泛化，让你写一个函数适用于多种类型
2. \\(\exists X.T\\)（存在类型）：**隐藏具体类型**——抽象，让用户只看接口不看实现
3. \\(\lambda X.T\\)（类型算子）：类型层面的函数——构造，让你组合和复用类型定义
4. 三者共同构成数据抽象的完整理论基础，分别对应编程语言中的泛型、接口/ADT、类型别名

#### 本章练习

1. 用System F写出多态的常函数 \\(K = \Lambda X.\Lambda Y.\lambda x:X.\lambda y:Y.x\\)，并推导其类型。
2. 解释 \\(\forall X.X \to X\\) 和 \\(\exists X.X \to X\\) 的区别。哪个可以用来构造值？哪个不能？
3. 为什么说存在类型是抽象数据类型的理论基础？

---
