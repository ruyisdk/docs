---
title: Lichee Pi 4A 上的 RISC-V Hello 开发示例
sidebar_position: 5
---

# Lichee Pi 4A 上的 RISC-V Hello 开发示例

本文主要介绍如何在 RuyiSDK IDE 中完成Lichee Pi 4A 开发环境的基础配置，并进行 RISC-V 示例项目的创建、构建与运行。通过新建并应用 Ruyi 虚拟环境、编译工程生成`.elf`文件，再借助 QEMU 完成程序运行验证，梳理从环境配置到程序运行的完整基础流程。

## 一、环境与工作准备

### 1.根据[下载](https://lcnb7l857vsj.feishu.cn/wiki/FfaUw0hL1ia8K6k11tocTUNKnTe?fromScene=spaceOverview)[安装](https://lcnb7l857vsj.feishu.cn/wiki/AjVgwp9RDiNBPwkh0wecsPKunQe?fromScene=spaceOverview)打开 RuyiSDK IDE

### 2.使用 IDE 安装 Ruyi 包管理器

启动 IDE，展开顶部菜单栏的 "RuyiSDK"，单击 "Ruyi Installation" 打开 Ruyi 安装向导，按照指引操作。完成安装后展开菜单栏的 "File"，单击 "Restart" 重启 IDE 。

- 操作系统: Ubuntu 24.04 x86_64

- IDE: Eclipse IDE for Embedded C/C++ Developers 2026-06 (4.40.0)

![image](./assets/case-lpi4a-01.png)

## 二、新建 C/C++ 项目

启动 IDE，依次展开顶部菜单栏的 "File" - "New"，在 "C/C++ Project" 窗口中单击 "C++ Managed Build" 向导。

![image](./assets/case-lpi4a-02.png)

在 "C++ Project" 页面的 "Project type" 中选择 "Executable" - "Hello World RISC-V C++ Project"，"Toolchains" 选择 "RISC-V Cross GCC"。

![image](./assets/case-lpi4a-03.png)

清空 "Basic Settings" 页面中提供的链接器参数 "Linker other options"。

![image](./assets/case-lpi4a-04.png)

在 "GNU RISC-V Cross Toolchain" 页面不需要做任何配置，直接单击 "Finish"。

## 三、为新项目创建虚拟环境

在 "Project Explorer" 中右键单击刚才的项目，在 "RuyiSDK" 中单击 "New Venv..." 打开 "New virtual environment" 窗口。在 "Profiles" 中选择 "sipeed-lpi4a"；在 "Toolchains" 中选择最新的 "gnu-plct-xthead"；勾选 "Emulators" 右侧的 "Enable" 并选择最新的 "qemu-user-riscv-xthead"。

> 新版 IDE 将原 "using included sysroot" 调整为 "Include sysroot from selected toolchain" ,本案例选择从所选 gnu-plct-xthead 工具链引入内置 sysroot。

![image](./assets/case-lpi4a-05.png)

点击 "Next" ，进入下一页查看确认无误之后点击 "Finish"。

![image](./assets/case-lpi4a-06.png)

## 四、应用虚拟环境并构建项目

在 "Project Explorer" 中右键单击刚才的项目，在 "RuyiSDK" 中单击 "Apply Venv..." 打开 "Apply venv" 窗口。在列表中选择虚拟环境并单击 "OK"。

![image](./assets/case-lpi4a-07.png)

请留意提示框中包含的 Run 与 Debug 启动配置的名称。

![image](./assets/case-lpi4a-08.png)

在 "Project Explorer" 中右键单击刚才的项目，单击 "Build Project"，即可查看构建成果。

![image](./assets/case-lpi4a-09.png)

项目构建成功，生成文件名以 ".elf" 结尾的可执行程序。

## 五、使用 QEMU 运行与调试程序

### 1、运行程序

在 IDE 顶部工具栏中找到绿色播放按钮，单击其右侧的向下箭头，再单击 "Run Configurations..." 打开 "Run Configurations" 窗口。在左侧列表中展开 "C/C++ Application"，找到与刚才的项目和虚拟环境关联的条目。单击 "Run" 运行构建出的程序。

![image](./assets/cases-lpi4a-12.png)

![image](./assets/case-lpi4a-10.png)

![image](./assets/cases-lpi4a-13.png)

程序最终执行成功。

### 2、调试程序

在 IDE 顶部工具栏中找到绿色昆虫按钮，单击其右侧的向下箭头，再单击 "Debug Configurations..." 打开 "Debug Configurations" 窗口。在左侧列表中展开 "C/C++ Remote Application"，找到与刚才的项目和虚拟环境关联的条目。单击 "Debug" 调试构建出的程序。

![image](./assets/case-lpi4a-11.png)

![image](./assets/cases-lpi4a-14.png)

## 六、问题记录

- Debug 启动时提示找不到 gdb

项目的 Debug 配置可以正常编译，但启动调试时提示无法运行`gdb`。该问题属于调试器环境配置问题，不影响项目构建和 QEMU 运行验证，后续可通过补全调试组件、重新应用 venv 并检查 Debug Configuration 解决。
