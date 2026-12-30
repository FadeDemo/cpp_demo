---
title: "noexcept(expr) 会真的执行表达式吗？"
aliases: ["noexcept()", "异常规范", "noexcept"]
用途: 原理
cssclasses: ["cpp-guide"]
---

# noexcept(expr) 会真的执行表达式吗？

[[异常与资源|← 异常与资源]]　/　[[C++|首页]]

运算符 `noexcept(expr)` 只检查表达式是否可能抛出异常。函数声明里的 `noexcept` 则约束异常能否离开函数。内部抛出再捕获仍然可以，异常一旦越过这个边界就会触发终止。

旧笔记里的动态异常规范要结合当时的标准阅读。写泛型包装函数时，可把内部调用的检查结果用作外层函数的异常说明。

## 原图与批注

> [!example]- noexcept()
> ![[语法-097-noexcept-01.png]]
>
> ![[语法-097-noexcept-02.png]]

> [!example]- 异常规范
> ![[语法-260-异常规范-01.png]]
>
> ![[语法-260-异常规范-02.png]]

> [!example]- noexcept
>
> > [!cpp-strip|stack]
> > ![[语法-266-noexcept-01.png]]![[语法-266-noexcept-02.png]]![[语法-266-noexcept-03.png]]![[语法-266-noexcept-04.png]]![[语法-266-noexcept-05.png]]

---

[[栈展开与 RAII|← 栈展开与 RAII]]
