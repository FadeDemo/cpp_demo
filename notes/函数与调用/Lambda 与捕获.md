---
title: "回调执行时，它还能读到哪个值？"
aliases: ["lambda函数（c++11）", "给lambda指定一个名称", "相对效率", "捕获变量", "泛型lambda（since c++14）", "是字面类型（since c++ 17）"]
用途: 用法
cssclasses: ["cpp-guide"]
---

# 回调执行时，它还能读到哪个值？

[[函数与调用|← 函数与调用]]　/　[[C++|首页]]

按值捕获保存的是创建闭包时的副本。按引用捕获会观察外部对象的后续变化，前提是调用时那个对象还活着。要把回调带出当前作用域，先逐个核对引用的生命周期。

C++14 的泛型 Lambda 可以用 `auto` 形参。初始化捕获还能写 `[p = std::move(ptr)]`，把独占资源交给闭包。

C++17 起，满足相应常量表达式要求的闭包可以参与编译期计算。下面用一条静态断言同时检查两种捕获。

```cpp
constexpr bool check_capture() {
    int n = 1;
    auto copy = [n] { return n; };
    auto ref = [&n] { return n; };
    ++n;
    return copy() == 1 && ref() == 2;
}
static_assert(check_capture());
```

## 原图与批注

> [!example]- lambda函数（c++11） · 使用场景
> ![[语法-132-使用场景-01.png]]

> [!example]- lambda函数（c++11） · 例子
> ![[语法-133-例子-01.png]]
>
> ![[语法-133-例子-02.png]]
>
> ![[语法-133-例子-03.png]]

> [!example]- 给lambda指定一个名称
> ![[语法-134-给lambda指定一个名称-01.png]]

> [!example]- lambda函数（c++11） · 实际类型
> ![[语法-135-实际类型-01.png]]

> [!example]- 相对效率
> ![[语法-136-相对效率-01.png]]

> [!example]- 捕获变量
> ![[语法-137-捕获变量-01.png]]
>
> ![[语法-137-捕获变量-02.png]]
>
> ![[语法-137-捕获变量-03.png]]
>
> ![[语法-137-捕获变量-04.png]]

> [!example]- 泛型lambda（since c++14）
> ![[语法-138-泛型lambda-since-c-14-01.png]]
>
> > [!cpp-strip|stack]
> > ![[语法-138-泛型lambda-since-c-14-02.png]]![[语法-138-泛型lambda-since-c-14-03.png]]![[语法-138-泛型lambda-since-c-14-04.png]]![[语法-138-泛型lambda-since-c-14-05.png]]

---

[[函数对象与适配器|函数对象与适配器 →]]
