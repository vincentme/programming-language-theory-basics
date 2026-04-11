## 第六章 一阶类型系统：基本类型构造

> 本章整合自 Cardelli《Type Systems》§3 和 TAPL 第10-13章、第20章。第5章介绍了STLC的最小核心，本章展示STLC如何扩展为更接近实际语言的类型系统。

第5章建立的STLC只包含函数类型，表达力有限——无法表示数字、元组、列表等常见数据结构。一阶类型系统（First-Order Type Systems）在STLC的基础上增加了基础类型、积类型、和类型、记录类型和递归类型等构造。"一阶"意味着类型中不含量化（\\(\forall\\)、\\(\exists\\)）——类型是具体的，不含类型变量，这与第7章的"二阶"类型系统形成对比。这些构造足以表达大多数常见的数据结构。

### 6.1 基础类型

STLC的核心只有函数类型 \\(T_1 \to T_2\\)。实际的编程语言还需要基础类型：

| 类型     | 值                   | 操作                   | 编程语言对照       | Zig对照              |
| -------- | -------------------- | ---------------------- | ------------------ | -------------------- |
| Unit     | `unit`               | 无                     | `void`、`null`     | `void`               |
| Bool     | `true`, `false`      | 条件表达式             | `bool`             | `bool`               |
| Nat      | `0`, `1`, `2`, ...   | `succ`, `pred`, `iszero` | `int`           | `u8`..`u128`/`i8`..`i128`（大小明确） |

**类型规则（以Bool为例）：**

$$\frac{}{\Gamma \vdash \text{true} : \text{Bool}} \text{(True)} \quad \frac{}{\Gamma \vdash \text{false} : \text{Bool}} \text{(False)}$$

$$\frac{\Gamma \vdash t_1 : \text{Bool} \quad \Gamma \vdash t_2 : T \quad \Gamma \vdash t_3 : T}{\Gamma \vdash \text{if } t_1 \text{ then } t_2 \text{ else } t_3 : T} \text{(If)}$$

If规则的关键约束：两个分支必须具有**相同类型** \\(T\\)，因为条件表达式的结果可能是其中任一分支。

> Unit类型常用作"无趣的"参数或返回值的填充物（如副作用函数返回 `unit`）。有些语言称之为 Void 或 Null。

### 6.2 积类型（Product Types）

积类型 \\(T_1 \times T_2\\) 表示一对值，对应逻辑中的合取 \\(A \land B\\)。

**语法扩展：**

$$t ::= \ldots \mid (t_1, t_2) \mid t.1 \mid t.2$$

**类型规则：**

$$\frac{\Gamma \vdash t_1 : T_1 \quad \Gamma \vdash t_2 : T_2}{\Gamma \vdash (t_1, t_2) : T_1 \times T_2} \text{(Pair)}$$

$$\frac{\Gamma \vdash t : T_1 \times T_2}{\Gamma \vdash t.1 : T_1} \text{(Proj1)} \quad \frac{\Gamma \vdash t : T_1 \times T_2}{\Gamma \vdash t.2 : T_2} \text{(Proj2)}$$

**编程语言对照：** Python的元组 `(1, "hello")`，C#的 `Tuple<int, string>`，Rust的 `(i32, String)`，Zig的结构体 `struct { x: i32, y: f64 }`。

> **Zig与积类型**：Zig没有内置元组类型，但结构体就是命名积类型。Zig的数组 `[5]i32` 也是一种积类型（同构于 \\(T \times T \times T \times T \times T\\)），且数组大小是类型的一部分——`[5]i32` 和 `[10]i32` 是完全不同的类型。

**记录类型** 是积类型的推广——从位置索引变为命名索引：

$$\{l_1:T_1, l_2:T_2, \ldots, l_n:T_n\}$$

例如 \\(\{name:\text{String}, age:\text{Nat}\}\\)，通过 `r.name` 和 `r.age` 访问字段。

> 记录类型可以看作"标号积类型"（labeled product），是对象类型系统的基础。当记录类型与子类型结合时，就形成了面向对象类型系统的核心（详见第8章）。

### 6.3 和类型（Sum Types）

和类型 \\(T_1 + T_2\\) 表示"要么是 \\(T_1\\)，要么是 \\(T_2\\)"的值，对应逻辑中的析取 \\(A \lor B\\)。

**语法扩展：**

$$t ::= \ldots \mid \text{inl}(t) \mid \text{inr}(t) \mid \text{case } t \text{ of inl}(x) \Rightarrow t_1 \mid \text{inr}(y) \Rightarrow t_2$$

**类型规则：**

$$\frac{\Gamma \vdash t : T_1}{\Gamma \vdash \text{inl}(t) : T_1 + T_2} \text{(Inl)} \quad \frac{\Gamma \vdash t : T_2}{\Gamma \vdash \text{inr}(t) : T_1 + T_2} \text{(Inr)}$$

$$\frac{\Gamma \vdash t : T_1 + T_2 \quad \Gamma, x:T_1 \vdash t_1 : T \quad \Gamma, y:T_2 \vdash t_2 : T}{\Gamma \vdash \text{case } t \text{ of } \ldots : T} \text{(Case)}$$

