---
title: "只要排在第 k 位的元素，需要把整个区间排好吗？"
aliases: ["sort", "max", "min", "ranges::sort（since c++20）", "ranges::max(since c++20)", "ranges::max_element（since c++20）", "ranges::min（since c++20）", "nth_element"]
用途: 用法
cssclasses: ["cpp-guide"]
---

# 只要排在第 k 位的元素，需要把整个区间排好吗？

[[迭代器与算法|← 迭代器与算法]]　/　[[C++|首页]]

若下标 k 从 0 开始且小于元素个数，可以把 `begin + k` 传给 `nth_element`。该位置的元素和完全排序后的结果等价，左右两段内部仍可能无序。

要完整顺序才用 `sort`。查最大值还要分清 `ranges::max` 和 `ranges::max_element`，后者返回位置，空区间返回末尾。

## 原图与批注

> [!example]- algorithm · sort
> ![[标准库-006-sort-01.png]]
>
> ![[标准库-006-sort-02.png]]

> [!example]- algorithm · max
> ![[标准库-007-max-01.png]]
>
> ![[标准库-007-max-02.png]]
>
> ![[标准库-007-max-03.png]]

> [!example]- `ranges::sort（since c++20）`
> ![[标准库-024-ranges-sort-since-c-20-01.png]]
>
> ![[标准库-024-ranges-sort-since-c-20-02.png]]
>
> ![[标准库-024-ranges-sort-since-c-20-03.png]]
>
> ![[标准库-024-ranges-sort-since-c-20-04.png]]

> [!example]- `algorithm · ranges::max(since c++20)`
> ![[标准库-027-ranges-max-since-c-20-01.png]]
>
> ![[标准库-027-ranges-max-since-c-20-02.png]]
>
> ![[标准库-027-ranges-max-since-c-20-03.png]]

> [!example]- `ranges::max_element（since c++20）`
> ![[标准库-028-ranges-max-element-since-c-01.png]]
>
> ![[标准库-028-ranges-max-element-since-c-02.png]]

> [!example]- `algorithm · ranges::min（since c++20）`
> ![[标准库-029-ranges-min-since-c-20-01.png]]
>
> ![[标准库-029-ranges-min-since-c-20-02.png]]
>
> ![[标准库-029-ranges-min-since-c-20-03.png]]

> [!example]- algorithm · nth_element
> ![[标准库-033-nth-element-01.png]]
>
> ![[标准库-033-nth-element-02.png]]
>
> ![[标准库-033-nth-element-03.png]]

---

[[有序区间的上下界|有序区间的上下界 →]]
