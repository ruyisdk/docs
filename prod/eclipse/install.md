---
title: 安装插件
sidebar_position: 2
---

# 安装插件

RuyiSDK Eclipse 插件主要是为了增强面向 RISC\-V 的开发能力，建议基于 [Eclipse IDE for Embedded C/C\+\+ Developers](https://www.eclipse.org/downloads/packages/release/2026-09/r/eclipse-ide-embedded-cc-developers)  或 [RuyiSDK IDE for Eclipse](https://mirror.iscas.ac.cn/ruyisdk/ide/0.0.3/) 上安装 RuyiSDK 插件以获得相关插件能力。插件提供 Eclipse Marketplace 应用市场安装、在线安装和离线安装三种方式，网络正常时推荐使用应用市场或在线安装方式。

> RuyiSDK IDE for Eclipse 是基于 Eclipse 打包工程构建的 IDE，计划是将自研的插件等都集成进去，但是目前人力有限更新维护进度不及，推荐基于 Eclipse IDE for Embedded C/C\+\+ Developers 安装 RuyiSDK 插件使用。
> 
> Eclipse IDE for Embedded C/C\+\+ Developers 的安装：可参考 [Eclipse 官方使用说明](https://help.eclipse.org/latest/index.jsp)文档。
> 
> RuyiSDK IDE for Eclispe 的安装：参考[RuyiSDK IDE for Eclipse 下载安装](https://lcnb7l857vsj.feishu.cn/wiki/FfaUw0hL1ia8K6k11tocTUNKnTe)。
> 
> 



## 应用市场安装（推荐）

1. 展开顶部菜单栏的 "Help"，单击 "Eclipse Marketplace\.\.\."，打开 Eclipse Marketplace 窗口。

<img width="910" height="440" alt="image 1" src="https://github.com/user-attachments/assets/9e14851d-489a-4238-b24b-08e44d4bd542" />

2. 在 "Find" 搜索框中输入 "ruyisdk"，点击右侧的 "Go" 按钮进行检索，在搜索结果中找到 "RuyiSDK v0\.1\.6"，单击条目右侧的 "Install" 按钮。

<img width="940" height="838" alt="cb849be464e9bff123374db6fa837d44" src="https://github.com/user-attachments/assets/d6e62db9-a995-4dad-b3be-e2f67241ccc3" />

3. 进入 "Review Licenses" 页面，阅读许可协议，选择 "I accept the terms of the license agreement" ，然后单击 "Finish"。

<img width="936" height="836" alt="15d4b772a42cffb4552c4e8d510818d2" src="https://github.com/user-attachments/assets/391b1a23-8c0b-445e-a99c-5d7bc136c7f2" />

4. 在信任内容确信弹窗中，核对更新站点来源，勾选 "Remember selected authorities"，点击 "Trust Selected"；若弹出 "Always Trust Everything Confirmation" 风险提示，确认来源可信后选择 "Yes, I Accept the Risk"。

<img width="930" height="878" alt="63f3b5c94897b60f3b8e14a7e5604db9" src="https://github.com/user-attachments/assets/4b8b26ba-b655-4265-b4ff-0ed2416e5ab5" />



## 在线安装（推荐）

1. 展开顶部菜单栏的 "Help"，单击 "Install New Software\.\.\." 打开 "Install" 窗口。单击 "Add\.\.\." 按钮打开 "Add Repository" 对话框，填写如下内容后单击 "Add" 按钮：

- Name: `RuyiSDK Updates (GitHub)`

- Location: `https://ruyisdk.github.io/ruyisdk-eclipse-plugins/`


<img width="942" height="780" alt="image" src="https://github.com/user-attachments/assets/9910cd0f-3160-47e2-aecc-e951cca639a5" />


2. 待数据加载完毕后，勾选 "RuyiSDK IDE" ，再单击 "Next \>" 按钮开始安装。

<img width="533" height="398" alt="d7c6d8266d466f751674d9003e3c54b9" src="https://github.com/user-attachments/assets/9c9531c8-bd83-4368-bf3d-b0a21052a123" />


3. 安装过程中会弹出安全确认窗口，会询问是否信任来源未知、没有数字签名的插件内容？插件来自官方文档提供的更新源，可勾选列表前面的方框，然后点击`Trust Selected`继续。

<img width="1006" height="712" alt="be7f94ad9db91c4637c7f03405f04ee9" src="https://github.com/user-attachments/assets/f0c394c0-a841-49ec-a7b0-790bd5f78db8" />


4. 插件安装完成后，IDE 会弹出软件更新提示，询问是否重启以应用更新。此时点击 `Restart Now`立即重启 RuyiSDK IDE，使新安装的插件正常加载并生效。

<img width="436" height="347" alt="d96d0f9a9b82ca6c963c4585b32275e5" src="https://github.com/user-attachments/assets/0c4ab6ee-a8a7-49d6-93bd-19153c7b29b7" />


5. 插件安装完成并重启 RuyiSDK IDE 后，工作台顶部菜单栏将出现`RuyiSDK`选项，代表插件已成功加载。将来可通过顶部菜单栏的 "Help" \- "Check for Updates" 升级插件。



## 离线安装

1. 在网络受限的环境中，可通过预先下载的 zip 包安装插件。从 [GitHub Releases](https://github.com/ruyisdk/ruyisdk-eclipse-plugins/releases/tag/v0.1.6) 下载 `ruyisdk-eclipse-plugins-<版本号>.zip`。这里以 0\.1\.4 版本为例。

<img width="1582" height="720" alt="image 3" src="https://github.com/user-attachments/assets/479413d1-91ef-4ecd-96b9-c27d1a481108" />


2. 展开顶部菜单栏的 "Help"，单击 "Install New Software\.\.\." 打开 "Install" 窗口。单击 "Add\.\.\." 按钮打开 "Add Repository" 对话框，再单击 "Archive\.\.\." 选择刚才下载的 zip 文件，然后单击 "Add" 按钮。


<img width="940" height="774" alt="image 2" src="https://github.com/user-attachments/assets/fc66bc75-402b-4093-97c1-61f614f874e5" />


3. 勾选 "RuyiSDK IDE" 后单击 "Next \>" 按钮开始安装。

<img width="936" height="771" alt="image 4" src="https://github.com/user-attachments/assets/32ac05f1-4a4b-4590-878b-4240c9afd467" />


将来若需要升级插件，请下载最新版本的 zip 包并重复上述步骤。







