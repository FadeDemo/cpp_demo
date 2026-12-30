---
title: "CMake 找到了 OpenCV，换台机器为什么还是启动不了？"
aliases: ["find_package", "cmake find_package路径详解 - 知乎", "内置模块"]
用途: 排错
cssclasses: ["cpp-guide"]
---

# CMake 找到了 OpenCV，换台机器为什么还是启动不了？

[[构建与调试|← 构建与调试]]　/　[[C++|首页]]

先分清失败发生在哪一步。配置时，模块模式找 `FindOpenCV.cmake`，配置模式找 `OpenCVConfig.cmake` 或 `opencv-config.cmake`。检查 `CMAKE_MODULE_PATH`、安装前缀和已有缓存，可以解释为什么总选中另一份安装。

`OpenCV_DIR` 可以指向包含包配置文件的目录，`CMAKE_PREFIX_PATH` 则提供搜索前缀。在 Unix 上，前缀下的 `lib/cmake`、`share` 等目录都可能参与查找。原文还列了系统路径、框架和应用包路径。要知道本机到底试了哪些位置，可以在配置时加 `--debug-find`。

```cmake
find_package(OpenCV REQUIRED)
add_executable(my_bin src/my_bin.cpp)
target_include_directories(my_bin PRIVATE ${OpenCV_INCLUDE_DIRS})
target_link_libraries(my_bin PRIVATE ${OpenCV_LIBS})
```

Linux 启动程序时，动态加载器还得找到共享库。可以用 `readelf -d ./my_bin` 查 `NEEDED`、`RPATH` 和 `RUNPATH`，原文还演示了 `chrpath`。复制程序以后，旧的绝对路径可能失效。临时指定 `LD_LIBRARY_PATH` 能帮助判断是否缺搜索目录，交付时再考虑安装路径和相对布局。

[原页剪藏的 OpenCV 案例](https://zhuanlan.zhihu.com/p/50829542) · [CMake 搜索规则](https://cmake.org/cmake/help/latest/command/find_package.html) · [内置模块目录](https://cmake.org/cmake/help/latest/manual/cmake-modules.7.html)

---

[[CMake 目标与配置选项|← CMake 目标与配置选项]]　·　[[头文件目录与链接依赖|头文件目录与链接依赖 →]]
