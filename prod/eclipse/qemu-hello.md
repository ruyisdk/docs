---
title: 基于 QEMU 的 RISC-V Hello 开发示例
sidebar_position: 4
---

# 基于 QEMU 的 RISC-V Hello 开发示例

本案例使用通用 RISC-V Linux 环境运行`linux_hello`，不依赖具体开发板，适合先熟悉 RuyiSDK IDE 中虚拟环境配置、项目构建以及 QEMU 用户态运行的基础流程。

> 整体操作与 [Lichee Pi 4A 案例](https://lcnb7l857vsj.feishu.cn/wiki/LokhwtvkMi9Hy9k9Vo7cn4Vfnmh?fromScene=spaceOverview)基本一致，主要区别在于目标 profile 和工具链配置不同。

## 一、创建 C/C++ 项目

启动 IDE，依次展开顶部菜单栏的 "File" - "New"，在 "C/C++ Project" 窗口中单击 "C Managed Build" 向导。

![image](./assets/case-qemu-01.PNG)

在 "C Project" 页面的 "Project type" 中选择 "Executable" - "Empty Project"，"Toolchains" 选择 "Linux GCC" ，直接点击 "Finish" 即可。

![image](./assets/case-qemu-02.PNG)

在项目下新建 "hello.c" ，使用默认 C 源文件模板，写入标准 Hello World 代码

![image](./assets/case-qemu-03.PNG)

## 二、为项目创建绑定虚拟环境

在顶端点击 "RuyiSDK"-"Views"-"venv"，打开 "New virtual environment" 窗口。在 "Profiles" 中选择 "generic"；在 "Toolchains" 中选择最新的 "gnu-plct"；勾选 "Emulators" 右侧的 "Enable" 并选择最新的 "qemu-user-riscv-upstream"。

![image](./assets/case-qemu-04.png)

![image](./assets/case-qemu-05.png)

创建完成后，在列表选中项目，点击 "Apply to Project" 将 venv 应用到项目。

![image](./assets/case-qemu-06.png)

## 三、构建与执行

右键项目执行 "Build Project"，生成 Binaries 与 Debug 产物。随后运行程序，控制台输出 "Hello World"，进程以 exit value: 0 正常终止，说明虚拟环境配置、交叉编译与运行链路均正常。

![image](./assets/case-qemu-07.png)
