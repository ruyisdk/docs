---
sidebar_position: 1
title: 功能概览
description: RuyiSDK VS Code 插件工作台概览与功能章节导航
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# 功能概览

RuyiSDK VS Code 插件是命令行包管理器 `ruyi` 在 [VS Code](https://marketplace.visualstudio.com/items?itemName=RuyiSDK.ruyisdk-vscode-extension) 与 [VSCodium](https://open-vsx.org/extension/RuyiSDK/ruyisdk-vscode-extension) 中的图形界面，扩展 ID 为 `RuyiSDK.ruyisdk-vscode-extension`。

## 工作台概览

![工作台总览](./assets/screenshots/00-index-workbench-5zones-callout.png)

活动栏 **`RuyiSDK`** 视图管理软件包与虚拟环境，欢迎首页 **`RuyiSDK: 显示首页`** 汇集常用入口，底部状态栏提供环境切换、一键 **`构建`** 与新闻入口，编辑器右上角及资源管理器右键分别提供 **`构建项目`** 与 **`提取 RuyiSDK 包`**。

![欢迎首页与状态栏](./assets/screenshots/card-01-workbench-anatomy.png)

## 功能与章节导航

| 章节 | 主要入口与命令 | 功能说明 |
| :--- | :--- | :--- |
| **[安装与配置](./install.md)** | 扩展视图；状态栏 `Ruyi <版本号>`；`RuyiSDK: 检测 Ruyi 安装` / `管理已安装的 Ruyi` | 安装插件，关联或切换 `ruyi`，配置参数与 XDG 目录 |
| **[管理软件包](./packages.md)** | `RuyiSDK 软件包`；`RuyiSDK: 搜索包` / `更新包管理器索引` / `管理仓库` / `清理 Ruyi 资源` | 检索、安装与卸载二进制包，配置镜像、叠加仓与缓存清理 |
| **[管理虚拟环境](./venv.md)** | `RuyiSDK 虚拟环境`；`RuyiSDK: 创建新的虚拟环境` / `检测虚拟环境` / `停用虚拟环境` | 7 步向导组合工具链、模拟器与 Sysroot，激活并注入终端 |
| **[构建工程](./build.md)** | 状态栏 `构建`；标签页 `构建项目`；`RuyiSDK: 构建项目` | 识别 CMake、Makefile 或单文件 `.c` 编译，支持自定义规则 |
| **[提取源码包](./extract.md)** | 资源管理器右键 `提取 RuyiSDK 包`；`RuyiSDK: 提取 RuyiSDK 包` | 检索并解压 `source` 算法基准与示例工程 |
| **[开发板示例文档](./board-docs.md)** | 欢迎首页 `RuyiSDK 示例`；`RuyiSDK: 展示开发板文档` | 按厂商与板卡查阅规格与文档，支持预填至 VS Code Chat |
| **[新闻与状态栏](./news.md)** | 状态栏 `阅读 Ruyi 新闻`；欢迎首页 `新闻`；`RuyiSDK: 显示新闻卡片` | 浏览与筛选未读公告，支持双语切换与状态栏速查 |

:::tip 快速实战
需要端到端实战可直接前往 **[开发流程示例](./tutorial.md)**，依次完成环境创建、交叉编译、QEMU 运行与 GDB 调试。
:::
