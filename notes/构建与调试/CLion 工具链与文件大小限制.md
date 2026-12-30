---
title: "同一个项目换了工具链，先检查什么？"
aliases: ["不同系统cpp源代码文件后缀名", "部分ide中为了避免程序马上消失", "Clion", "创建项目", "Bundled toolset的安装位置", "配置自定义的toolset时", "the file size exceeds the configured limit"]
用途: 排错
cssclasses: ["cpp-guide"]
---

# 同一个项目换了工具链，先检查什么？

[[构建与调试|← 构建与调试]]　/　[[C++|首页]]

从 C++ 可执行项目开始，确认源文件后缀和编译器匹配。常见的有 `.cpp`、`.cc` 和 `.cxx`，区分大小写的系统上还会遇到 `.C`。选自定义工具链时，原笔记指定的是安装根目录。原来的 Windows 截图在 CLion 安装目录的 `bin` 下找到了 `mingw`、`gdb` 和 `lldb`。新建示例当时选了 C++17，仓库顶层配置用 C++20。

如果只有大文件失去代码提示，先查 `The file size exceeds the configured limit`。原图在自定义属性文件里调整了 `idea.max.intellisense.filesize`。提高上限会增加分析开销。

程序输出一闪而过时，直接从终端运行能保留输出。原页还记了用 `cin.get()` 等待输入的办法，要留意缓冲区里残留的换行。

[CLion 自定义属性](https://www.jetbrains.com/help/clion/tuning-the-ide.html)

## 原图与批注

> [!example]- 不同系统cpp源代码文件后缀名
> ![[常识-002-不同系统cpp源代码文件后缀名-01.png]]

> [!example]- 部分ide中为了避免程序马上消失
> ![[常识-003-部分ide中为了避免程序马上消失-01.png]]
>
> ![[常识-003-部分ide中为了避免程序马上消失-02.png]]

---

[[VS Code 配置与调试 CMake 项目|VS Code 配置与调试 CMake 项目 →]]
