<!-- markdownlint-configure-file {"MD013": false, "MD033": false, "MD025": false} -->
---
title: Lichee Pi 4A 上的 RISC-V Hello 开发示例
sidebar_position: 5
---


# Lichee Pi 4A 上的 RISC\-V Hello 开发示例

本文主要介绍如何在 RuyiSDK IDE 中完成Lichee Pi 4A 开发环境的基础配置，并进行 RISC\-V 示例项目的创建、构建与运行。通过新建并应用 Ruyi 虚拟环境、编译工程生成`.elf`文件，再借助 QEMU 完成程序运行验证，梳理从环境配置到程序运行的完整基础流程。

# 一、环境与工作准备

## 1.根据[下载](https://lcnb7l857vsj.feishu.cn/wiki/FfaUw0hL1ia8K6k11tocTUNKnTe?fromScene=spaceOverview)[安装](https://lcnb7l857vsj.feishu.cn/wiki/AjVgwp9RDiNBPwkh0wecsPKunQe?fromScene=spaceOverview)打开 RuyiSDK IDE

## 2.使用 IDE 安装 Ruyi 包管理器

启动 IDE，展开顶部菜单栏的 "RuyiSDK"，单击 "Ruyi Installation" 打开 Ruyi 安装向导，按照指引操作。完成安装后展开菜单栏的 "File"，单击 "Restart" 重启 IDE 。

- 操作系统: Ubuntu 24\.04 x86\_64

- IDE: Eclipse IDE for Embedded C/C\+\+ Developers 2026\-06 \(4\.40\.0\)

<img width="347" height="297" alt="image 3" src="https://github.com/user-attachments/assets/8dbfcaef-39c7-41cc-9b78-338ad6496a4d" />

# 二、新建 C/C\+\+ 项目

启动 IDE，依次展开顶部菜单栏的 "File" \- "New"，在 "C/C\+\+ Project" 窗口中单击 "C\+\+ Managed Build" 向导。

<img width="349" height="335" alt="image 1" src="https://github.com/user-attachments/assets/09750822-cd42-438e-bcd4-cbab09f664ef" />

在 "C\+\+ Project" 页面的 "Project type" 中选择 "Executable" \- "Hello World RISC\-V C\+\+ Project"，"Toolchains" 选择 "RISC\-V Cross GCC"。

<img width="425" height="488" alt="5d4fe0bf45fb3999cbc3f0ea40572862" src="https://github.com/user-attachments/assets/150f1493-e823-4d3d-aa17-b2aa35cbf5b7" />

清空 "Basic Settings" 页面中提供的链接器参数 "Linker other options"。

<img width="425" height="491" alt="b92b6363e02ab46df995c1a46c24e701" src="https://github.com/user-attachments/assets/b5716fa9-cebe-4c9f-90ad-4c6a8696339e" />

在 "GNU RISC\-V Cross Toolchain" 页面不需要做任何配置，直接单击 "Finish"。

# 三、为新项目创建虚拟环境

在 "Project Explorer" 中右键单击刚才的项目，在 "RuyiSDK" 中单击 "New Venv\.\.\." 打开 "New virtual environment" 窗口。在 "Profiles" 中选择 "sipeed\-lpi4a"；在 "Toolchains" 中选择最新的 "gnu\-plct\-xthead"；勾选 "Emulators" 右侧的 "Enable" 并选择最新的 "qemu\-user\-riscv\-xthead"。

> 新版 IDE 将原 "using included sysroot" 调整为 "Include sysroot from selected toolchain" ,本案例选择从所选 gnu\-plct\-xthead 工具链引入内置 sysroot。
>
>

<img width="655" height="385" alt="c7542d25cbc9362042f6a655c2312471" src="https://github.com/user-attachments/assets/f89c5cf1-84f6-43c2-98cf-84e96f3d25dc" />

点击 "Next" ，进入下一页查看确认无误之后点击 "Finish"。

<img width="655" height="383" alt="9408bbcf64368fe152a8a3557fded4e8" src="https://github.com/user-attachments/assets/485745ed-e8a6-45f7-b52b-4af002edbe14" />

# 四、应用虚拟环境并构建项目

在 "Project Explorer" 中右键单击刚才的项目，在 "RuyiSDK" 中单击 "Apply Venv\.\.\." 打开 "Apply venv" 窗口。在列表中选择虚拟环境并单击 "OK"。

<img width="560" height="296" alt="4e7dbde64c53e7307d93d6ef900340f0" src="https://github.com/user-attachments/assets/f4b0decb-e5d6-4d76-862b-08949c8be7e6" />

请留意提示框中包含的 Run 与 Debug 启动配置的名称。

<img width="660" height="402" alt="image" src="https://github.com/user-attachments/assets/1ae0ee85-b845-46a4-9f31-ed2da117fd05" />

在 "Project Explorer" 中右键单击刚才的项目，单击 "Build Project"，即可查看构建成果。

<img width="560" height="305" alt="image 4" src="https://github.com/user-attachments/assets/53511b06-9590-4b82-8f08-84f10da7c49f" />

项目构建成功，生成文件名以 "\.elf" 结尾的可执行程序。

# 五、使用 QEMU 运行与调试程序

## 1、运行程序

在 IDE 顶部工具栏中找到绿色播放按钮，单击其右侧的向下箭头，再单击 "Run Configurations\.\.\." 打开 "Run Configurations" 窗口。在左侧列表中展开 "C/C\+\+ Application"，找到与刚才的项目和虚拟环境关联的条目。单击 "Run" 运行构建出的程序。

<img width="473" height="92" alt="image 2" src="https://github.com/user-attachments/assets/278a8192-140d-43e7-82e3-67b4f5100f41" />

<img width="601" height="415" alt="89a9c7a00051203089bc4264cabdcf07" src="https://github.com/user-attachments/assets/24ffab07-27b8-4781-9e83-d21100088d82" />

<img width="563" height="304" alt="32dcda620d56f5895ae9fd6f38adb28d" src="https://github.com/user-attachments/assets/21819c7e-41de-4b4a-9eb3-2a2d9e6f0c63" />

程序最终执行成功。

## 2、调试程序

在 IDE 顶部工具栏中找到绿色昆虫按钮，单击其右侧的向下箭头，再单击 "Debug Configurations\.\.\." 打开 "Debug Configurations" 窗口。在左侧列表中展开 "C/C\+\+ Remote Application"，找到与刚才的项目和虚拟环境关联的条目。单击 "Debug" 调试构建出的程序。

<img width="602" height="409" alt="2bce902c414ffb688b197e8fe46ef5ea" src="https://github.com/user-attachments/assets/6bc2dd06-fd4e-4b97-861d-aee906c9ddac" />

<img width="562" height="311" alt="d6ed68b4346d64c3f8e61851756d33e9" src="https://github.com/user-attachments/assets/b8ec2419-ac42-4af0-bb45-d7b789fd7aeb" />

# 六、问题记录

- Debug 启动时提示找不到 gdb

项目的 Debug 配置可以正常编译，但启动调试时提示无法运行`gdb`。该问题属于调试器环境配置问题，不影响项目构建和 QEMU 运行验证，后续可通过补全调试组件、重新应用 venv 并检查 Debug Configuration 解决。
