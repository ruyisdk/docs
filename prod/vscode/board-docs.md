---
sidebar_position: 7
title: 开发板示例文档
description: 在 RuyiSDK 示例面板中按厂商与型号检索 RISC-V 开发板规格与示例，并联动 VS Code Chat 执行
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# 开发板示例文档

RuyiSDK VS Code 插件内置 **`RuyiSDK 示例`** 面板，支持检索 RISC-V 开发板硬件规格与示例并在官方 VS Code 中预填至 Chat 输入框。通过欢迎首页 **`RuyiSDK 示例`** 或 **`RuyiSDK: 展示开发板文档`** 打开，也可直接浏览 [在线版 Board Docs](https://boards.ruyisdk.org/)、[CoreMark 案例](https://ruyisdk.org/docs/VSCode-Plugins/cases/case1/) 与 [Milk-V Duo 案例](https://ruyisdk.org/docs/VSCode-Plugins/cases/case2/)。

## 检索规格与使用示例

面板加载 `https://boards.ruyisdk.org/`，顶部支持 **`EN`** / **`中文`** 切换：

![开发板示例中心](./assets/screenshots/card-10-board-docs-overview-and-detail.png)

| 操作阶段 | 面板区域 | 交互说明 |
| :--- | :--- | :--- |
| **1. 筛选开发板** | 左侧筛选树、搜索框与板卡网格 | 点击板卡卡片、输入关键字搜索，或按 **`芯片厂商 -> SoC 型号 -> 开发板版本`** 展开，如 `Sophgo -> CV1800B -> Milk-V Duo (64M)` |
| **2. 核对规格与示例** | 右侧规格区 + 下方 **`示例列表`** | 上方展示芯片厂商、SoC、CPU 核心与内存等硬件规格，下方列出适用示例文档与更新信息 |
| **3. 联动 Chat 执行** | 示例正文 + 右上角 **`在 VS Code 中使用`** | 官方 VS Code 启用内置 Chat 或 GitHub Copilot Chat 后，点击 **`在 VS Code 中使用`** 可下载远程 Markdown 并连同提示词预填至 Chat 输入框，但不自动发送；**VSCodium** 默认隐藏该按钮，可复制代码块到终端执行 |

## 常见问题排查

- **点击 `在 VS Code 中使用` 无响应**：检查 **`输出 -> RuyiSDK`** 网络日志，并在扩展视图确认内置 Chat 或 GitHub Copilot Chat 已启用。
- **面板显示网络不可用**：面板依赖 `https://boards.ruyisdk.org/`，恢复联网后先关闭当前 **`RuyiSDK 示例`** 标签页，再重新执行 **`RuyiSDK: 展示开发板文档`**。
- **为实体开发板烧录系统镜像或 MCU 固件**：
  - **Linux 开发板系统镜像**：写入 SD 卡、NVMe 或 eMMC 系统镜像时运行交互向导 `ruyi device provision`、使用 [Ruyi Imager](https://ruyisdk.org/docs/Imager/)，或按板卡文档执行 `dd`、`fastboot` 等命令；
  - **沁恒 WCH RISC-V MCU 固件**：连接 WCH-Link 调试器刷写 CH32V 等微控制器固件时，安装并使用 `board-util/wlink`。

:::tip 下一步

- 前往 **[提取源码包](./extract.md)** 将 `coremark` 或 `milkv-duo-examples` 提取到工作区；
- 前往 **[新闻与状态栏](./news.md)** 了解双语社区新闻与底部状态栏常驻入口。

:::
