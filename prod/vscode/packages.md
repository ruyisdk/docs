---
sidebar_position: 3
title: 管理软件包
description: 在 RuyiSDK VS Code 插件中按分类浏览、搜索、安装与卸载工具链和模拟器，配置国内索引镜像、管理叠加仓库与清理缓存
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# 管理软件包

左侧 **`RuyiSDK 软件包`** 视图支持按分类检索、安装与卸载工具链、模拟器及开发板镜像；终端查看全部索引可执行 `ruyi list --all`。

![软件包搜索、安装流程与卸载入口演示](./assets/animations/03-packages-search-and-install.webp)

## 1. 软件包分类与版本标签

视图按分类展示各软件包与版本，标题栏提供搜索、更新索引与维护菜单：

![软件包分类与维护菜单](./assets/screenshots/card-04-packages-tree-and-menu.png)

### 1. 侧边栏软件包分类与源码包边界

侧边栏展示 6 类二进制包，源码模板 `source` 通过资源管理器右键菜单提取：

- **`toolchain`**：交叉工具链，安装后在[管理虚拟环境](./venv.md)中绑定，分为三类：
  1. **Linux 工具链**：如 `gnu-upstream`、`gnu-plct`、`gnu-ruyisdk`、`gnu-milkv-milkv-duo-musl-bin`，含内置 `sysroot` 与 `gdb`；
  2. **裸机 GNU 工具链**：如 `gnu-milkv-milkv-duo-elf-bin`、`gnu-plct-rv64ilp32-elf`、`gnu-wch-mrs-toolchain-gcc8-bin`、`gnu-wch-mrs-toolchain-gcc12-bin`，含 `gdb` 但无内置 `sysroot`；
  3. **LLVM 工具链**：如 `llvm-upstream`、`llvm-plct`、`xscc`，无内置 `sysroot` 与 `gdb`。
- **`emulator`**：指令集模拟器，分为三类：
  1. **QEMU Linux 用户态模拟器**：如 `qemu-user-riscv-upstream`、`qemu-user-riscv-xthead`；
  2. **QEMU 系统态模拟器**：如 `qemu-system-riscv-upstream`，用于完整系统仿真；
  3. **`box64-upstream`**：供 Linux `aarch64` 与 `riscv64` 宿主机运行 `x86_64` 程序。
- **`board-image`**：开发板系统镜像、U-Boot 与固件，配合 `ruyi device provision` 烧录。
- **`analyzer`**：性能剖析与插桩工具，如 `dynamorio-riscv`。
- **`extra`**：扩展应用包，如 `wps-office`。
- **`board-util`**：开发板调试与刷写工具，如沁恒 WCH RISC-V MCU 刷写工具 `wlink`。
- **`source` 源码模板**：如 `coremark`、`milkv-duo-examples`、`ruyisdk-demo`，请在资源管理器右键目录选择 **`提取 RuyiSDK 包`** 解压，详见[提取源码包](./extract.md)。

### 2. 版本标签与复制包 ID

