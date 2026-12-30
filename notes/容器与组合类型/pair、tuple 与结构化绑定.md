---
title: "拆开一对值后，改动会写回原对象吗？"
aliases: ["Structured binding declaration（since c++17）", "结构化绑定声明（since c++17）", "貌似会引起debug跳行的现象", "tuple", "get", "make_tuple", "make_pair", "pair", "tuple_size", "tuple_element", "operator!=,>,<=,>=（until c++ 20）", "utility"]
用途: 用法
cssclasses: ["cpp-guide"]
---

# 拆开一对值后，改动会写回原对象吗？

[[容器与组合类型|← 容器与组合类型]]　/　[[C++|首页]]

`auto [a, b] = p;` 先建立一份副本，`auto& [a, b] = p;` 则让名字关联到原对象的成员。查第几个元素用 `get<I>`，查类型和个数可看 `tuple_element` 与 `tuple_size`。

原笔记还记了调试器跳行的现象。先固定编译选项和调试器版本，再比较逐行执行和实际值的变化。

- [ ] #待实践 用同一个例子对照两种绑定写法，记录 GDB 的停靠行和成员值。

[原页中的 GDB 单步讨论](https://stackoverflow.com/questions/60511670/how-to-step-through-c-code-with-structured-binding-in-gdb-without-jumping-to-t)

## 原图与批注

> [!example]- Structured binding declaration（since c++17） · 简介
> ![[语法-403-简介-01.png]]

> [!example]- Structured binding declaration（since c++17） · 例子
> ![[语法-404-例子-01.png]]
>
> ![[语法-404-例子-02.png]]

> [!example]- 结构化绑定声明（since c++17）
>
> > [!cpp-strip|stack]
> > ![[语法-405-结构化绑定声明-since-c-17-01.png]]![[语法-405-结构化绑定声明-since-c-17-02.png]]![[语法-405-结构化绑定声明-since-c-17-03.png]]![[语法-405-结构化绑定声明-since-c-17-04.png]]![[语法-405-结构化绑定声明-since-c-17-05.png]]

> [!example]- get
> ![[语法-460-get-01.png]]
>
> ![[语法-460-get-02.png]]

> [!example]- make_tuple
> ![[语法-461-make-tuple-01.png]]
>
> ![[语法-461-make-tuple-02.png]]

> [!example]- make_pair
> ![[语法-471-make-pair-01.png]]

> [!example]- pair
> ![[语法-472-pair-01.png]]
>
> ![[语法-472-pair-02.png]]
>
> ![[语法-472-pair-03.png]]
>
> ![[语法-472-pair-04.png]]
>
> ![[语法-472-pair-05.png]]

> [!example]- tuple_size
> ![[语法-473-tuple-size-01.png]]
>
> ![[语法-473-tuple-size-02.png]]

> [!example]- tuple_element
> ![[语法-474-tuple-element-01.png]]
>
> ![[语法-474-tuple-element-02.png]]

> [!example]- C++20 之前的比较运算符
>
> > [!cpp-strip|stack]
> > ![[语法-475-operator-until-c-20-01.png]]![[语法-475-operator-until-c-20-02.png]]![[语法-475-operator-until-c-20-03.png]]

---

[[固定长度位集|← 固定长度位集]]　·　[[可选值与类型安全联合|可选值与类型安全联合 →]]
