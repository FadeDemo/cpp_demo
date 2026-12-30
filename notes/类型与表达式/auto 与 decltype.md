---
title: "给变量名加一对括号，为什么推导结果变了？"
aliases: ["占位符类型说明符", "auto", "decltype"]
用途: 实验
cssclasses: ["cpp-guide"]
---

# 给变量名加一对括号，为什么推导结果变了？

[[类型与表达式|← 类型与表达式]]　/　[[C++|首页]]

对单独的变量名，`decltype(x)` 取声明类型。写成 `decltype((x))` 时，编译器要看表达式的值类别。若 `x` 是普通的 `int` 变量，第二个结果就是 `int&`。

`auto y = x;` 复制出一个新值，`auto& y = x;` 才保留引用。另见[[表达式的值类别]]。

```cpp
#include <type_traits>

int x = 1;
static_assert(std::is_same_v<decltype(x), int>);
static_assert(std::is_same_v<decltype((x)), int&>);
```

## 原图与批注

> [!example]- 占位符类型说明符
>
> > [!cpp-strip|stack]
> > ![[语法-026-占位符类型说明符-01.png]]![[语法-026-占位符类型说明符-02.png]]![[语法-026-占位符类型说明符-03.png]]

> [!example]- auto
> ![[语法-105-auto-01.png]]
>
> ![[语法-105-auto-02.png]]
>
> ![[语法-105-auto-03.png]]
>
> ![[语法-105-auto-04.png]]

> [!example]- decltype
> ![[语法-146-decltype-01.png]]
>
> ![[语法-146-decltype-02.png]]
>
> ![[语法-146-decltype-03.png]]
>
> ![[语法-146-decltype-04.png]]
>
> ![[语法-146-decltype-05.png]]
>
> ![[语法-146-decltype-06.png]]
>
> ![[语法-146-decltype-07.png]]
>
> ![[语法-146-decltype-08.png]]
>
> ![[语法-146-decltype-09.png]]
>
> > [!cpp-strip|stack]
> > ![[语法-146-decltype-10.png]]![[语法-146-decltype-11.png]]
>
> ![[语法-146-decltype-12.png]]
>
> ![[语法-146-decltype-13.png]]
>
> ![[语法-146-decltype-14.png]]
>
> ![[语法-146-decltype-15.png]]
>
> ![[语法-146-decltype-16.png]]
>
> ![[语法-146-decltype-17.png]]
>
> ![[语法-146-decltype-18.png]]
>
> ![[语法-146-decltype-19.png]]

---

[[表达式的值类别|← 表达式的值类别]]
