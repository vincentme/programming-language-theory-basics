## 第三章 Lambda演算基础

我们已有了定义语言语法的工具（第2章的BNF和抽象语法），现在用这些工具来定义一个极简但强大的语言——Lambda演算。Lambda演算是类型系统理论的基石。理解Lambda演算是阅读TAPL的前提，因为书中的类型系统都建立在其之上。

**为什么学习Lambda演算？**

- 它是函数式编程的理论基础
- 它提供了极简但强大的计算模型
- 类型系统通常在Lambda演算基础上构建
- 现代语言（Haskell、ML、Scala）直接基于其概念

> Lambda演算之于类型系统，犹如集合论之于数学——它是基础的形式化语言。

### 3.1 语法

**Lambda演算是什么？用一句话概括：** Lambda演算是一个极简的编程语言，整个语言只有三样东西——变量、函数定义、函数调用。没有数字、没有字符串、没有 if-else、没有循环。但令人惊讶的是，仅凭这三样东西就能表达所有可计算函数。

**先看一个具体的例子：** 你可能见过 Python 或 JavaScript 中的匿名函数（lambda）：

```python
# Python 中的匿名函数
f = lambda x: x + 1    # 定义一个函数：接收 x，返回 x + 1
f(3)                    # 调用这个函数，得到 4
```

Lambda演算做的事情完全一样，只不过它更加纯粹——连 `+` 和 `1` 都没有：

```
λx.x    定义一个函数：接收 x，返回 x（恒等函数）
```

这个 `λx.x` 就是最简单的Lambda项。`λ` 是希腊字母 lambda，`x` 是参数名，`.` 后面是函数体。你不必纠结"没有数字怎么计算"——后面（第4章）会看到Lambda演算如何用函数来编码数字和运算。

**为什么Lambda演算如此"极简"？** 因为极简意味着**完全可以被形式化地分析**。真实编程语言太复杂（Java规范有700多页），难以数学地证明其性质。Lambda演算足够小，我们可以对它建立完整的数学理论，然后再将理论推广到真实语言。

下面是Lambda演算的完整语法定义——只有一条规则：

$$t ::= x \mid \lambda x.t \mid t\ t$$

| 构造 | 语法          | 含义                             | 编程语言对照                                |
| ---- | ------------- | -------------------------------- | ------------------------------------------- |
| 变量 | $x$           | 一个标识符，表示未知值           | 变量引用                                    |
| 抽象 | $\lambda x.t$ | 函数定义，$x$是参数，$t$是函数体 | `fun x -> t`（OCaml）、`\x -> t`（Haskell） |
| 应用 | $t_1\ t_2$    | 函数调用，将$t_1$应用于参数$t_2$ | `t1 t2`（函数调用）                         |

> **Zig的对照**：Zig不支持闭包（匿名函数捕获环境变量），函数必须显式传递上下文。这是"显式优于隐式"哲学的体现——Lambda演算中的 $\lambda x.t$ 对应Zig的 `fn (x: T) U`，但Zig函数无法捕获自由变量，需要通过参数显式传入。

**书写约定：**
- 应用是**左结合**的：$s\ t\ u$ 等同于 $((s\ t)\ u)$
- 抽象体**向右延伸**：$\lambda x.\lambda y.x\ y\ x$ 等同于 $\lambda x.(\lambda y.((x\ y)\ x))$

**示例：**

```
λx.x              -- 恒等函数 I
λx.λy.x           -- 常函数 K（返回第一个参数）
λx.λy.y           -- 返回第二个参数
λf.λx.f (f x)     -- 将f应用两次
```

**与编程语言的对照：**

```ocaml
(* OCaml *)
fun x -> x              (* λx.x *)
fun x -> fun y -> x     (* λx.λy.x *)
```

```python
# Python
lambda x: x             # λx.x
lambda x: lambda y: x   # λx.λy.x
```

### 3.2 变量与作用域

**绑定变量与自由变量：**

在 $\lambda x.t$ 中：
- $x$ 是**绑定变量**（bound variable），作用域是函数体 $t$
- 若变量出现不在任何抽象的作用域内，则是**自由变量**（free variable）

$$FV(x) = \{x\}$$
$$FV(\lambda x.t) = FV(t) \setminus \{x\}$$
$$FV(t_1\ t_2) = FV(t_1) \cup FV(t_2)$$

**示例：**

| 项                            | 绑定变量 | 自由变量      |
| ----------------------------- | -------- | ------------- |
| $\lambda x.x$                 | $x$      | $\varnothing$ |
| $\lambda x.x\ y$              | $x$      | $\{y\}$       |
| $\lambda x.\lambda y.x\ y\ z$ | $x, y$   | $\{z\}$       |

