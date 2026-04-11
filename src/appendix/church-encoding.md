## 附录E：Church编码（进阶选读）

> 本附录对应第3-4章的进阶内容。建议在理解Lambda演算的归约机制后阅读。Church编码不是TAPL的核心内容，但展示了"用函数表示一切数据"的精妙思想。

Lambda演算虽简洁，却能编码所有可计算函数。这种编码方式称为 **Church编码**。

**Church布尔值：**

$$\begin{aligned}
\mathbf{true} &= \lambda t.\lambda f.t \\
\mathbf{false} &= \lambda t.\lambda f.f \\
\mathbf{test} &= \lambda b.\lambda m.\lambda n.b\ m\ n
\end{aligned}$$

**验证 \\(\mathbf{test}\ \mathbf{true}\ a\ b \longrightarrow a\\)：**

$$\begin{aligned}
\mathbf{test}\ \mathbf{true}\ a\ b &= (\lambda b.\lambda m.\lambda n.b\ m\ n)\ (\lambda t.\lambda f.t)\ a\ b \\
&\longrightarrow (\lambda m.\lambda n.(\lambda t.\lambda f.t)\ m\ n)\ a\ b \\
&\longrightarrow (\lambda n.(\lambda t.\lambda f.t)\ a\ n)\ b \\
&\longrightarrow (\lambda t.\lambda f.t)\ a\ b \\
&\longrightarrow (\lambda f.a)\ b \\
&\longrightarrow a
\end{aligned}$$

**Church数：**

$$\begin{aligned}
c_0 &= \lambda f.\lambda x.x \\
c_1 &= \lambda f.\lambda x.f\ x \\
c_2 &= \lambda f.\lambda x.f\ (f\ x) \\
c_n &= \lambda f.\lambda x.\underbrace{f\ (f\ (\cdots f}_{n\text{次}}\ x)\cdots)
\end{aligned}$$

**后继、加法、乘法：**

$$\begin{aligned}
\mathbf{succ} &= \lambda n.\lambda f.\lambda x.f\ (n\ f\ x) \\
\mathbf{plus} &= \lambda m.\lambda n.\lambda f.\lambda x.m\ f\ (n\ f\ x) \\
\mathbf{times} &= \lambda m.\lambda n.\lambda f.m\ (n\ f)
\end{aligned}$$

> Church编码的精妙之处在于：数据完全用函数表示，没有内置的"数"或"布尔值"——一切都是函数。

---
