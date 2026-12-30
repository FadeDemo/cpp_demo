---
title: "构建成功，为什么运行的还是另一个程序？"
aliases: ["vscode", "配置使用cmake项目", "配置导入的项目", "debug", "配置CMAKE_BUILD_TYPE", "配置cache variables", "配置程序运行的环境变量"]
用途: 用法
cssclasses: ["cpp-guide"]
---

# 构建成功，为什么运行的还是另一个程序？

[[构建与调试|← 构建与调试]]　/　[[C++|首页]]

1. 打开包含顶层 `CMakeLists.txt` 的文件夹。原环境装了 C/C++ 和 CMake Tools 等扩展。只打开一个源文件时，配置命令可能找不到项目。
2. 从命令面板运行 `CMake: Configure`，选择对应工具链。单配置生成器用 `CMAKE_BUILD_TYPE` 区分 Debug 和 Release。缓存变量可以在 `CMake: Edit CMake Cache (UI)` 中核对。
3. 单独检查启动目标。原截图切换到了 `assign`，构建所有目标和启动某一个程序是两次选择。启动调试前再看一次目标名称。
4. 把程序参数放进调试配置的 `args` 数组。原项目把跟踪文件、配置文件和 `-rsuNum=4` 分开传入，用环境变量 `NS_LOG` 选择日志组件。

命令和按钮来自当时的界面。找不到相同位置时，先在命令面板搜索 CMake 和目标名。

## 调试参数

沿用原页的参数名，路径换成相对工作目录的示例。

```json
{
  "cmake.debugConfig": {
    "args": ["-traceFile=area1ns2mobility", "-configFile=area1ns2config.tcl", "-rsuNum=4"],
    "environment": [
      {"name": "NS_LOG", "value": "experiment=debug:VehicleApp=debug:RsuApp=debug"}
    ]
  }
}
```

---

[[CLion 工具链与文件大小限制|← CLion 工具链与文件大小限制]]　·　[[clangd 与格式化工具|clangd 与格式化工具 →]]