**逐步计算 $FV(\lambda x.\lambda y.x\ y\ z)$：**

$$FV(\lambda x.\lambda y.x\ y\ z) = FV(\lambda y.x\ y\ z) \setminus \{x\}$$
$$= (FV(x\ y\ z) \setminus \{y\}) \setminus \{x\}$$
$$= (\{x\} \cup \{y\} \cup \{z\} \setminus \{y\}) \setminus \{x\}$$
$$= \{x, z\} \setminus \{x\} = \{z\}$$

> 自由变量的概念类似于编程中的作用域：在函数内引用外部变量时，该变量就是自由变量。

**封闭项（组合子）：** 没有自由变量的项。封闭项是自包含的，不依赖任何外部定义。

- $I = \lambda x.x$ （恒等函数）
- $K = \lambda x.\lambda y.x$ （常函数）
- $S = \lambda x.\lambda y.\lambda z.x\ z\ (y\ z)$

### 3.3 α-等价

在讨论替换之前，先理解α-等价，因为替换的精确定义依赖于它。

**α-等价（α-equivalence）：**

绑定变量的名称不影响项的含义。两个项α-等价，当且仅当一个可以通过重命名绑定变量得到另一个：

$$\lambda x.t \equiv_\alpha \lambda y.[x \mapsto y]t \quad (y \notin FV(t))$$

示例：

$$\lambda x.x \equiv_\alpha \lambda y.y \equiv_\alpha \lambda z.z$$
$$\lambda x.\lambda y.x\ y \equiv_\alpha \lambda a.\lambda b.a\ b$$

**直观理解：** 就像以下两个Python函数是等价的——参数名不同，但行为完全一样：

```python
def f(x): return x + 1
def g(y): return y + 1   # 与 f 做完全相同的事
```

> **约定**：在形式化处理中，通常将α-等价的项视为同一个项。这使得替换操作无需显式处理变量捕获——总可以先α-转换到安全的形式。

### 3.4 替换

替换 $[x \mapsto s]t$ 表示将 $t$ 中所有**自由出现**的 $x$ 替换为 $s$。这是β归约（第4章介绍）的核心操作——本质上就是"函数调用时把参数代入函数体"。

#### 第一步：直觉——替换就是"代入"

在编程中，调用函数 `f(3)` 时，我们把参数 `3` 代入函数体中参数 `x` 的位置。替换做的事情完全一样：

```
[x ↦ 3](x + 1) = 3 + 1    把 x 换成 3，得到 3+1
[x ↦ 3](y + 1) = y + 1    y 不是 x，保持不变
[x ↦ 3](x + y) = 3 + y    只替换 x，y 不动
```

**最简单的情况只有两条规则：**

$$[x \mapsto s]x = s \quad \text{（遇到 x 就换成 s）}$$
$$[x \mapsto s]y = y \quad \text{（不是 x 的变量保持不变）}$$

对于函数应用 $t_1\ t_2$，递归地对两个子项分别替换：

$$[x \mapsto s](t_1\ t_2) = ([x \mapsto s]t_1)\ ([x \mapsto s]t_2)$$

到目前为止，替换非常直观——就是找到目标变量，换成新值。

#### 第二步：问题——变量捕获

但当遇到函数定义（$\lambda$）时，事情变得微妙。考虑下面的替换：

$$[x \mapsto y](\lambda y.x) = \;?$$

如果我们"无脑替换"，会得到 $\lambda y.y$——恒等函数。但原来的 $\lambda y.x$ 是"返回外部变量 $x$ 的函数"，$y$ 是它内部的参数名。替换后 $y$ 被 $\lambda y$ **捕获**了，从一个自由变量变成了绑定变量，含义完全改变。

```
原来的含义：λy.x  = "不管参数叫什么，都返回外部的 x"
错误替换后：λy.y  = "返回参数本身"（恒等函数）
→ 含义完全不同！这就像把 "告诉我张三的电话" 错听成了 "告诉我你的电话"
```

这就是**变量捕获**问题：替换时自由变量意外地被同名的绑定变量"吞掉"了。

#### 第三步：精确解决方案

为了精确定义替换、避免变量捕获，我们需要对 $\lambda$ 的情况分两条规则处理：

$$[x \mapsto s](\lambda y.t) = \lambda y.[x \mapsto s]t \quad (y \neq x, \ y \notin FV(s))$$
$$[x \mapsto s](\lambda y.t) = \lambda z.[x \mapsto s][y \mapsto z]t \quad (y \neq x, \ y \in FV(s), \ z \text{ 新鲜})$$

