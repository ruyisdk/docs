---
sidebar_position: 9
title: 开发流程示例
description: 使用 RuyiSDK 插件完成 RISC-V 虚拟环境激活、交叉编译、QEMU 运行与 GDB 断点调试
---

<!-- markdownlint-configure-file {"MD025": {"front_matter_title": ""}} -->

# 开发流程示例

本文以本地 RISC-V C 项目 `hello.c -> hello-riscv` 为例，演示创建虚拟环境、交叉编译、ELF64 校验、QEMU 运行与 GDB 断点调试。开始前请先完成 [安装与配置](./install.md)，并新建空白本地文件夹 `riscv-quickstart`。

## 步骤一：准备软件包并激活 `.ruyi-venv`

示例选用工具链 **`gnu-upstream`**，前缀为 `riscv64-unknown-linux-gnu-*`；改用 `gnu-plct` 时替换为 `riscv64-plct-linux-gnu-*`。

1. **安装软件包**：在 **`RuyiSDK 软件包`** 视图安装 `gnu-upstream`；`x86_64` 宿主机同步安装 `qemu-user-riscv-upstream`，`aarch64` 使用系统 `qemu-user`，`riscv64` 远程调试安装系统 `gdbserver`。
2. **创建 `.ruyi-venv`**：在 **`RuyiSDK 虚拟环境`** 视图点击 **`+`** 或执行 **`RuyiSDK: 创建新的虚拟环境`**，按 7 步向导完成：
   - `1. 配置档`：`generic`
   - `2. 工具链`：勾选 `gnu-upstream` 最新版并点击 **`确定`**
   - `3. 包含模拟器`：`x86_64` 选 **`是`**；`aarch64` 与 `riscv64` 选 **`否`**
   - `4. 选择模拟器`：`x86_64` 选 `qemu-user-riscv-upstream` 最新版
   - `5. 环境路径`：输入 `./.ruyi-venv` 按 `Enter`
   - `6. sysroot`：**`默认`**
   - `7. 附加命令包`：直接按 `Enter` 跳过
3. **激活并验证**：点击 `.ruyi-venv` 右侧对勾图标激活环境，在 **`Ruyi Venv Terminal`** 中执行：

   ```bash
   command -v riscv64-unknown-linux-gnu-gcc riscv64-unknown-linux-gnu-gdb
   ruyi-qemu --version          # aarch64：qemu-riscv64 --version；riscv64 远程调试：command -v gdbserver
   ```

## 步骤二：编写 `hello.c` 与 `Makefile`

在工作区根目录新建 `hello.c` 与 `Makefile`；提取现成模板见 [提取源码包](./extract.md)。

### 1. 新建 `hello.c`

```c
#include <stdio.h>
static int add(int a, int b) { int result = a + b; return result; }
int main(void) { int value = add(20, 22); printf("Hello RISC-V, value=%d\n", value); return value == 42 ? 0 : 1; }
```

### 2. 新建 `Makefile`

<!-- markdownlint-disable MD010 -->

```makefile
CC := riscv64-unknown-linux-gnu-gcc
CFLAGS := -g -O0 -Wall -Wextra
LDFLAGS := -static
TARGET := hello-riscv
SRC := hello.c

.PHONY: all clean

all: $(TARGET)

$(TARGET): $(SRC)
	$(CC) $(CFLAGS) $< -o $@ $(LDFLAGS)

clean:
	rm -f $(TARGET)
```

<!-- markdownlint-enable MD010 -->

## 步骤三：一键编译、ELF64 校验与模拟运行

### 1. 触发一键构建

点击底部状态栏 **`构建`** 或执行 **`RuyiSDK: 构建项目`**，内置 `GNU Make` 规则会调用 `make` 编译生成 `./hello-riscv`；自定义规则见 [构建工程](./build.md)。

### 2. 校验 ELF64 架构与调试段

