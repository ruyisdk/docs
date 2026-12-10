---
title: 安装插件
sidebar_position: 2
---

# 安装插件

RuyiSDK Eclipse 插件主要是为了增强面向 RISC-V 的开发能力，建议基于 [Eclipse IDE for Embedded C/C++ Developers](https://www.eclipse.org/downloads/packages/release/2026-09/r/eclipse-ide-embedded-cc-developers)  或 [RuyiSDK IDE for Eclipse](https://mirror.iscas.ac.cn/ruyisdk/ide/0.0.3/) 上安装 RuyiSDK 插件以获得相关插件能力。插件提供 Eclipse Marketplace 应用市场安装、在线安装和离线安装三种方式，网络正常时推荐使用应用市场或在线安装方式。

> RuyiSDK IDE for Eclipse 是基于 Eclipse 打包工程构建的 IDE，计划是将自研的插件等都集成进去，但是目前人力有限更新维护进度不及，推荐基于 Eclipse IDE for Embedded C/C++ Developers 安装 RuyiSDK 插件使用。
>
> Eclipse IDE for Embedded C/C++ Developers 的安装：可参考 [Eclipse 官方使用说明](https://help.eclipse.org/latest/index.jsp)文档。
>
> RuyiSDK IDE for Eclispe 的安装：参考[RuyiSDK IDE for Eclipse 下载安装](https://lcnb7l857vsj.feishu.cn/wiki/FfaUw0hL1ia8K6k11tocTUNKnTe)。

## 应用市场安装（推荐）

1. 展开顶部菜单栏的 "Help"，单击 "Eclipse Marketplace..."，打开 "Eclipse Marketplace" 窗口。

![image](./assets/install-eclipse-marketplace.png)

2. 在 "Find" 搜索框中输入 "ruyisdk"，点击右侧的 "Go" 按钮进行检索，在搜索结果中找到 "RuyiSDK v0.1.6"，单击条目右侧的 "Install" 按钮。

![image](./assets/install-ruyisdk.png)

3. 进入 "Review Licenses" 页面，阅读许可协议，选择 "I accept the terms of the license agreement" ，然后单击 "Finish"。

![image](./assets/install-agreement.png)

4. 在信任内容确信弹窗中，核对更新站点来源，勾选 "Remember selected authorities"，点击 "Trust Selected"；若弹出 "Always Trust Everything Confirmation" 风险提示，确认来源可信后选择 "Yes, I Accept the Risk"。

![image](./assets/install-trust-selected.png)

## 在线安装（推荐）

1. 展开顶部菜单栏的 "Help"，单击 "Install New Software..." 打开 "Install" 窗口。单击 "Add..." 按钮打开 "Add Repository" 对话框，填写如下内容后单击 "Add" 按钮：

- Name: `RuyiSDK Updates (GitHub)`

- Location: `https://ruyisdk.github.io/ruyisdk-eclipse-plugins/`

![image](./assets/install-online.png)

2. 待数据加载完毕后，勾选 "RuyiSDK IDE" ，再单击 "Next" 按钮开始安装。

![image](./assets/install-online-02.png)

3. 安装过程中会弹出安全确认窗口，会询问是否信任来源未知、没有数字签名的插件内容？插件来自官方文档提供的更新源，可勾选列表前面的方框，然后点击`Trust Selected`继续。

![image](./assets/install-online-03.png)

4. 插件安装完成后，IDE 会弹出软件更新提示，询问是否重启以应用更新。此时点击 `Restart Now`立即重启 RuyiSDK IDE，使新安装的插件正常加载并生效。

![image](./assets/install-restart.png)

5. 插件安装完成并重启 RuyiSDK IDE 后，工作台顶部菜单栏将出现`RuyiSDK`选项，代表插件已成功加载。将来可通过顶部菜单栏的 "Help" - "Check for Updates" 升级插件。

## 离线安装

1. 在网络受限的环境中，可通过预先下载的 zip 包安装插件。从 [GitHub Releases](https://github.com/ruyisdk/ruyisdk-eclipse-plugins/releases/tag/v0.1.6) 下载 `ruyisdk-eclipse-plugins-<版本号>.zip`。这里以 0.1.4 版本为例。

![image](./assets/install-offline.png)

2. 展开顶部菜单栏的 "Help"，单击 "Install New Software..." 打开 "Install" 窗口。单击 "Add..." 按钮打开 "Add Repository" 对话框，再单击 "Archive..." 选择刚才下载的 zip 文件，然后单击 "Add" 按钮。

![image](./assets/install-offline-02.png)

3. 勾选 "RuyiSDK IDE" 后单击 "Next" 按钮开始安装。

![image](./assets/install-offline-03.png)

将来若需要升级插件，请下载最新版本的 zip 包并重复上述步骤。
