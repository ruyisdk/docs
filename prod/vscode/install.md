---
sidebar_position: 2
title: 安装与配置
description: 在 VS Code 与 VSCodium 中安装 RuyiSDK 插件、关联底层 Ruyi 包管理器、配置插件参数与 XDG 目录
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# 安装与配置

RuyiSDK VS Code 插件支持 **VS Code `>= 1.88.0`** 与 **VSCodium**；底层 `ruyi` 官方完整支持 **Linux** `x86_64`、`aarch64` 与 `riscv64`，对 **macOS `arm64`** 提供实验性支持：

- **Linux**：原生支持 `ruyi venv` 虚拟环境、`ruyi device provision` 镜像烧录及匹配当前宿主机架构的软件包；预编译 `qemu-user-riscv-*` 仅提供 `x86_64` 版，`aarch64` 宿主机可使用系统 `qemu-riscv64`，`riscv64` 宿主机直接原生运行。
- **Windows**：启用 WSL 2 并安装 `ms-vscode-remote.remote-wsl`，在 WSL 工作区中使用。
- **macOS**：Apple Silicon `arm64` 可通过 `pip` / `pipx` 实验性同步索引、提取 `source` 源码包及安装 `darwin/aarch64` 包；不支持 `ruyi venv`、`qemu-user-riscv-*` 与 `ruyi device provision`，完整交叉编译与调试请使用 Linux 虚拟机或容器。

## 1. 安装 RuyiSDK 插件

![扩展安装方式](./assets/screenshots/card-02-extensions-install-pair.png)

