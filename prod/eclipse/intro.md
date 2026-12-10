---
title: 概览
sidebar_position: 1
---


# 概览

RuyiSDK Eclipse 插件是面向 RISC-V 开发的 Eclipse 扩展工具。它将 RuyiSDK 环境管理能力集成到 Eclipse 中，支持 RISC-V 工程创建、工具链与 sysroot 配置、Ruyi 虚拟环境管理，以及项目的构建、运行和调试，帮助开发者在统一的 IDE 中完成 RISC-V 应用开发。

## 工作台概览

![image](./assets/intro-workbench.png)

| 菜单栏 | 功能说明 |
| :--- | :--- |
| File  |新建项目、文件，导入或导出内容，以及切换工作空间、退出 IDE 。 |
| Edit | 复制、粘贴、撤销等基础编辑操作。 |
| Source | 代码格式化、注释、跳转和重构相关操作。 |
| Refactor | 重命名、移动等代码重构功能。 |
| Navigate | 查找资源、跳转到定义、查看历史记录。 |
| Project | 项目构建、清理和编译设计。 |
| RuyiSDK | Ruyi 专属功能入口，可用于安装 Ruyi、管理虚拟环境和配置工具链。 |
| Window | 打开终端、控制台等视图，也可重置窗口布局。 |
| Help | 查看帮助文档、欢迎页和 IDE 版本信息。 |

## 插件功能总览

### 1、Ruyi 环境检测与安装

检测本地 Ruyi 环境，在未安装或存在新版本时提供自动引导，也可支持通过菜单栏手动启动。展开顶部菜单栏的 "RuyiSDK"，单击 "Ruyi Installation" 即可。安装完成后，再次点击，插件会执行环境检查。会弹出 "Ruyi is up-to-date" 窗口，表示 Ruyi 包管理器已安装且当前为最新版本。

![image](./assets/intro-wizard.PNG)

![image](./assets/intro-manual-start.PNG)

![image](./assets/intro-up-to-date.PNG)

### 2、软件包浏览与管理

展开顶部菜单栏的 "RuyiSDK"，单击 "Views"-"Package Explorer" 即可查看 Ruyi 软件包、刷新列表并打开软件包目录，方便确认当前可用的开发资源。

![image](./assets/intro-package.png)

### 3、虚拟环境管理

展开顶部菜单栏的 "RuyiSDK"，单击 "Views"-"Venv" 可以查看、创建和应用虚拟环境，并管理 Prpfile 、工具链及 QEMU 相关配置。

![image](./assets/intro-venv.png)

### 4、项目创建与配置

展开顶部菜单栏 "File"，单击 "New"-"C/C++ Project"即可创建项目，右键创建好的项目 "RuyiSDK"-"New venv..."/"Apply venv..."，可以为项目配置对应的虚拟环境、工具链和 sysroot 。

![image](./assets/intro-project-config.png)
