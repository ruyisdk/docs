---
sidebar_position: 5
title: 构建工程
description: 使用 RuyiSDK VS Code 插件一键构建 CMake、Makefile 与单文件 C 项目，查看 RuyiSDK Build 编译日志及配置 .ruyi-build-rules.json 自定义构建规则
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# 构建工程

RuyiSDK VS Code 插件按工作区根目录特征文件自动识别构建系统，日志输出至 **`RuyiSDK Build`**；未激活虚拟环境时直接在宿主 `PATH` 下执行本机或自定义命令。

## 一键触发构建与查看日志

点击底部状态栏 **`构建`**、标签页右上角 **`构建项目`** 图标或执行 **`RuyiSDK: 构建项目`** 触发构建。构建日志输出至 **`输出 -> RuyiSDK Build`**，成功时末尾输出 **`=== Build succeeded ===`** 并弹出构建成功通知，失败则弹窗并保留完整日志。

![项目构建与日志](./assets/screenshots/card-08-build-triggers-and-output.png)

## 默认构建识别规则

未配置 `.ruyi-build-rules.json` 时，插件按优先级从高到低匹配以下内置规则：

| 构建规则 | 根目录特征文件 | 优先级 | 执行行为 |
| :--- | :--- | :---: | :--- |
| **`CMake`** | `CMakeLists.txt` | `10` | 激活环境时传入 `./${RUYI_VENV_PROMPT}/toolchain.cmake` 与安装前缀 `sysroot.riscv64-unknown-linux-gnu` 配置 `build/`，再执行 `cmake --build build`；未激活时执行本地 CMake 构建 |
| **`GNU Make`** | `Makefile` / `GNUmakefile` / `makefile` | `5` | 在当前环境 `PATH` 下执行 `make` |
| **`GCC (C)`** | `*.c` | `1` | 调用 `${RUYI_VENV_PROMPT}/bin/*-gcc` 或本机 `gcc` 编译根目录单文件 `*.c` |

:::warning 内置构建规则使用边界

1. **`Makefile` 编译器声明**：`GNU Make` 仅将虚拟环境 `bin/` 置于 `PATH` 首位，须在 `Makefile` 中显式指定 `riscv64-unknown-linux-gnu-gcc` 等交叉编译器，而非默认 `cc` / `gcc`。
2. **虚拟环境路径与三元组约束**：内置 `CMake` 与 `GCC (C)` 按相对根目录的 `./${RUYI_VENV_PROMPT}/...` 寻址，且内置 `CMake` 固定 `riscv64-unknown-linux-gnu` 安装前缀；非根目录、路径含空格、`-n` 改名或 `musl` / `plct` 等三元组环境，请在自定义规则设 `useShell: true` 并改用 `"$RUYI_VENV/toolchain.cmake"` 与 `"$RUYI_VENV/sysroot"`。
3. **`GCC (C)` 单文件约束**：仅适用单文件 `.c` 程序且虚拟环境内仅含单一 `*-gcc`。

:::

## 自定义构建规则

:::important 自定义规则完全替换说明
在工作区根目录创建合法 JSON 的 **`.ruyi-build-rules.json`** 会**完全替换**全部内置规则；JSON 语法有误时回退内置规则。
:::

```json
{
  "version": "1",
  "description": "Custom RISC-V cross-compilation build rules",
  "rules": [
    {
      "id": "hello-riscv-custom-make",
      "name": "Hello RISC-V custom Make",
      "priority": 100,
      "indicators": ["Makefile", "GNUmakefile", "makefile"],
      "steps": [
        {
          "name": "Build hello-riscv",
          "command": "make",
          "args": ["clean", "all"],
          "workdir": ".",
          "useShell": false
        }
      ]
    }
  ]
}
```

### 规则字段速查

| 字段 | 类型与必填 | 说明 |
| :--- | :--- | :--- |
| **`version`** | `string`，必填 | 固定填 `"1"`；同级可选填 `description` |
| **`rules`** | `array`，必填 | 规则列表；**存在多条相同最高优先级的匹配规则时，直接按数组顺序执行首条匹配规则** |
| **`id`** / **`name`** / **`priority`** | `string` / `string` / `number`，必填 | 唯一标识、日志首行显示名及数值优先级，越大越优先；自定义规则请使用项目专属 `id`，避免复用内置 ID `cmake`、`cmake-local`、`c-gcc`、`c-gcc-local` |
| **`indicators`** | `string[]`，**必填** | 匹配根目录精确文件名；仅用 `indicatorGlobs` 时也须保留 `[]`，省略会报错中断 |
| **`indicatorGlobs`** | `string[]`，可选 | 匹配根目录的通配符列表，如 `["*.c"]` |
| **`steps`** | `array`，必填 | 按顺序执行的步骤数组，非零退出码即中止构建 |
| **`steps[].command`** | `string`，必填 | 可执行命令名称 |
| **`steps[].args`** | `string[]`，**必填** | 参数数组；无参数也须写 `[]`，省略会报错中断 |
| **`steps[].name`** / **`workdir`** / **`useShell`** | `string` / `string` / `boolean`，可选 | 步骤标题、已存在的工作子目录与 Shell 开关；`useShell: true` 下可使用 `$RUYI_VENV`、`$RUYI_VENV_PROMPT`、`${RUYI_VENV_PROMPT}`、`$PATH` 与通配符 |

## 常见问题排查

- **未匹配规则或命令启动失败**：确认根目录存在对应特征文件且 `.ruyi-build-rules.json` 格式有效；自定义步骤中的 `workdir` 目录须在执行前已存在，所需工具位于 `PATH` 中。
- **产物仍是宿主机架构**：确认已激活虚拟环境；CMake 工程切换工具链后请先删除 `build/` 目录再重建。

:::tip 下一步

- **[提取源码包](./extract.md)**：获取软件源中的 RISC-V 示例源码与工程模板；
- **[开发流程示例](./tutorial.md)**：体验编译、QEMU 运行与 GDB 调试闭环。

:::
