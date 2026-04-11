## 学习建议

1. **动手实践**：用OCaml或Python实现TAPL第10章的STLC类型检查器和求值器，这是最有效的学习方式；也可以用Zig实现，体会comptime泛型如何表达类型规则
2. **完成练习**：TAPL的练习题设计精良，每章至少完成标记星号的题目
3. **构建推导**：手动构建类型推导树（如 \\(\vdash \lambda x:\text{Bool}.\lambda y:\text{Bool}.x : \text{Bool} \to \text{Bool} \to \text{Bool}\\)），加深对规则的理解
4. **阅读论文**：对感兴趣的主题阅读原始论文（如 Cardelli《Type Systems》、Girard-Reynolds 多态）
5. **参考实现**：TAPL官网提供了各章的OCaml参考实现，可用于对照学习

> 类型系统是一个深奥而美丽的领域，它将数学的严谨性与工程的实用性完美结合。希望本文档能为您的学习之旅提供坚实的起点。
