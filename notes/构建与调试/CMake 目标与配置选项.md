---
title: "怎样只编译仓库里的一个例子？"
aliases: ["CMake", "option", "CMake语法 · 选项（option） - kaizenly - 博客园", "编译cpp", "math"]
用途: 用法
cssclasses: ["cpp-guide"]
---

# 怎样只编译仓库里的一个例子？

[[构建与调试|← 构建与调试]]　/　[[C++|首页]]

本项目顶层文件要求 CMake 3.27，并把 C++ 标准设为 20。先在仓库根目录配置，再选目标。下面的命令会写入构建目录。

```sh
cmake -S . -B build
cmake --build build --target myfirstmain
```

`add_executable` 记录参与构建的源文件。混合 C 和 C++ 时要为项目启用相应语言。`option(BUILD_EXAMPLES "Build examples" OFF)` 声明开关，配置时可传 `-DBUILD_EXAMPLES=ON`。已有缓存值时，修改默认值未必会改变本次配置。

`math(EXPR bytes "16 * 1024 * 1024")` 得到整数 16777216。原页把这个结果交给链接器设置栈大小，见[[编译选项与 GDB]]。

[原页摘录的 option 示例](https://www.cnblogs.com/Braveliu/p/15665143.html)

## 在同一个项目里编译 C 和 C++

原记录的两个目标分别使用 `main.cpp` 和 `dp/p1216.c`。下面沿用那份项目的文件名和语言版本。

```cmake
project(luogu LANGUAGES C CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_C_STANDARD 11)
add_executable(luogu main.cpp)
add_executable(p1216 dp/p1216.c)
```

---

[[find_package 与动态库路径|find_package 与动态库路径 →]]
