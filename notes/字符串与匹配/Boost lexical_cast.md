---
title: "字符串转数字时，怎样处理失败？"
aliases: ["LexicalCast", "lexical_cast"]
用途: 用法
cssclasses: ["cpp-guide"]
---

# 字符串转数字时，怎样处理失败？

[[字符串与匹配|← 字符串与匹配]]　/　[[C++|首页]]

使用 Boost 的 `boost::lexical_cast<int>(text)` 需要相应头文件。转换失败时它会抛出 `boost::bad_lexical_cast`。如果输入可能带单位，先决定是否允许只读数字前缀，再选转换接口。

## 把计算结果放进一句话

原图对应 `cpp-primer-plus/sample/chapter-18/lexcast.cpp`。程序读入体重，先把原值转换成字符串，再乘以 1.1，转换新值并拼接成一句话。用 50 做输入，新数值预期为 55，具体打印位数受浮点转换影响。

这个例子用到 `boost/lexical_cast.hpp`。若编译器找不到它，转到[[Windows 下查找 Boost]]。

---

[[数字与字符串互转|← 数字与字符串互转]]