- **在线安装**：插件已上架 [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=RuyiSDK.ruyisdk-vscode-extension) 与 [Open VSX](https://open-vsx.org/extension/RuyiSDK/ruyisdk-vscode-extension)，扩展 ID 为 `RuyiSDK.ruyisdk-vscode-extension`。在扩展视图搜索 `RuyiSDK` 安装，或执行 `code --install-extension RuyiSDK.ruyisdk-vscode-extension`，VSCodium 将 `code` 换为 `codium`。
- **`.vsix` 离线安装**：从 [GitHub Releases](https://github.com/ruyisdk/ruyisdk-vscode-extension/releases) 或 [Open VSX](https://open-vsx.org/extension/RuyiSDK/ruyisdk-vscode-extension) 下载 `.vsix` 包，在扩展视图选择 **`从 VSIX 安装...`** 或执行 `code --install-extension ./ruyisdk-vscode-extension-<version>.vsix`。

## 2. 安装与关联底层 Ruyi 包管理器

### 1. 安装 Ruyi 包管理器

未检测到 `ruyi` 时，状态栏显示 **`<未找到 Ruyi>`**，点击可选择 **`安装 Ruyi`** 或 **`手动输入路径`**：

- **Linux / WSL 2 推荐方式**：使用官方脚本或单文件二进制，无需 Python 环境：

  ```bash
  # 方式一：官方脚本，按提示输入 y 确认安装，可选生成 ruyi-upgrade 并配置 ISCAS 镜像
  curl --proto '=https' --tlsv1.2 -fL https://ruyisdk.org/install.sh | sh -s -- --install-dir "$HOME/.local/bin"

  # 方式二：单文件二进制；aarch64 / riscv64 主机将 .amd64 改为 .arm64 / .riscv64，保存文件名须为 ruyi
  mkdir -p "$HOME/.local/bin"
  curl -fL https://mirror.iscas.ac.cn/ruyisdk/ruyi/tags/0.52.0/ruyi-0.52.0.amd64 -o "$HOME/.local/bin/ruyi.tmp" &&
    chmod +x "$HOME/.local/bin/ruyi.tmp" && mv -f "$HOME/.local/bin/ruyi.tmp" "$HOME/.local/bin/ruyi"
  "$HOME/.local/bin/ruyi" --version
  ```

  终端直接调用 `ruyi` 请将 `~/.local/bin` 加入 `PATH`；更多方式见 [Ruyi 安装文档](https://ruyisdk.org/docs/Package-Manager/installation/)。
- **插件内安装或手动指定**：**`手动输入路径`** 通过文件选择框指定可执行文件；**`RuyiSDK: 安装 Ruyi`** 通过 `pip` / `pipx` 安装，要求 **`Python >= 3.11`**。

### 2. 检测、切换路径与升级版本

1. **手动检测与路径排查**：执行 **`RuyiSDK: 检测 Ruyi 安装`** 可校验版本；若桌面环境未加载 `~/.bashrc` 或 `~/.zshrc` 中的 `PATH`，可在设置中将 `which ruyi` 路径填入 `ruyi.ruyiPath`。
2. **管理与切换路径**：点击状态栏 **`Ruyi <版本号>`** 或执行 **`RuyiSDK: 管理已安装的 Ruyi`** 可切换检测到的路径或手动指定可执行文件；清空配置项 `ruyi.ruyiPath` 即恢复自动检测。
3. **升级版本**：**`RuyiSDK: 更新 Ruyi`** 仅支持 `pip` / `pipx` 安装方式且要求 `Python >= 3.11`；单文件二进制用户请下载新版替换 `~/.local/bin/ruyi`，或运行 `~/.local/bin/ruyi-upgrade`。

## 3. 入门引导与插件设置

执行 **`RuyiSDK: 显示首页`** 并点击 **`打开入门引导`**，即可启动 **`开始使用 RuyiSDK`** 6 步交互式入门引导。

在设置中搜索 `@ext:RuyiSDK.ruyisdk-vscode-extension` 可配置以下 4 项参数：

![入门引导与插件设置](./assets/screenshots/card-03-walkthrough-and-settings.png)

| 配置项键名 | 界面显示名称 | 类型与默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **`ruyi.checkForUpdates`** | `Ruyi: Check For Updates` | `boolean`，默认 `true` | 执行检测时自动检查 `ruyi` 是否有可用更新 |
| **`ruyi.ruyiPath`** | `Ruyi: Ruyi Path` | `string`，默认 `""` | 自定义 `ruyi` 绝对路径；留空自动检测 |
| **`ruyi.quietRuyiPath`** | `Ruyi: Quiet Ruyi Path` | `boolean`，默认 `false` | 设为 `true` 后，启动检测到 `ruyi` 时不再弹出提示消息 |
| **`ruyi.telemetry`** | `Ruyi: Telemetry` | `boolean`，默认未设置 | 控制遥测开关；也可执行 **`RuyiSDK: 配置遥测设置`** 修改 |

若需保留 `config.toml` 中的 `mode = "local"` 本地遥测模式，请勿设置 `ruyi.telemetry`，也不要在导出 `RUYI_TELEMETRY_OPTOUT=1` 时将其设为 `true`。

## 4. XDG 数据目录与索引镜像

`ruyi` 按 XDG 环境变量或平台用户目录存放文件，下表为 Linux 默认路径，macOS 默认对应 `~/Library/Preferences/ruyi/`、`~/Library/Caches/ruyi/` 及 `~/Library/Application Support/ruyi/`：

| 目录类型 | XDG 环境变量 | Linux 默认路径 | 存放内容说明 |
| :--- | :--- | :--- | :--- |
| **配置目录** | `$XDG_CONFIG_HOME/ruyi` | `~/.config/ruyi/` | `config.toml`，记录索引源、叠加仓库、预发布开关与遥测模式 |
| **缓存目录** | `$XDG_CACHE_HOME/ruyi` | `~/.cache/ruyi/` | 索引库 `repos/ruyisdk/` 与 `repos/<repo-id>/`、下载归档 `distfiles/` 及运行缓存 `progcache/` |
| **数据目录** | `$XDG_DATA_HOME/ruyi` | `~/.local/share/ruyi/` | 已安装的二进制工具链与模拟器 `binaries/<host-arch>/` 及板卡镜像 `blobs/` |
| **状态目录** | `$XDG_STATE_HOME/ruyi` | `~/.local/state/ruyi/` | 新闻已读记录 `news.read.txt`、安装记录 `ruyipkg/installs.json` 与遥测状态 `telemetry/` |

国内索引镜像配置、仓库管理与缓存清理请见 **[管理软件包](./packages.md)**。

:::tip 下一步
前往 **[管理软件包](./packages.md)**，检索并安装 RISC-V 交叉工具链与 QEMU 模拟器。
:::
