---
sidebar_position: 1
sidebar_label: 概览
---

# RuyiSDK IDE 概览

RuyiSDK IDE 是基于 [VSCodium](https://vscodium.com/) 的 RISC-V 集成开发环境。你可以在电脑上编写和编译程序，让程序在开发板上运行，同时在本地编辑器中设置断点、单步执行和查看变量。

[![RuyiSDK IDE 中打开的 CoreMark 源码，侧栏显示已激活的 Ruyi 虚拟环境，开发板选择器中高亮显示 Banana Pi BPI-SM10](./image/overview-zh-cn.webp)](./image/overview-zh-cn.webp)

## 主要功能

- **工具链管理**：使用 Ruyi 安装交叉工具链，为不同项目创建独立的虚拟环境。
- **工作区开发板**：在状态栏选择开发板，IDE 会记住当前工作区的选择并启用相应扩展。例如，选择 Banana Pi BPI-SM10 后，可以使用 SFTPresso 传输文件、使用 CDT GDB Debug Adapter 远程调试。
- **C/C++ 开发**：配置 clangd 后，可以查看代码补全建议、跳转到函数定义并查找所有引用。

## 开发环境与工作流程

本指南以 [CoreMark](https://github.com/eembc/coremark) 为例。交叉工具链只需安装在电脑上，编译时不需要连接开发板。

| 设备 | 在这台设备上完成的工作 |
| --- | --- |
| Ubuntu 电脑（`x86_64`） | 运行 IDE，编辑源码，使用 GCC 交叉编译生成 `coremark.exe`，使用 GDB 远程调试开发板上的程序。 |
| 搭载进迭时空 K3 的开发板（`riscv64`） | 通过 SSH 接收并运行程序。调试时，`gdbserver` 在板上控制程序。 |

配置好构建和调试任务后，在本地窗口按 `F5`，IDE 会先编译程序并上传到开发板，再启动远程调试。在 `core_main.c` 的断点处看到的 `results[0].iterations`，就是板上程序实际使用的迭代次数。

如果源码已在开发板上，可以用 [Remote SSH](/docs/VSCodium-IDE/remote-ssh) 直接打开板上的目录。保存文件和执行终端命令都会改变板上的工作环境。不确定当前终端在哪台机器上运行时，输入 `uname -m`：本例中电脑输出 `x86_64`，开发板输出 `riscv64`。

## 相关资源与问题反馈

访问 [RuyiSDK IDE 代码仓库](https://github.com/ruyisdk/ruyisdk-ide) 查看源码。提交 [问题反馈](https://github.com/ruyisdk/ruyisdk-ide/issues) 时，请附上 IDE 版本、电脑和开发板的系统及架构、复现步骤和相关输出。提交前请隐去密钥、用户名和内网地址。
