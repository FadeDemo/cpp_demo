---
title: "Boost 已经找到，为什么还报找不到 lexical_cast.hpp？"
aliases: ["如何使用外部库", "Windows", "Boost"]
用途: 排错
cssclasses: ["cpp-guide"]
---

# Boost 已经找到，为什么还报找不到 lexical_cast.hpp？

[[构建与调试|← 构建与调试]]　/　[[C++|首页]]

原记录使用 Windows、CLion 和 Cygwin。配置阶段已经结束，编译 `lexcast.cpp` 时却找不到 `boost/lexical_cast.hpp`。先在实际编译命令里查 `-I`，目录的下一层应当能看到 `boost` 文件夹。再核对 Windows 路径和工具链所见的路径是否一致。

原图在 Boost 1.84 的 `tools/build` 下执行过 `bootstrap.bat gcc` 和 `.\b2 toolset=gcc install`。这是准备构建工具的步骤。`lexical_cast` 直接依赖头文件，装好 b2 后还得让编译器看见头文件目录。

旧项目可能使用 CMake 自带的 `FindBoost`。CMake 3.30 起，策略 `CMP0167` 为 `NEW` 时走上游包配置。先核对 `Boost_DIR`、`CMAKE_PREFIX_PATH` 和包导出的目标。原页只有失败现场，没有记录最后是哪一步修好了。

- [ ] #待实践 在原 Windows 工具链下检查目标收到的头文件路径，再试[[Boost lexical_cast]]。

[Boost 版本记录](https://www.boost.org/users/history/) · [1.84 Windows 入门](https://www.boost.org/doc/libs/1_84_0/more/getting_started/windows.html#id30) · [旧版导入目标讨论](https://stackoverflow.com/questions/42123509) · [FindBoost 版本说明](https://cmake.org/cmake/help/latest/module/FindBoost.html)

---

[[头文件目录与链接依赖|← 头文件目录与链接依赖]]