```bash
file ./hello-riscv
riscv64-unknown-linux-gnu-readelf -h ./hello-riscv | grep -E "Class:|Machine:|Flags:"
riscv64-unknown-linux-gnu-readelf -S ./hello-riscv | grep -E "debug_info|debug_line"
```

预期关键输出：

```text
./hello-riscv: ELF 64-bit LSB executable, UCB RISC-V, RVC, double-float ABI, version 1 (GNU/Linux), statically linked, with debug_info, not stripped
  Class:                             ELF64
  Machine:                           RISC-V
  [24] .debug_info       PROGBITS
  [25] .debug_line       PROGBITS
```

### 3. 运行程序

```bash
ruyi-qemu ./hello-riscv
# aarch64：qemu-riscv64 -L ./.ruyi-venv/sysroot ./hello-riscv
# riscv64：./hello-riscv
```

预期输出：

```text
Hello RISC-V, value=42
```

![编译验证与运行输出](./assets/screenshots/card-12-tutorial-compile-verify-run.png)

## 步骤四：QEMU gdbstub 与 GDB 远程断点调试

1. **启动调试监听**：终端 1 在 `1234` 端口启动待调程序：

   ```bash
   ruyi-qemu -g 1234 ./hello-riscv
   # aarch64：qemu-riscv64 -L ./.ruyi-venv/sysroot -g 1234 ./hello-riscv
   # riscv64：gdbserver :1234 ./hello-riscv
   ```

2. **连接 GDB 调试**：终端 2 在 `.ruyi-venv` 环境下运行 `riscv64-unknown-linux-gnu-gdb -q ./hello-riscv`，依次输入：

   ```gdb
   target remote :1234
   break hello.c:2
   continue
   print a + b
   continue
   quit
   ```

   终端 2 命中 `hello.c:2` 断点并输出 `$1 = 42`，继续执行后终端 1 打印 `Hello RISC-V, value=42`：

   ```text
   Breakpoint 1, add (a=20, b=22) at hello.c:2
   2       static int add(int a, int b) { int result = a + b; return result; }
   $1 = 42
   ```

## 进阶配置：VS Code 图形化断点调试

在官方 **VS Code** 中安装 `C/C++` 扩展 `ms-vscode.cpptools` 后，新建 `.vscode/launch.json` 即可图形化调试：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug RISC-V with ruyi-qemu",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}/hello-riscv",
      "cwd": "${workspaceFolder}",
      "MIMode": "gdb",
      "miDebuggerPath": "${workspaceFolder}/.ruyi-venv/bin/riscv64-unknown-linux-gnu-gdb",
      "miDebuggerServerAddress": "127.0.0.1:1234",
      "stopAtEntry": true
    }
  ]
}
```

先按步骤四第 1 步在终端启动 `1234` 端口调试监听，再在 `hello.c` 第 2 行打断点并按 `F5`；`"stopAtEntry": true` 会在程序入口 `_start` 暂停，继续按 `F5` 命中 `hello.c:2` 断点。

> **平台与编辑器说明**：`ms-vscode.cpptools` 未在 Open VSX 上架且无 `linux-riscv64` 版本；`riscv64` 原生桌面或 VSCodium 请改用终端 GDB 或 `Native Debug` 扩展调试。

## 常见问题排查

- **提示 `riscv64-unknown-linux-gnu-gcc: command not found`**：切回 **`Ruyi Venv Terminal`** 执行 `echo "$RUYI_VENV"` 确认环境已激活，或先在状态栏停用再重新激活。
- **动态链接程序提示缺少 `/lib/ld-linux-riscv64-lp64d.so.1`**：去掉 `-static` 后须执行 `make -B` 重新链接，并通过 `ruyi-qemu` 或 `qemu-riscv64 -L ./.ruyi-venv/sysroot` 运行。

:::tip 下一步

- 前往 **[开发板示例文档](./board-docs.md)** 查阅开发板硬件规格与实操教程；
- 前往 **[新闻与状态栏](./news.md)** 了解双语社区新闻与状态栏常驻入口。

:::
