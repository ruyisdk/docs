---
title: 概览
sidebar_position: 1
---


# 概览

RuyiSDK Eclipse 插件是面向 RISC\-V 开发的 Eclipse 扩展工具。它将 RuyiSDK 环境管理能力集成到 Eclipse 中，支持 RISC\-V 工程创建、工具链与 sysroot 配置、Ruyi 虚拟环境管理，以及项目的构建、运行和调试，帮助开发者在统一的 IDE 中完成 RISC\-V 应用开发。

# 工作台概览

<img width="1118" height="610" alt="eeefe87dc63c6179601d0a42f37bf0c8" src="https://github.com/user-attachments/assets/ae50552e-8e12-4f63-ad2b-1694d40df728" />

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

# 插件功能总览

## 1、Ruyi 环境检测与安装

检测本地 Ruyi 环境，在未安装或存在新版本是提供自动引导，也可支持通过菜单栏手动启动。展开顶部菜单栏的 "RuyiSDK"，单击 "Ruyi Installation" 即可。安装完成后，再次点击，插件会执行环境检查。会弹出 "Ruyi is up\-to\-date" 窗口，表示 Ruyi 包管理器已安装且当前为最新版本。

<img width="353" height="307" alt="36cb87b737dc47bb7cb9b415d5811e1e" src="https://github.com/user-attachments/assets/47404946-cbf6-4449-aece-2bf8857960d1" />

<img width="503" height="72" alt="image 2" src="https://github.com/user-attachments/assets/3534e725-4c2e-4893-b0e9-60fe98d1cd28" />

<img width="509" height="401" alt="bc357e8f23a739c68d5f5247979d260e" src="https://github.com/user-attachments/assets/ae0da0e5-c05a-4741-89fa-329044390b7a" />

## 2、软件包浏览与管理

展开顶部菜单栏的 "RuyiSDK"，单击 "Views"\-"Package Explorer" 即可查看 Ruyi 软件包、刷新列表并打开软件包目录，方便确认当前可用的开发资源。

<img width="509" height="233" alt="image 1" src="https://github.com/user-attachments/assets/5fe8aeb4-347f-46ba-a8de-fb159a709274" />

## 3、虚拟环境管理

展开顶部菜单栏的 "RuyiSDK"，单击 "Views"\-"Venv" 可以查看、创建和应用虚拟环境，并管理 Prpfile 、工具链及 QEMU 相关配置。

<img width="509" height="405" alt="fecd667d72094341382e7c4e5da105fd" src="https://github.com/user-attachments/assets/c3cddae2-b493-48ad-9aea-7d9a02cd9943" />

## 4、项目创建与配置

展开顶部菜单栏 "File"，单击 "New"\-"C/C\+\+ Project"即可创建项目，右键创建好的项目 "RuyiSDK"\-"New venv\.\.\."/"Apply venv\.\.\."，可以为项目配置对应的虚拟环境、工具链和 sysroot 。

<img width="317" height="563" alt="image" src="https://github.com/user-attachments/assets/8a19f2c3-20a9-4747-89d5-08e9982c9bcd" />
