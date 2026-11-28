[简体中文](README.md) | [English](README_EN.md)

# Taycho-OS (太初)

> An operating system written from scratch in Serica, a self-developed Chinese-first general-purpose language: no ported Linux, no borrowed kernel — memory management, permission boundaries, windows and text rendering are all written in-house. The goal is not another Linux, but a system in which every layer can be read and understood, and every program's permitted scope must be explicitly declared in code.

**Description**: `太初 Taycho-OS：以自研的全中文通用编程语言「行简 Serica」从零编写操作系统——不移植 Linux、不套用现成内核，从内存管理、权限边界到窗口与文字显示均自行编写。 | Taycho-OS: an operating system written from scratch in Serica, a self-developed Chinese-first general-purpose language — no ported Linux, no borrowed kernel.`

**Topics**: `arm64` `capability-based` `capability-security` `capability-system` `chinese` `design` `from-scratch` `kernel` `message-passing` `microkernel` `native` `no-linux` `no-posix` `operating-system` `osdev` `research` `serica` `single-threaded` `systems-programming` `window-system`

![Status](https://img.shields.io/badge/status-design%20stage%20%2F%20placeholder-lightgrey?style=flat-square)
[![License](https://img.shields.io/badge/license-Apache--2.0%20%2F%20MIT-blue?style=flat-square)](./LICENSING.md)

> This repository is a **placeholder repository**: it holds only the project charter and design boundaries — no source code, no versions, no releases. While it remains a placeholder, no runnable artifacts are published and no implemented capability is claimed.

## One-line positioning

Based on no existing system: a computing system in which the execution model, capability boundaries, message mechanism, windows and text have all been rewritten in Serica.

Serica is the medium; Taycho is the result.

## The name

| Item | Decision |
|---|---|
| Official Chinese name | 太初 (Taycho) |
| English identifier | Taycho-OS; used only for the repository, packages, protocols and release channels where Chinese is unavailable |
| Repository | `Taycho-OS` (to be created) |
| Source | *Zhuangzi*, "before the Great Beginning there was nothing, not even a name"; *Liezi*, "the Great Beginning is the first breath of qi" |
| Meaning | The zero moment before even chaos existed — based on no system, starting from nothing |
| Motto | 太初开物，行简成文 — "Taycho opens the world, Serica gives it form" |

In Chinese contexts always write 「太初」. The English name may not stand alone in place of the official Chinese name. No abbreviation is defined.

### Why not "Serica OS"

A system needs a name of its own. Calling it "Serica OS" would demote Taycho to an appendage of the language and obscure the core fact that it is built from scratch. Serica is the medium of expression; Taycho is an independent artifact.

## Design origins

In priority order; the order may not be inverted:

1. **Multi-device sync** — the difference must show up in the development cost of multi-device applications, not in a feature list of the language.
2. **Capability-based side effects** — all IO and system access are explicitly declared; anything undeclared is refused.
3. **Single-threaded UI and message passing** — interface state converges on a single message loop, rather than being assembled from locks and concurrency primitives.
4. **Interface as data** — windows, text and controls are ordinary values; visual editing is just another view of the AST.
5. **Chinese-first expression** — a medium, not a selling point.

## System boundaries

| Dimension | Constraint |
|---|---|
| From scratch | No existing kernel, runtime or graphics stack is ported, transpiled or wrapped |
| Native | Artifacts are native executables with no dependency on a host-language runtime |
| Re-verifiable | Key claims must come with command-level evidence a machine can re-check; "it is claimed to hold" is not accepted |
| Self-sufficient | Temporary scaffolding must be deleted once a fixed point is reached; transitional means are not made permanent |
| Independent | Licenses and dependencies are registered item by item; nobody else's implementation may be passed off as in-house work |

## Relationship with Serica

| Serica is to provide (design target) | Taycho builds |
|---|---|
| Full-width punctuation as syntax, Chinese identifiers | All of the system's own source code |
| Capability declarations and effect boundaries | The permission model from kernel to application |
| Direct emission of native executables | System artifacts with no host runtime |
| Single-threaded semantics, interface as data | The message loop and the UI data model |
| Bootstrapping and reproducible builds | A toolchain eventually carried by Taycho itself |

The "Serica is to provide" column lists Serica's stated design targets, not its current capability: Serica has a frozen specification and a lexer only, with parsing, type checking, IR, code generation and the runtime all unimplemented, so it cannot yet produce any executable. Taycho depends on its language and toolchain taking shape, and does not borrow unverified capabilities ahead of time.

## Current status

| Item | Status |
|---|---|
| This repository | This document only; no source, no versions, no releases |
| Serica language | Specification frozen; implementation stops at the lexer. Parsing and every later stage are unimplemented |
| Runnable artifact | None |

**It cannot run now, and is not usable for any production purpose.** This README is a project charter, not a progress statement. Any claim of "implemented" or "self-developed" must be preceded by corresponding evidence.

## Roadmap (concept, not commitment)

Advancing in dependency order; the next item may not begin until the previous one clears its hard gate:

1. **Language takes shape**: Serica lands parsing, type checking, IR, code generation and the runtime (M3–M6) stage by stage, the bootstrap fixed point is reached, and the temporary seed is deleted.
2. **Minimal system core**: define boot, memory, capability boundaries and the message loop in Serica.
3. **Native graphics and text**: a self-written window backend, glyph parsing and software rasterization, replacing every transitional graphics stack.
4. **Multi-device sync**: push synchronization down into system semantics rather than an application-layer protocol.
5. **Self-sufficient toolchain**: compiler, editor and package management all carried by Taycho itself.

## License

Copyright © 2026 星玖工作室 Ntarstudio. Licensed under Apache-2.0 / MIT.

Layered by directory: code (including future `src/`, `kernel/` and `tools/`) is Apache-2.0; this document and the design material under `docs/` are MIT. Full texts in [LICENSE](./LICENSE) and [LICENSE-MIT](./LICENSE-MIT); the routing table is in [LICENSING.md](./LICENSING.md).

## NOTICE

This is currently a placeholder repository with no third-party runtime dependencies; dependency and trademark notices will be registered in [NOTICE](./NOTICE) when they are introduced.

## Related

- Serica: <https://github.com/ntars/Serica>
