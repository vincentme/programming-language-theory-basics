## 附录D：不动点组合子与递归（进阶选读）

> 本附录对应原第4章的高级内容。对理解第5章的类型系统并非必需，但展示了Lambda演算的强大表达能力。

Lambda演算中没有内置的递归机制，但可以通过**不动点组合子**实现递归。

**不动点：** 若 \\(f\ x = x\\)，则 \\(x\\) 是 \\(f\\) 的不动点。不动点组合子 \\(Y\\) 满足 \\(Y\ g\\) 是 \\(g\\) 的不动点，即 \\(g\ (Y\ g) = Y\ g\\)。

**为什么需要不动点来实现递归？** 考虑阶乘函数：

```
fact = λn. if (iszero n) 1 (times n (fact (pred n)))
```

问题：`fact` 的定义中引用了自身，但Lambda演算不允许自引用。解决方案：将 `fact` 改写为接受"自身"作为参数的函数：

```
fact_gen = λf.λn. if (iszero n) 1 (times n (f (pred n)))
```

现在需要一个 \\(f\\) 使得 \\(f = \text{fact\_gen}\ f\\)——这正是不动点！\\(Y\\) 组合子就是用来找到这个不动点的。

**Y组合子：**

$$Y = \lambda f.(\lambda x.f\ (x\ x))\ (\lambda x.f\ (x\ x))$$

**验证 \\(Y\ g \longrightarrow^* g\ (Y\ g)\\)：**

$$\begin{aligned}
Y\ g &= (\lambda f.(\lambda x.f\ (x\ x))\ (\lambda x.f\ (x\ x)))\ g \\
&\longrightarrow (\lambda x.g\ (x\ x))\ (\lambda x.g\ (x\ x)) \\
&\longrightarrow g\ ((\lambda x.g\ (x\ x))\ (\lambda x.g\ (x\ x))) \\
&= g\ (Y\ g)
\end{aligned}$$

> **注意**：标准Y组合子仅在**传名调用**下有效。在传值调用下，\\(Y\ g\\) 会先求值参数 \\((\lambda x.g\ (x\ x))(\lambda x.g\ (x\ x))\\)，导致无限循环，永远无法进入 \\(g\\) 的函数体。

**传值调用下的Z组合子：**

$$Z = \lambda f.(\lambda x.f\ (\lambda v.x\ x\ v))\ (\lambda x.f\ (\lambda v.x\ x\ v))$$

Z组合子通过在 \\(x\ x\\) 外包裹一层 \\(\lambda v\\)，延迟了自应用的求值，使得传值调用下可以正常工作。

**Z组合子实现递归的示例：**

定义阶乘函数（伪代码，假设有Church数）：

```
fact = Z (λf.λn. if (iszero n) 1 (times n (f (pred n))))
```

> 在TAPL中，递归不通过编码实现，而是通过 `fix` 关键字直接加入语言。
