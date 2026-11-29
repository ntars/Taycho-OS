[简体中文](README.md) | [English](README_EN.md)

# 太初（Taycho-OS）

> 以自研的全中文通用编程语言「行简 Serica」从零编写一个操作系统：不移植 Linux、不套用现成内核，从内存管理、权限边界到窗口与文字显示均自行编写。目标并非再造一版 Linux，而是构建一个每一层都可被读懂、每个程序的可为范围必须在代码中明确声明的系统。

**仓库描述**：`太初 Taycho-OS：以自研的全中文通用编程语言「行简 Serica」从零编写操作系统——不移植 Linux、不套用现成内核，从内存管理、权限边界到窗口与文字显示均自行编写。 | Taycho-OS: an operating system written from scratch in Serica, a self-developed Chinese-first general-purpose language — no ported Linux, no borrowed kernel.`

**话题标签**（20 个，仅英文）： `arm64`、`capability-based`、`capability-security`、`capability-system`、`chinese`、`design`、`from-scratch`、`kernel`、`message-passing`、`microkernel`、`native`、`no-linux`、`no-posix`、`operating-system`、`osdev`、`research`、`serica`、`single-threaded`、`systems-programming`、`window-system`

![Status](https://img.shields.io/badge/status-design%20stage%20%2F%20placeholder-lightgrey?style=flat-square)
[![License](https://img.shields.io/badge/license-Apache--2.0%20%2F%20MIT-blue?style=flat-square)](./LICENSING.md)

> 本仓库为**占位仓库**：只放项目章程与设计边界，没有源码、版本与发布。占位期间不放可运行产物，也不宣称任何已实现能力。

## 一句话定位

不基于任何既有系统：从运行模型、能力边界、消息机制到窗口与文本，全部由行简重新写过的计算系统。

行简是写法，太初是结果。

## 名字

| 项 | 定稿 |
|---|---|
| 中文正式名 | 太初 |
| 英文标识 | Taycho-OS；仅用于仓库、包、协议与中文不可用的发布渠道 |
| 仓库 | `Taycho-OS`（待创建） |
| 出处 | 《庄子》「太初有无，无有无名」；《列子》「太初者，气之始也」 |
| 含义 | 连混沌都还没有的零时刻——不基于任何系统，从零开始 |
| 口号 | 太初开物，行简成文 |

中文语境一律写「太初」。英文名不得单独替代中文正式名。缩写不设。

### 为什么不叫「行简 OS」

系统需要自己的名字。叫「行简 OS」会把太初降格为语言的附属品，也掩盖它「从零自建」这一核心事实。行简是表达媒介，太初是独立产物。

## 设计原点

按优先级排列，不得颠倒：

1. **多端同步**——差异必须落在多端应用的开发成本上，而不是语言特性清单。
2. **能力式副作用**——一切 IO 与系统访问显式声明，未声明即拒绝。
3. **单线程 UI 与消息传递**——界面状态收敛于单一消息循环，不靠锁与并发原语堆砌。
4. **界面即数据**——窗口、文本、控件都是普通值，可视化编辑只是 AST 的另一种视图。
5. **全中文表达**——表达媒介，不是差异卖点。

## 系统边界

| 维度 | 约束 |
|---|---|
| 从零 | 不移植、不转译、不包装任何既有内核、运行时或图形栈 |
| 原生 | 产物为原生可执行文件，不依赖宿主语言运行时 |
| 可复验 | 关键主张必须给出可机器复核的命令级证据，不接受「宣称成立」 |
| 自足 | 临时脚手架必须在达成不动点后删除，不把过渡手段永久化 |
| 独立 | 许可与依赖逐项登记；不得把别人的实现伪装成自研 |

## 与行简（Serica）的关系

| 行简承诺提供（设计目标） | 太初构建 |
|---|---|
| 全角标点即语法、中文标识符 | 系统自身的全部源码 |
| 能力声明与效果边界 | 从内核到应用的权限模型 |
| 直出原生可执行文件 | 不依赖任何宿主运行时的系统产物 |
| 单线程语义、界面即数据 | 消息循环与 UI 数据模型 |
| 自举与可复现构建 | 最终由太初承载自身的开发工具链 |

上表「行简承诺提供」一列是行简的既定设计目标，不是当前能力：行简目前只有规格冻结与词法分析，语法分析、类型检查、IR、代码生成与运行时均未实现，尚不能产出任何可执行文件。太初依赖其语言与工具链成形，不提前借用未经验证的能力。

## 仓库结构

```
Taycho-OS/
├── README.md          # 项目章程（本文档）
├── README_EN.md       # 英文版本
├── LICENSING.md       # 许可路由表
├── LICENSE            # Apache-2.0
├── LICENSE-MIT        # MIT
├── NOTICE             # 第三方声明（占位）
│
├── src/               # 源码目录（待填充）
│   ├── language/      # 行简语言：词法、语法、类型、IR、代码生成、运行时
│   └── kernel/        # 内核：启动、内存、能力、消息、UI
│
├── kernel/            # 内核模块（同 src/kernel，供早期引用）
│   ├── boot/
│   ├── memory/
│   ├── capability/
│   ├── message/
│   └── ui/
│
├── graphics/          # 图形与文本（待填充）
│   ├── window/
│   ├── font/
│   └── raster/
│
├── sync/              # 多端同步（待填充）
│
├── tools/             # 工具链（待填充）
│   ├── compiler/
│   ├── editor/
│   └── packagemgr/
│
├── docs/              # 设计文档
│   └── design/        # 架构、决策记录
│
└── spec/              # 语言规格
    └── SERICA_LANG_SPEC.md
```

## 当前状态

| 项 | 状态 |
|---|---|
| 本仓库 | 仅本文档；无源码、无版本、无发布 |
| 行简语言 | 规格冻结，实现止于词法；语法分析及之后各阶段均未实现 |
| 可运行产物 | 无 |

**现在不能运行，也不能用于任何生产用途。** 本 README 是项目章程，不是进度声明。任何「已实现」「已自研」的表述都必须先有对应证据。

## 路线（构想，非承诺）

按依赖顺序推进，前一项未过硬门不得开始下一项：

1. **语言成形**：行简的语法分析、类型检查、IR、代码生成与运行时（M3–M6）逐段落地，自举不动点达成，临时种子删除。
2. **最小系统核**：在行简中定义启动、内存、能力边界与消息循环。
3. **原生图形与文本**：自写窗口后端、字形解析与软件光栅化，替换所有系统图形栈过渡实现。
4. **多端同步**：把同步下沉为系统语义，而非应用层协议。
5. **自足工具链**：编译器、编辑器与包管理全部由太初自身承载。

## 许可

Copyright © 2026 星玖工作室 Ntarstudio. Licensed under Apache-2.0 / MIT.

按目录分层：代码（含未来提交的 `src/`、`kernel/`、`tools/`）为 Apache-2.0；本文档与 `docs/` 下的设计内容为 MIT。全文见 [LICENSE](./LICENSE) 与 [LICENSE-MIT](./LICENSE-MIT)，路由表见 [LICENSING.md](./LICENSING.md)。

## NOTICE 合规声明

当前为占位仓库，未引入第三方运行时依赖；依赖与商标声明在引入时登记于 [NOTICE](./NOTICE)。

## 相关

- 行简（Serica）：<https://github.com/ntars/Serica>