- **`最新版`**：推荐安装的最新稳定版；`-ruyi.*` 为官方打包修订后缀，同属正式稳定版。
- **`预览版` / `最新预览版`**：展示 `alpha`、`beta`、`pre`、`rc` 预发布条目；安装前须先开启预发布通道：`ruyi config set packages.prereleases true`。
- **`不适用`**：当前宿主机架构无可用二进制归档；可运行 `ruyi list --name-contains <包名> --verbose` 核对支持架构，详见 [Ruyi 软件包说明](https://ruyisdk.org/docs/Package-Manager/packages/)。
- **右键 `复制包 ID`**：复制规范标识符，在 Shell 中安装或卸载须加单引号，如 `ruyi install 'emulator/qemu-user-riscv-upstream(11.0.0-ruyi.20260421)'` 或 `ruyi uninstall '<pkg-name>(==<version>)'`。

## 2. 搜索、安装与卸载软件包

![安装前后状态对比](./assets/screenshots/card-05-packages-install-state-diff.png)

- **搜索与恢复**：执行 **`RuyiSDK: 搜索包`** 输入关键字按 `Enter` 过滤列表，执行 **`RuyiSDK: 清除包搜索`** 恢复完整视图。
- **安装软件包**：点击版本右侧下载图标并确认 **`安装`**；工具链与模拟器可在[管理虚拟环境](./venv.md)中启用，终端可执行 `ruyi list --name-contains gnu-upstream` 查看安装状态 `(installed)`。
- **卸载软件包**：卸载前请先核查工作区虚拟环境的 `ruyi-venv.toml` 是否绑定该版本，随后点击右侧回收站图标并确认 **`是，卸载`**。

## 3. 索引同步、国内镜像与仓库管理

### 1. 索引同步与国内镜像规则

- **更新索引**：点击刷新图标或执行 **`RuyiSDK: 更新包管理器索引`** 同步包索引，等价于 `ruyi update`。
- **下载归档 `distfiles` 镜像边界**：`emulator`、多数工具链，以及 `RevyOS`、`openEuler`、`openKylin` 和带 `-ruyi.*` 后缀的 Milk-V 重打包镜像默认走 ISCAS 等国内镜像；`gnu-wch-mrs-toolchain-*`、`xscc`、上游 `最新版` Milk-V 镜像与 `bianbu-*`、`armbian-*` 直连上游，`wps-office` 需手动放入 `~/.cache/ruyi/distfiles/`。
- **切换默认索引仓镜像**：首次拉取 GitHub 索引受阻时，清理残留索引并切换至 ISCAS 镜像：

  ```bash
  ruyi self clean --repo
  ruyi config set repo.remote https://mirror.iscas.ac.cn/git/ruyisdk/packages-index.git
  ruyi update
  ```

  完成后执行 **`RuyiSDK: 重新加载软件包树界面`**；`ruyi config unset repo.remote` 恢复默认源。
- **勿将官方镜像添为自定义仓库**：`ruyisdk` 为保留 ID，以别名添加官方镜像 URL 会触发身份不匹配警告，且原主仓仍会请求 GitHub；切换默认源请使用上述 `repo.remote`。

### 2. 管理叠加仓库

执行 **`RuyiSDK: 管理仓库`** 维护第三方或团队叠加仓库，支持添加、启用/禁用、设置优先级与移除；优先级数值越大越优先，**`移除`** 仅删除配置而保留本地缓存。

## 4. 清理 Ruyi 资源

执行 **`RuyiSDK: 清理 Ruyi 资源`** 打开多选面板；终端运行 `ruyi self clean` 须附带参数或 `--all`，XDG 目录路径见[安装与配置](./install.md)：

| 清理项 | 对应目录与影响 |
| :--- | :--- |
| **`已下载的发行文件`** | `--distfiles`，默认勾选；清理 `~/.cache/ruyi/distfiles/` 压缩包，不影响已安装工具链 |
| **`Ruyi 程序缓存`** | `--progcache`，默认勾选；清理 `~/.cache/ruyi/progcache/` 运行缓存 |
| **`遥测数据`** | `--telemetry`，默认勾选；清理 `~/.local/state/ruyi/telemetry/` 本地遥测记录 |
| **`已安装的软件包`** | `--installed-pkgs`，默认不勾选且需二次确认；删除 `~/.local/share/ruyi/` 全部已安装包与安装记录 |
| **`新闻阅读状态`** | `--news-read-status`，默认不勾选且需二次确认；删除 `~/.local/state/ruyi/news.read.txt`，重置全部新闻为未读 |
| **`存储库数据库`** | `--repo`，默认不勾选且需二次确认；清理默认主仓库缓存，不删除外部 `repo.local` 与叠加仓，清理后可执行 **`RuyiSDK: 重新加载软件包树界面`** 或 `ruyi update` |

:::tip 下一步
前往 **[管理虚拟环境](./venv.md)**，通过 7 步向导创建并激活 RISC-V 交叉编译虚拟环境。
:::