- **第三条（安全情况）**：$y$ 不在 $s$ 的自由变量中，说明 $s$ 里没有叫 $y$ 的自由变量，不会被 $\lambda y$ 捕获，可以直接递归替换。
- **第四条（捕获情况）**：$y$ 在 $s$ 的自由变量中，直接替换会导致捕获。解决方案是先把 $\lambda y$ 重命名为 $\lambda z$（$z$ 是一个全新的、没出现过的变量名），然后再安全地替换。

汇总全部五条规则：

> **不必记忆这些规则**——只需理解核心思想：替换就是把变量代入函数体，但要小心不要让自由变量被捕获。这五条规则只是把这个思想精确化。在实际编程中，编译器会自动处理这些细节。

$$[x \mapsto s]x = s$$
$$[x \mapsto s]y = y \quad (y \neq x)$$
$$[x \mapsto s](\lambda y.t) = \lambda y.[x \mapsto s]t \quad (y \neq x, \ y \notin FV(s))$$
$$[x \mapsto s](\lambda y.t) = \lambda z.[x \mapsto s][y \mapsto z]t \quad (y \neq x, \ y \in FV(s), \ z \text{ 新鲜})$$
$$[x \mapsto s](t_1\ t_2) = ([x \mapsto s]t_1)\ ([x \mapsto s]t_2)$$

**用捕获情况的规则解决上面的问题：**

$$[x \mapsto y](\lambda y.x) = [x \mapsto y](\lambda z.x) = \lambda z.y \quad \text{✓ 正确}$$

先将 $\lambda y$ 重命名为 $\lambda z$（α-转换），然后替换 $x$ 为 $y$。结果是 $\lambda z.y$——"返回外部变量 $y$ 的函数"，含义正确。

**完整的替换计算示例：** 计算 $[x \mapsto \lambda z.z](\lambda y.x\ y)$

```
步骤1：检查是否触发捕获情况
  替换目标中的绑定变量是 y
  替换体 s = λz.z 的自由变量 FV(λz.z) = ∅
  y ∉ ∅，属于安全情况（第三条规则）

步骤2：应用第三条规则
  [x ↦ λz.z](λy.x y) = λy.[x ↦ λz.z](x y)

步骤3：递归替换应用
  [x ↦ λz.z](x y) = ([x ↦ λz.z]x) ([x ↦ λz.z]y)

步骤4：替换变量
  [x ↦ λz.z]x = λz.z    （第一条规则）
  [x ↦ λz.z]y = y        （第二条规则，y ≠ x）

步骤5：组合结果
  = (λz.z) y

最终结果：λy.(λz.z) y
```

> 替换的精确定义是类型系统形式化的基础。TAPL中对替换的处理非常严格，因为非形式化的替换容易引入微妙错误。

### 3.5 η-归约

η-归约表达了函数的**外延性**原则：两个对所有输入都产生相同输出的函数是等价的。

$$(\lambda x.f\ x) \longrightarrow_\eta f \quad (x \notin FV(f))$$

反向操作称为η-展开（η-expansion），将 $f$ 展开为 $\lambda x.f\ x$。

**直观理解：** 如果函数 $f$ 对每个输入 $x$ 都返回 $f\ x$，那么 $\lambda x.f\ x$ 和 $f$ 的行为完全一样——给它们相同的输入，得到相同的输出。因此可以"归约"掉多余的包装。

**编程类比：** 以下两行代码在行为上等价：

```python
def wrapped(x): return f(x)   # λx.f x
# 与直接使用 f 等价
```

**示例：**

$$\lambda x.(\lambda y.y)\ x \longrightarrow_\eta \lambda y.y$$

这里 $f = \lambda y.y$，$x \notin FV(\lambda y.y)$，所以可以应用η-归约。

> η-归约在TAPL中不是核心内容，但在讨论参数化多态和等价性时会出现。

#### 本章练习

1. **Lambda项书写**：用Lambda演算的语法写出以下函数（对照你熟悉的编程语言）：
   - 接收参数 $x$，返回 $x$ 的函数（恒等函数）
   - 接收参数 $x$，返回一个接收 $y$ 并返回 $y$ 的函数（丢弃第一个参数）
   - 接收参数 $f$ 和 $x$，将 $f$ 应用于 $x$ 的函数
2. **自由变量**：计算以下项的自由变量集合：$\lambda x.x\ y\ z$、$(\lambda x.x)\ y$、$\lambda x.\lambda y.x\ z$
3. **替换练习**：计算 $[x \mapsto \lambda z.z\ w](\lambda y.x\ y)$，其中 $w$ 是自由变量。逐步写出每一步使用了哪条替换规则。

---
