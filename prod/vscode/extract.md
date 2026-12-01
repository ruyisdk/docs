---
sidebar_position: 6
title: 提取源码包
description: 使用 RuyiSDK VS Code 插件将软件源中的示例工程与开发板 SDK 源码模板一键提取到工作区目录
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# 提取源码包

RuyiSDK 软件源 **`source`** 分类提供 `coremark`、`ruyisdk-demo` 与 `milkv-duo-examples` 等源码模板，可在资源管理器右键目标目录选择 **`提取 RuyiSDK 包`** 或执行命令 **`RuyiSDK: 提取 RuyiSDK 包`** 提取至本地工作区。

![提取源码包演示](./assets/animations/10-extract-package-flow.webp)

## 三步提取源码包

![源码包解压目录结构](./assets/screenshots/card-09-extract-workspace-anatomy.png)

| 步骤 | 界面操作 | 行为说明 |
| :--- | :--- | :--- |
| **1. 触发命令** | 右键 **`提取 RuyiSDK 包`** 或执行 **`RuyiSDK: 提取 RuyiSDK 包`** | 列出已启用源中 `source` 分类正式版包，跳过 `prerelease` |
| **2. 选择版本** | 在 **`选择要解压的软件包版本`** 中筛选并点击目标项 | 按 **`<包名> (<版本号>)`** 展示，如 `coremark (1.0.1)` |
| **3. 选择目录** | `<包名>-<版本号>` 不存在时打开 **`选择解压文件夹`**；已存在同名目录则直接解压入内 | **`解压到当前文件夹：<目标目录>`** 平铺至基准目录；**`解压到新子文件夹：<目标目录>/<包名>-<版本号>`** 自动建子目录；**`手动选择...`** 平铺至所选目录 |

插件底层调用 `ruyi extract -d <目标目录> --extract-without-subdir '<包名>(<版本号>)'` 平铺解压；终端省略 `--extract-without-subdir` 时自动新建 `<包名>-<版本号>` 子目录。解压后请先阅读目录内的 `README.md`。

## 常见源码模板编译要点

| 源码模板 | 工具链与结构 | 交叉编译命令与注意事项 |
| :--- | :--- | :--- |
| **`milkv-duo-examples`** | 须配 **`gnu-milkv-milkv-duo-musl-bin`**；`Makefile` 在各子目录 | **勿执行 `source envsetup.sh`**，它会交互阻塞、缺少 `host-tools` 目录时克隆外部仓库并改写 `TOOLCHAIN_PREFIX` 与 `CC`。在 `hello-world/`、`mailbox-test/` 等一级子目录将变量写在 `make` 前以保留 `LDFLAGS += -lwiringx`；在 `i2c/*`、`spi/*` 二级目录将 `../` 改为 `../../`：<br/>`TOOLCHAIN_PREFIX=riscv64-unknown-linux-musl- CFLAGS="-O3 -DNDEBUG -I../include/system" LDFLAGS="-L../libs/system/musl_riscv64" make` |
| **`coremark`** | Linux GNU 开箱即用；裸机 `*-elf` 需先移植端口目录 | Linux 用户态执行 `make PORT_DIR=linux64 CC=riscv64-unknown-linux-gnu-gcc compile`，静态链接加 `XCFLAGS="-static"`，默认输出 **`./coremark.exe`**，不要加 `SEPARATE_COMPILE=1`，否则触发 `linux64/core_portme.mak` 硬编码的 `LD = gcc` 报错；`simple/` 与 `barebones/` 仅为移植模板，`simple` 默认依赖宿主库 `clock()` / `printf` 且将 `ee_ptr_int` 设为 32 位整型，裸机 `*-elf` 须先适配 64 位 `uintptr_t`、硬件计时器 `mcycle` / `mtime`、串口输出与链接脚本 |
| **`ruyisdk-demo`** | 含 `riscv64-unknown-linux-gnu-gcc` 的工具链如 **`gnu-upstream`**；`Makefile` 位于 `rvv-autovec/` | `rvv-autovec/Makefile` 硬编码 `riscv64-unknown-linux-gnu-gcc`，进入 `rvv-autovec/` 执行 `make` 生成 `test.gcv.s` 与 `test.gc.s`；使用 `gnu-plct` 或 `gnu-ruyisdk` 等其他前缀时，先修改 `Makefile` 中两处编译器命令 |

## 常见问题排查

- **无法获取包列表或未找到源码包**：通过 `ruyi repo list` 或 **`RuyiSDK: 管理仓库`** 确认已启用包含 `source` 包的 `ruyisdk` 等仓库，再执行 **`RuyiSDK: 更新包管理器索引`** 或 `ruyi update`。
- **同名路径冲突或文件覆盖**：基准目录下存在与 `<包名>-<版本号>` 同名的普通文件时先改名或换目录；平铺解压会覆盖同名 `README.md` 或 `Makefile`，需保留原文件请选 **`解压到新子文件夹`**。

:::tip 下一步

- **[管理虚拟环境](./venv.md)**：创建并激活交叉编译虚拟环境；
- **[构建工程](./build.md)**：配置 `.ruyi-build-rules.json` 一键构建子目录或带参工程；
- **[开发板示例文档](./board-docs.md)**：查阅开发板规格与实操指南。

:::
