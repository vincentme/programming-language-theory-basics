# 编程语言理论与类型系统入门

> 阅读 Benjamin C. Pierce《Types and Programming Languages》与 Cardelli《Type Systems》的笔记

## 在线阅读

```bash
mdbook serve --open
```

## 构建

```bash
mdbook build
```

输出到 `book/` 目录。

## 项目结构

```
├── book.toml                  # mdbook 配置
├── src/
│   ├── SUMMARY.md             # 目录结构
│   ├── preface.md             # 预备知识检查清单（含书名）
│   ├── ch00-intro.md          # 第零章 导论
│   ├── ch01-math.md           # 第一章 数学基础
│   ├── ch02-grammar.md        # 第二章 形式文法
│   ├── ch03-lambda-basics.md  # 第三章 Lambda基础
│   ├── ch04-lambda-computation.md # 第四章 Lambda计算
│   ├── ch05-type-system.md    # 第五章 类型系统核心
│   ├── ch06-first-order.md    # 第六章 一阶类型
│   ├── ch07-second-order.md   # 第七章 二阶类型
│   ├── ch08-subtyping.md      # 第八章 子类型
│   ├── ch09-inference.md      # 第九章 类型推断
│   ├── ch10-substructural.md  # 第十章 子结构类型
│   ├── appendix/              # 附录 A-E + 学习建议
│   └── theme/
│       └── custom.css         # 自定义样式（按需启用）
├── 编程语言理论与类型系统入门.md  # 原始单文件（保留）
└── book/                      # 构建输出（.gitignore）
```

## 参考书目

- Benjamin C. Pierce, *Types and Programming Languages*, MIT Press, 2002
- Luca Cardelli, *Type Systems*, in *Handbook of Computer Science and Engineering*, 1997
- Benjamin C. Pierce (ed.), *Advanced Topics in Types and Programming Languages*, MIT Press, 2005