Case规则的关键约束：两个分支必须返回**相同类型** \\(T\\)。

**编程语言对照：** Rust的 `enum`，TypeScript的可辨识联合（discriminated union），ML的 `variant` 类型。

> **Zig与和类型**：Zig通过枚举+联合实现标记联合（tagged union）——枚举定义标签，联合存储载荷，两者配合使用。Zig的错误联合类型 `ErrorSet!T` 也是一种和类型：`T + ErrorSet`，其中 `try`/`catch` 对应 case 分析。
>
> ```zig
> // Zig的标记联合
> const Shape = enum { circle, rectangle };
> const Circle = struct { radius: f64 };
> const Rectangle = struct { width: f64, height: f64 };
> const ShapeUnion = union(Shape) {
>     circle: Circle,
>     rectangle: Rectangle,
> };
> ```

**变体类型** 是和类型的推广——从位置索引变为命名索引：

$$\langle l_1:T_1, l_2:T_2, \ldots \rangle$$

例如 \\(\langle ok:\text{Nat}, error:\text{String} \rangle\\)，表示"要么成功返回数值，要么失败返回错误信息"。

### 6.4 递归类型

递归类型允许类型引用自身，这在定义列表、树等数据结构时不可或缺。

**语法：** \\(\mu X.T\\)，其中 \\(X\\) 可以在 \\(T\\) 中出现。

**示例：**

| 数据结构 | 递归类型定义                                 |
| -------- | -------------------------------------------- |
| 列表     | \\(\mu L.\text{Unit} + (T \times L)\\)          |
| 二叉树   | \\(\mu T.\text{Unit} + (\text{Nat} \times T \times T)\\)（带节点值） |
| 自然数   | \\(\mu N.\text{Unit} + N\\)（与Church编码思路不同） |

**列表类型的解读：** \\(\mu L.\text{Unit} + (T \times L)\\) 表示"列表要么是空（Unit），要么是一个头部元素（\\(T\\)）和尾部列表（\\(L\\)）的对"。

**折叠与展开：**

$$\frac{\Gamma \vdash t : [\mu X.T / X]T}{\Gamma \vdash \text{fold}(t) : \mu X.T} \text{(Fold)} \quad \frac{\Gamma \vdash t : \mu X.T}{\Gamma \vdash \text{unfold}(t) : [\mu X.T / X]T} \text{(Unfold)}$$

> 递归类型使得类型系统可以表达无限数据结构。在Cardelli的分类中，递归类型需要在类型环境中扩展类型变量 \\(X\\)。递归类型的性质较为微妙，其形式化需要特别谨慎。

> **Zig与递归类型**：函数式语言直接用递归类型定义链表（如ML的 `type list = Nil | Cons of int * list`），Zig则需要通过**指针**间接实现递归——因为Zig结构体是值语义，直接递归会导致无限大小：
>
> ```zig
> // Zig的链表：必须用指针间接递归
> const Node = struct {
>     value: i32,
>     next: ?*Node,  // 可选指针：要么指向下一个节点，要么为null
> };
> ```
>
> 这里的 `?*Node` 是可选类型（optional）——`?T` 等价于和类型 \\(T + \text{Unit}\\)，`null` 对应左注入。

### 6.5 可变引用

Cardelli还讨论了可变引用类型 \\(\text{Ref}(T)\\)，它对应命令式语言中的可变存储：

$$\frac{\Gamma \vdash t : T}{\Gamma \vdash \text{ref}(t) : \text{Ref}(T)} \text{(Ref)} \quad \frac{\Gamma \vdash t : \text{Ref}(T)}{\Gamma \vdash \text{!}t : T} \text{(Deref)} \quad \frac{\Gamma \vdash t_1 : \text{Ref}(T) \quad \Gamma \vdash t_2 : T}{\Gamma \vdash t_1 := t_2 : \text{Unit}} \text{(Assign)}$$

> 引入可变引用后，类型安全性的证明需要扩展——保持性不再是对空环境成立，而是需要引入**存储类型**（store typing）来跟踪堆上的类型信息。详见TAPL第13章。

> **Zig与可变引用**：Zig没有Rust式的借用检查器，而是通过**显式分配器**（allocator）管理内存。分配器作为参数显式传递，`defer`/`errdefer` 确保资源释放。Zig的选择是：用**编程约定**（谁分配谁释放）+ **运行时检查**（Debug模式）代替**编译时检查**（Rust借用检查器），换取更灵活的内存管理。
>
> ```zig
> fn createBuffer(allocator: std.mem.Allocator) ![]u8 {
>     const buffer = try allocator.alloc(u8, 1024);
>     return buffer; // 所有权转移给调用者
> }
> // 调用者负责释放：defer allocator.free(buffer);
> ```

#### 本章练习

1. 为表达式 `if true then (1, 2) else (3, 4)` 构建类型推导树。
2. 定义一个表示"可能为空的整数"的和类型（即 `Option<Int>`），写出其类型规则。
3. 用递归类型 \\(\mu L.\text{Unit} + (\text{Nat} \times L)\\) 定义一个整数列表类型，解释其含义。

---
