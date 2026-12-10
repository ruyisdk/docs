---
title: 下载安装
sidebar_position: 6
---

# RuyiSDK IDE for Eclipse 下载安装

## 下载

下载 RuyiSDK IDE 时，需要根据当前电脑的系统架构选择对应的`.tar.gz`压缩包。目前 IDE 支持`x86_64`、`aarch64`和`riscv64`三种架构，不同架构的安装包不能混用。

下载完成后，将压缩包解压到纯英文路径下，路径中尽量不要包含中文、空格或特殊符号，以免后续启动或加载插件时出现异常。IDE 已内置 JRE，无需提前安装或单独配置 Java 环境，解压后即可启动使用。(点击[官方下载地址](https://fast-mirror.isrc.ac.cn/ruyisdk/ide/0.0.3/)即可下载）

## 启动

### 一、直接启动

1. 将`.tar.gz`压缩包压缩，在释放出的 ruyisdk 文件夹中双击`ruyisdk`以启动 IDE。

![image](./assets/download-01.PNG)

2. 选择一个文件夹作为 IDE 的工作空间 (Workspace)。如果是首次使用，您可以选择一个新文件夹；如果您要继续之前的开发，请填入已存在的工作空间的路径。

![image](./assets/download-02.PNG)

3. 完成工作空间的选择后，单击 Launch 按钮就可以进入 IDE 了。

![image](./assets/download-04.png)

### 二、在 Ubuntu 环境下通过终端启用

1. 也可在 Ubuntu 环境下启动 IDE 。

![image](./assets/download-03.png)

2. 解压完成后，打开终端并进入`ruyisdk`文件夹，执行 `./ruyisdk`启动 IDE，如图所示。通过终端启动可以直接查看运行输出。如果启动失败，也能根据终端中的报错信息进行排查

![image](./assets/download-05.png)
