---
sidebar_position: 4
title: 管理虚拟环境
description: 使用 RuyiSDK VS Code 插件创建、激活、停用与删除 RISC-V 交叉编译虚拟环境，详解 7 步向导配置与目录结构
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# 管理虚拟环境

Ruyi 虚拟环境 `venv` 将 `Profile`、交叉工具链、模拟器、`Sysroot` 及 CMake / Meson 配置封装在项目独立目录，无需修改全局环境变量即可切换芯片与工具链。通过 **`RuyiSDK 虚拟环境`** 视图可创建、检测、激活、停用与删除。

## 创建虚拟环境

![创建虚拟环境向导演示](./assets/animations/04-venv-7step-carousel.webp)

点击 **`RuyiSDK 虚拟环境`** 视图标题栏 **`+`** 或执行 **`RuyiSDK: 创建新的虚拟环境`** 启动 7 步向导。勾选未安装的正式版包时点击右下角 **`安装`** 即可自动下载；选用 `预览版` 预发布包需先执行 `ruyi config set packages.prereleases true`。

| 步骤 | 向导步骤名称 | 配置说明与约束 | 推荐选择 |
| :--- | :--- | :--- | :--- |
| **第 1 步** | **`为新虚拟环境选择一个配置文件`** | 单选目标平台配置，自动过滤第 2 步可选工具链 | 通用 Linux 选 **`generic`**；板卡选 `milkv-duo`、`sipeed-lpi4a` 等 |
| **第 2 步** | **`为新虚拟环境选择一个或多个工具链`** | 多选目标三元组互异的工具链后点 **`确定`**，同三元组工具链不可同选 | **`gnu-upstream`** 或 **`gnu-plct`** 最新正式版 |
| **第 3 步** | **`是否在新建的虚拟环境中包含模拟器？`** | 选 **`是`** 继续绑定模拟器，选 **`否`** 跳过第 4 步 | 本地运行或 GDB 调试选 **`是`** |
| **第 4 步** | **选择模拟器** | 仅匹配目标架构的 `qemu-user-*` 生成 `bin/ruyi-qemu`，预编译包仅含 `Linux x86_64` 版；`qemu-system-*` 与 `box64-upstream` 不生成 | `generic` / `milkv-duo` 选 **`qemu-user-riscv-upstream`**；**`sipeed-lpi4a` 注入 `QEMU_CPU=c910v`，须选 `qemu-user-riscv-xthead`** |
| **第 5 步** | **`新建虚拟环境的路径`** | 默认 `./ruyi-venv-<profile>` | **`./.ruyi-venv`** |
| **第 6 步** | **`是否在新建的虚拟环境中包含 sysroot？`** | LLVM 工具链与裸机 GNU 工具链无内置 `sysroot` | Linux GNU 选 **`默认`**；裸机选 **`已禁用`**；无内置 `sysroot` 开发 Linux 应用选 **`选择一个软件包`** 或本地目录导入 |
| **第 7 步** | **附加命令包说明符** | 可循环输入多个已安装命令包，如 `board-util/wlink` | 回车可继续添加，留空按 `Enter` 或按 `ESC` 完成创建 |

等价 CLI 命令为 `ruyi venv -t <toolchain> [-e <emulator>] <profile> ./.ruyi-venv`：

```bash
ruyi venv -t gnu-upstream -e qemu-user-riscv-upstream --with-sysroot generic ./.ruyi-venv
```

## 激活、验证、停用与删除

- **激活**：点击侧边栏环境右侧对勾，状态栏标记为 **`.ruyi-venv`** 并向 **`Ruyi Venv Terminal`** 发送 `source "<环境路径>/bin/ruyi-activate"` 注入 `PATH` 与 `RUYI_VENV`，供[构建工程](./build.md)自动加载；此前已打开的普通终端需改用 **`Ruyi Venv Terminal`** 或手动 `source`。
- **验证与手动构建**：在 **`Ruyi Venv Terminal`** 中核验工具路径后，**手动运行 `cmake` 或 `meson` 仍须显式传入交叉配置文件**：

```bash
command -v riscv64-unknown-linux-gnu-gcc riscv64-unknown-linux-gnu-gdb ruyi-qemu
cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE="$RUYI_VENV/toolchain.cmake" && cmake --build build
meson setup build-meson --cross-file="$RUYI_VENV/meson-cross.ini" && meson compile -C build-meson
```

