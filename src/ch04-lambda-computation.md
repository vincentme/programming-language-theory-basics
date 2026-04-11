## 第四章 Lambda演算中的计算

上一章定义了Lambda演算的语法结构，本章讨论Lambda项如何"计算"——即归约、求值和编码。

### 4.1 Beta归约

Beta归约（\\(\beta\\)-reduction）是Lambda演算的核心计算规则：

$$(\lambda x.t_1)\ t_2 \longrightarrow [x \mapsto t_2]t_1$$

形如 \\((\lambda x.t_1)\ t_2\\) 的项称为 **redex**（可归约表达式，reducible expression 的缩写）。

**逐步归约示例：**

**示例1：恒等函数**

$$(\lambda x.x)\ y \longrightarrow [x \mapsto y]x = y$$

**示例2：常函数**

$$\begin{aligned}
(\lambda x.\lambda y.x)\ a\ b &\longrightarrow (\lambda y.a)\ b \quad \text{（先将 } [x \mapsto a] \text{ 应用于 } \lambda y.x \text{，得到 } \lambda y.a\text{）} \\
&\longrightarrow a \quad \text{（再将 } [y \mapsto b] \text{ 应用于 } a \text{，} a \text{ 中无 } y\text{，保持不变）}
\end{aligned}$$

**示例3：无限循环**

$$(\lambda x.x\ x)(\lambda x.x\ x) \longrightarrow (\lambda x.x\ x)(\lambda x.x\ x) \longrightarrow \cdots$$

这个项归约后得到自身，永远不会终止——这就是Lambda演算中的"无限循环"。

**范式：** 无法继续归约的项。上例中 \\(y\\) 和 \\(a\\) 是范式，第三例发散（无范式）。

> 范式是计算的"最终结果"。但并非所有项都有范式——上面的第三例就是一个无限循环。

### 4.2 合流性与Church-Rosser定理

当项中存在多个redex时，归约顺序可能不同。Church-Rosser定理保证了最终结果的一致性。

**Church-Rosser定理：** 若 \\(t \longrightarrow^* t_1\\) 且 \\(t \longrightarrow^* t_2\\)，则存在 \\(t_3\\) 使得 \\(t_1 \longrightarrow^* t_3\\) 且 \\(t_2 \longrightarrow^* t_3\\)。

用图表示：

```
        t
       / \
      *   *
     /     \
    t₁     t₂
     \     /
      *   *
       \ /
        t₃
```

**具体示例：** 考虑 \\((\lambda x.a)\ ((\lambda y.b)\ c)\\)，其中包含两个redex：

```
路径1：先归约外层          路径2：先归约内层
(λx.a) ((λy.b) c)         (λx.a) ((λy.b) c)
→ a                        → (λx.a) b
                             → a

两条路径最终都到达 a ✓
```

**重要推论：**

1. **范式唯一**：若 \\(t_1\\) 和 \\(t_2\\) 都是 \\(t\\) 的范式，则 \\(t_1 \equiv_\alpha t_2\\)（因为范式无法继续归约，所以 \\(t_1 = t_3 = t_2\\)）
2. **结果不依赖归约路径**：无论选择哪种归约顺序，只要能到达范式，结果都相同

> Church-Rosser定理排除了"两条路径归约到不同范式"的可能性——如果存在两个范式，它们必定可以通过进一步归约汇合到同一个项，而范式无法继续归约，所以它们必然相同。

> 合流性是类型安全性证明的重要工具。它保证了"计算结果"是良定义的，不因归约策略的选择而改变。

### 4.3 求值策略

当项包含多个redex时，归约顺序影响计算过程：

| 策略         | 描述                  | 特点                   | 编程语言对照        |
| ------------ | --------------------- | ---------------------- | ------------------- |
| **完全归约** | 任意时刻归约任意redex | 最自由，非确定性       | —                   |
| **正规序**   | 最左最外redex优先     | 保证找到范式（若存在） | —                   |
| **传名调用** | 参数不先求值直接代入  | 惰性求值基础           | Haskell             |
| **传值调用** | 参数先求值到值再代入  | 严格求值基础           | OCaml、Java、Python |

