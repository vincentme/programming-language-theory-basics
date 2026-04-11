## 附录A：术语表

| 术语             | 英文                        | 简要定义                                                                |
| ---------------- | --------------------------- | ----------------------------------------------------------------------- |
| 项               | term                        | Lambda演算中的表达式                                                    |
| 抽象             | abstraction                 | 函数定义，\\(\lambda x.t\\)                                                 |
| 应用             | application                 | 函数调用，\\(t_1\ t_2\\)                                                    |
| 绑定变量         | bound variable              | 被抽象绑定的变量                                                        |
| 自由变量         | free variable               | 不被任何抽象绑定的变量                                                  |
| 封闭项/组合子     | closed term / combinator   | 没有自由变量的项（封闭项和组合子是同义词）                                |
| 替换             | substitution                | \\([x \mapsto s]t\\)，将自由出现的\\(x\\)替换为\\(s\\)                              |
| 变量捕获         | variable capture            | 替换时自由变量意外变为绑定变量                                          |
| redex            | reducible expression        | 可归约表达式，形如\\((\lambda x.t_1)\ t_2\\)                                |
| β归约            | β-reduction                 | 核心计算规则，\\((\lambda x.t_1)\ t_2 \longrightarrow [x \mapsto t_2]t_1\\) |
| α-等价           | α-equivalence               | 绑定变量重命名后的等价关系                                              |
| η-归约           | η-reduction                 | 外延性等价，\\((\lambda x.f\ x) \to f\\)                                    |
| 范式             | normal form                 | 无法继续归约的项                                                        |
| 值               | value                       | 求值策略定义的计算结果形式                                              |
| 卡住状态         | stuck term                  | 非值但无法继续求值的项                                                  |
| 合流性           | confluence                  | 不同归约路径最终汇合的性质                                              |
| 类型判断         | type judgment               | \\(\Gamma \vdash t : T\\)                                                   |
| 类型环境         | type context / environment  | 变量到类型的映射 \\(\Gamma\\)                                               |
| 类型规则         | typing rule                 | 推导类型判断的规则                                                      |
| 类型安全         | type safety                 | 良类型程序不会出错                                                      |
| 进展性           | progress                    | 良类型封闭项不是值就可求值                                              |
| 保持性           | preservation                | 求值保持类型不变                                                        |
| 可判定性         | decidability                | 存在算法能在有限时间内判定                                              |
| 强正规化         | strong normalization        | 所有良类型项都在有限步内终止                                            |
| Curry-Howard对应 | Curry-Howard correspondence | 类型即命题，程序即证明                                                  |
| 小步语义         | small-step semantics        | 逐步描述计算过程                                                        |
| 大步语义         | big-step semantics          | 直接描述计算最终结果                                                    |
| Church编码       | Church encoding             | 用Lambda项编码数据和运算的方法                                          |
| 不动点组合子     | fixed-point combinator      | 满足 \\(Y\ g = g\ (Y\ g)\\) 的组合子                                        |
| 积类型           | product type                | \\(T_1 \times T_2\\)，表示一对值                                             |
| 和类型           | sum type                    | \\(T_1 + T_2\\)，表示二选一的值                                              |
| 记录类型         | record type                 | 命名字段的积类型 \\(\{l:T\}\\)                                               |
| 递归类型         | recursive type              | \\(\mu X.T\\)，允许类型引用自身                                               |
| 可变引用         | mutable reference           | \\(\text{Ref}(T)\\)，可变存储单元                                             |
| 参数化多态       | parametric polymorphism     | \\(\forall X.T\\)，对任意类型抽象                                             |
| 存在类型         | existential type            | \\(\exists X.T\\)，隐藏具体类型的抽象                                        |
| 类型算子         | type operator               | \\(\lambda X.T\\)，以类型为输入的函数                                        |
| 子类型           | subtype                     | \\(S <: T\\)，S的值可用于期望T的位置                                          |
| 协变             | covariant                   | 子类型关系与构造方向一致                                                   |
| 逆变             | contravariant               | 子类型关系与构造方向相反                                                   |
| 不变             | invariant                   | 子类型关系要求类型完全相同                                                 |
| 类型推断         | type inference              | 自动推导程序项的类型                                                       |
| 合一             | unification                 | 求解类型等式的算法                                                         |
| Let多态          | let polymorphism            | let绑定的标识符可多态使用                                                  |
| Church风格       | Church-style                | 项携带显式类型注解                                                         |
| Curry风格        | Curry-style                 | 项不带类型注解，类型外部指派                                               |
| 结构规则         | structural rule             | 交换、弱化、收缩——常规类型系统隐含成立的规则                               |
| 子结构类型系统   | substructural type system   | 禁止部分结构规则的类型系统                                                 |
| 线性类型         | linear type                 | 确保变量恰好使用一次的类型                                                 |
| 仿射类型         | affine type                 | 确保变量至多使用一次的类型                                                 |
| 相关类型         | relevant type               | 确保变量至少使用一次的类型                                                 |
| 有序类型         | ordered type                | 变量按引入顺序使用的类型                                                   |
| 环境分裂         | context splitting           | 将类型环境分为两部分，线性变量只进入一侧                                   |
| 限定符           | qualifier                   | 标注线性(lin)或无限制(un)的标记                                            |
| comptime         | comptime                    | Zig的编译期计算关键字，将求值提前到编译阶段                                 |
| 错误联合类型     | error union type            | Zig的 `ErrorSet!T` 类型，表示"要么成功返回T，要么返回错误"（一种和类型）    |
| 哨兵终止类型     | sentinel-terminated type    | Zig的 `[N:S]T` 类型，数组末尾附加哨兵值（如C字符串 `[:0]const u8`）       |
| 单态化           | monomorphization            | 为每种类型参数生成专门代码（Zig/C++模板/Rust泛型的实现策略）               |