- **停用**：点击状态栏 **`.ruyi-venv`**、侧边栏叉号图标，或执行 **`RuyiSDK: 停用虚拟环境`** 即可停用；关闭 **`Ruyi Venv Terminal`** 也会自动停用。
- **删除**：已激活环境须先停用；悬停侧边栏环境行，点击右侧垃圾桶图标 **`删除虚拟环境`** 并确认 **`删除`**，即移除该环境目录且不影响全局已安装包。终端执行 `rm -rf "<环境路径>"` 后可运行 **`RuyiSDK: 检测虚拟环境`** 刷新。

![虚拟环境状态与目录结构](./assets/screenshots/card-07-venv-lifecycle-and-tree.png)

## 核心概念与 sysroot 策略

| 概念 | 作用与兼容性说明 |
| :--- | :--- |
| **`toolchain`** | **Linux GNU** 含内置 `sysroot` 与 `gdb`；**裸机 GNU** 含 `gdb` 但无内置 `sysroot`；**LLVM** 无内置 `sysroot` 且无 `gdb` |
| **`profile`** | 预定义芯片的 `-march`、`-mabi`、`-mcpu` 参数与微调项，调用编译器包装器时自动注入 |
| **`venv`** | 通过编译器包装器及 `toolchain.cmake`、`meson-cross.ini` 隔离交叉编译工具链、头文件库与模拟器 |
| **`sysroot`** | 目标系统的 `/usr/include` 头文件与 `/lib`、`/usr/lib` 标准库目录树 |
| **`emulator`** | 生成 `bin/ruyi-qemu` 并自动配置目标 CPU 与 `sysroot` 动态库路径 |

第 6 步提供的 6 种 `sysroot` 选项如下：

| 选项 | CLI 参数 | 适用场景 |
| :--- | :--- | :--- |
| **`已禁用`** | `--without-sysroot` | 不生成 `sysroot`，适用于裸机工程 |
| **`默认`** | `--with-sysroot` | 使用工具链内置 `sysroot`，仅适用于 Linux GNU 工具链 |
| **`选择一个软件包`** | `--with-sysroot --copy-sysroot-from-pkg <pkg>` | 从已安装的 Linux GNU 包复制 `sysroot`，不会自动下载，同步配置 GCC CRT 与 `libgcc` 路径 |
| **`从目录复制`** | `--with-sysroot --copy-sysroot-from-dir <dir>` | 从本地目录完整复制 `sysroot`，需自行确保目录完整且目标三元组与 ABI 兼容 |
| **`从目录创建符号链接`** | `--with-sysroot --symlink-sysroot-from-dir <dir>` | 以软链接引用本地 `sysroot` 目录节省空间，完整性与兼容性要求同上 |
| **`从目录投射`** | `--with-sysroot --project-sysroot-from-rootfs <dir>` | 从本地 `rootfs` 投射头文件与库，完整性与兼容性要求同上 |

## 虚拟环境目录结构

| 目录 / 文件 | 作用说明 |
| :--- | :--- |
| `bin/ruyi-activate[.fish]` | Bash / Zsh 与 Fish 激活脚本；`source` 后导出 `RUYI_VENV`、`PATH` 与 `RUYI_VENV_PROMPT` |
| `bin/<triple>-*` | 工具链包装器；纯 LLVM 还会生成 `clang` 及兼容软链接且不含 `gdb`，自动注入 `Profile` 参数与 `--sysroot` |
| `bin/ruyi-qemu` | QEMU 用户态包装器，自动注入 `QEMU_LD_PREFIX` 与 `QEMU_CPU` |
| `toolchain.cmake`、`meson-cross.ini` | 指向主目标 `toolchain.<triple>.cmake` 与 `meson-cross.<triple>.ini` 的软链接 |
| `sysroot/`、`sysroot.<triple>/` | 目标头文件与库目录，选 `已禁用` 时不生成；`sysroot` 指向主目标 `sysroot.<triple>/` |
| `ruyi-venv.toml`、`binfmt.conf` | 元数据配置，以及绑定模拟器时生成的 `systemd-binfmt` 规则文件 |

## 常见问题排查

- **新建环境未显示在侧边栏**：插件按 `{*,*/*}/bin/ruyi-activate` 扫描工作区根目录及一级子目录，更深路径或工作区外环境不会自动列出；虚拟环境内嵌绝对路径而不可直接移动，请删除后在 `./.ruyi-venv` 重建，命令行创建后执行 **`RuyiSDK: 检测虚拟环境`** 刷新。

:::tip 下一步

- **[构建工程](./build.md)**：点击状态栏 **`构建`** 一键编译项目；
- **[提取源码包](./extract.md)**：将软件源中的示例模板解压至工作区。

:::