**传值调用示例：**

$$\begin{aligned}
(\lambda x.x)((\lambda y.y)\ z) &\longrightarrow (\lambda x.x)\ z \longrightarrow z \\
&\text{（先归约参数 } (\lambda y.y)\ z \text{ 为 } z\text{，再代入）}
\end{aligned}$$

**传名调用示例：**

$$\begin{aligned}
(\lambda x.x)((\lambda y.y)\ z) &\longrightarrow (\lambda y.y)\ z \longrightarrow z \\
&\text{（先将 } (\lambda y.y)\ z \text{ 整体代入 } x\text{，再归约）}
\end{aligned}$$

> **TAPL使用传值调用**，因为它更接近实际语言，易于扩展到引用和异常。

### 4.4 操作语义

操作语义通过描述程序执行步骤来定义程序含义，是连接语法和类型系统的桥梁。求值关系是一种定义在项上的二元关系（参见1.2节），\\(t \longrightarrow t'\\) 表示 \\(t\\) 与 \\(t'\\) 处于求值关系中。

| 风格         | 描述                      | 特点                 |
| ------------ | ------------------------- | -------------------- |
| **小步语义** | 单步转换 \\(t \to t'\\)       | 精细控制，适合并发   |
| **大步语义** | 直接求值 \\(t \Downarrow v\\) | 简洁，适合确定性计算 |

> **说明**：本节示例使用带类型注解的Lambda项 \\(\lambda x:T.t\\)，这是简单类型Lambda演算（STLC）的语法。STLC将在第5章正式介绍，此处读者只需理解 \\(\lambda x:T.t\\) 表示"参数 \\(x\\) 的类型为 \\(T\\) 的函数"即可。

#### 4.4.1 小步语义

**单步求值关系：** \\(t \longrightarrow t'\\)

**STLC求值规则：**

$$\frac{}{(\lambda x:T.t)\ v \longrightarrow [x \mapsto v]t} \text{(E-AppAbs)}$$

$$\frac{t_1 \longrightarrow t_1'}{t_1\ t_2 \longrightarrow t_1'\ t_2} \text{(E-App1)}$$

$$\frac{t_2 \longrightarrow t_2'}{v_1\ t_2 \longrightarrow v_1\ t_2'} \text{(E-App2)}$$

**为什么要分三条规则？** 因为函数应用 \\(t_1\ t_2\\) 的求值需要确定顺序：
1. 先求值函数位置 \\(t_1\\)（E-App1）
2. 函数位置是值后，再求值参数位置 \\(t_2\\)（E-App2）
3. 两者都是值后，执行β归约（E-AppAbs）

**完整求值示例：** 求 \\((\lambda x:\text{Bool}.\lambda y:\text{Bool}.x)\ \text{true}\ \text{false}\\) 的值

```
步骤1：(λx:Bool.λy:Bool.x) true false
       函数位置是值，参数 true 是值
       → 应用 E-AppAbs：[x ↦ true](λy:Bool.x)
       = (λy:Bool.true) false

步骤2：(λy:Bool.true) false
       函数位置是值，参数 false 是值
       → 应用 E-AppAbs：[y ↦ false]true
       = true

最终结果：true
```

**多步求值：** \\(t \longrightarrow^* t'\\)（自反传递闭包）

> 这三条规则体现了传值调用的求值策略：先求值函数位置（E-App1），再求值参数位置（E-App2），两者都是值时才执行β归约（E-AppAbs）。

**值、范式与卡住状态：**

- **值**：由语法定义的计算结果形式（STLC中为 \\(\lambda x:T.t\\)），是求值策略的产物
- **范式**：不存在 \\(t'\\) 使得 \\(t \longrightarrow t'\\)，由归约关系定义
- **卡住状态**：非值但无法继续求值的项（类型错误的表现）

**三者的关系：** 值是范式（无法继续归约），但范式不一定是值。非值的范式就是卡住状态。

```
所有项
├── 范式（无法继续归约）
│   ├── 值（合法的计算结果，如 λx:T.t）
│   └── 卡住状态（类型错误，如 true 0）
└── 非范式（可以继续归约）
```

**卡住状态示例：**

在包含布尔值和数值的语言中：

$$\mathbf{true}\ 0 \quad \text{（将布尔值应用于数值——既非值，也无归约规则适用）}$$

$$\mathbf{0}\ \mathbf{true} \quad \text{（将数值应用于布尔值——同样无归约规则适用）}$$

> 在纯STLC（只有函数类型，无基础类型）中，不存在卡住状态——每个封闭项要么是值，要么可以归约。不过严格来说，没有基础类型的纯STLC实际上没有良类型项（TAPL练习9.2.1），所以"不存在卡住状态"主要是因为缺乏良类型封闭项。卡住状态在引入基础类型（如 Bool、Nat）后才真正出现。类型系统的核心目标就是排除卡住状态：通过静态检查保证良类型程序不会进入卡住状态。

#### 4.4.2 大步语义

**求值关系：** \\(t \Downarrow v\\)

**STLC大步规则：**

$$\frac{}{v \Downarrow v} \text{(B-Value)}$$

$$\frac{t_1 \Downarrow \lambda x:T.t \quad t_2 \Downarrow v_2 \quad [x \mapsto v_2]t \Downarrow v}{t_1\ t_2 \Downarrow v} \text{(B-App)}$$

**大步语义求值示例：** 同样求 \\((\lambda x:\text{Bool}.\lambda y:\text{Bool}.x)\ \text{true}\ \text{false}\\)

```
需要证明：(λx:Bool.λy:Bool.x) true false ⇓ true

由 B-App：
  t₁ = (λx:Bool.λy:Bool.x) true
  需要证明 t₁ ⇓ λy:Bool.true

  由 B-App：
    t₁' = λx:Bool.λy:Bool.x ⇓ λx:Bool.λy:Bool.x  (B-Value)
    t₂' = true ⇓ true                              (B-Value)
    [x ↦ true](λy:Bool.x) = λy:Bool.true
    λy:Bool.true ⇓ λy:Bool.true                     (B-Value)
  所以 (λx:Bool.λy:Bool.x) true ⇓ λy:Bool.true ✓

  t₂ = false ⇓ false                                (B-Value)
  [y ↦ false]true = true
  true ⇓ true                                        (B-Value)
所以 (λx:Bool.λy:Bool.x) true false ⇓ true ✓
```

**局限性：** 无法直接描述非终止计算（因为大步语义只描述"最终结果"，而无限循环没有最终结果）。

> 小步语义和大步语义各有优势：小步语义适合证明进展性（因为它逐步描述计算），大步语义适合证明求值结果的性质（因为它直接给出最终结果）。TAPL主要使用小步语义。

> **进阶选读**：Lambda演算中的递归（不动点组合子）和数据编码（Church编码）是两个迷人但非核心的话题。它们展示了Lambda演算的表达能力，但对理解后续的类型系统并非必需。感兴趣的读者可以在附录D和附录E中找到这些内容。

#### 本章练习

1. **β归约练习**：逐步归约 \\((\lambda x.\lambda y.x\ y)\ (\lambda z.z)\ a\\)，写出每一步使用了哪条归约规则。
2. **求值策略对比**：对项 \\((\lambda x.\lambda y.y)\ ((\lambda z.z)\ w)\\)，分别用传值调用和传名调用进行归约，观察步骤是否不同、最终结果是否相同。
3. **识别卡住状态**：在包含布尔值和数值的语言中，以下哪些项是卡住状态？为什么？
   - \\(\mathbf{true}\ 1\\)
   - \\((\lambda x.x)\ \mathbf{true}\\)
   - \\(0\ \mathbf{false}\\)

---
