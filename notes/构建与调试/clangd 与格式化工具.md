---
title: "补全或格式化出现两套结果怎么办？"
aliases: ["更换clangd", "格式化工具"]
用途: 排错
cssclasses: ["cpp-guide"]
---

# 补全或格式化出现两套结果怎么办？

[[构建与调试|← 构建与调试]]　/　[[C++|首页]]

原配置先安装 clangd 可执行程序和对应的 VS Code 扩展，再将 C/C++ 扩展的 `C_Cpp.intelliSenseEngine` 设置为 `disabled`，避免两套补全同时工作。

格式化单独处理。在 C++ 的语言设置里选一个默认格式化程序，再检查它读到的 `.clang-format`。本项目根目录已有这份文件。

---

[[VS Code 配置与调试 CMake 项目|← VS Code 配置与调试 CMake 项目]]
