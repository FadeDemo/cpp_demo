---
title: "指针本身和指向的对象，哪一个不能改？"
aliases: ["const", "类成员函数有const时不能和static一起用", "mutable", "cv限定符"]
用途: 原理
cssclasses: ["cpp-guide"]
---

# 指针本身和指向的对象，哪一个不能改？

[[类型与表达式|← 类型与表达式]]　/　[[C++|首页]]

`const int* p` 限制通过 `p` 修改整数，`int* const p` 则把指针本身固定下来。给普通非静态成员函数加尾部 `const`，会限制它通过 `this` 修改对象。缓存等成员可以单独声明为 `mutable`。

`volatile` 不能代替线程同步。静态成员函数没有 `this`，也没有尾部的 cv 限定。

## 原图与批注

> [!example]- const
> ![[语法-149-const-01.png]]
>
> ![[语法-149-const-02.png]]

> [!example]- 顶层 cv 限定
> ![[语法-150-Where-is-the-definition-of-01.png]]
>
> ![[语法-150-Where-is-the-definition-of-02.png]]

> [!example]- mutable
> ![[语法-191-mutable-01.png]]
>
> ![[语法-191-mutable-02.png]]

> [!example]- cv限定符
> ![[语法-192-cv限定符-01.png]]
>
> ![[语法-192-cv限定符-02.png]]
>
> ![[语法-192-cv限定符-03.png]]

---

[[常量表达式与静态断言|常量表达式与静态断言 →]]
