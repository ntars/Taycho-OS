[简体中文](README.md) | [English](README_EN.md)

# Taycho-OS (太初)

**An operating system written from scratch in Serica, a self-developed Chinese-first general-purpose language: no ported Linux, no borrowed kernel — memory management, permission boundaries, windows and text rendering are all written in-house. The goal is not another Linux, but a system in which every layer can be read and understood, and every program's permitted scope must be explicitly declared in code.**

> **Description**
>
> `太初 Taycho-OS：以自研的全中文通用编程语言「行简 Serica」从零编写操作系统——不移植 Linux、不套用现成内核，从内存管理、权限边界到窗口与文字显示均自行编写。 | Taycho-OS: an operating system written from scratch in Serica, a self-developed Chinese-first language; no ported Linux.`
>
> **Topics** (20, English only)
>
> `arm64`、`capability-based`、`capability-security`、`capability-system`、`chinese`、`design`、`from-scratch`、`kernel`、`message-passing`、`microkernel`、`native`、`no-linux`、`no-posix`、`operating-system`、`osdev`、`research`、`serica`、`single-threaded`、`systems-programming`、`window-system`

![Status](https://img.shields.io/badge/status-design%20stage%20%2F%20placeholder-lightgrey?style=flat-square)
[![License](https://img.shields.io/badge/license-Apache--2.0%20%2F%20MIT-blue?style=flat-square)](./LICENSING.md)

> ## ⚠️ Current state (must read)
>
> **This is a zero-code placeholder repository.**
>
> | Item | Measured |
> |---|---|
> | Total files (excluding `.git`) | **11** (8 Markdown, 3 `.DS_Store`, `LICENSE`, `LICENSE-MIT`, `NOTICE`) |
> | Source files | **0** |
> | Runnable artifacts | **0** |
> | Empty directories | **18** |
> | Version | **none** (never versioned) |
> | Releases | **none** |
>
> Every subdirectory under `kernel/`, `graphics/`, `src/language/`, `sync/` and `tools/` is an **empty directory** (kept in place only by `.DS_Store` files and git's directory tracking). This README is a **project charter**, not a progress statement.
>
> **Dependency status**: Taycho depends on the Serica language and toolchain taking shape. Serica is now at **M8**: LLVM IR / Rust / C / Go are all connected and can produce executables; `go run ./seed gate` currently has 1 failing item (`TestPython前端四目标一致`, cases 「成绩」 and 「排序」, failing in python3), with the other gates passing (see [Serica](https://github.com/ntars/Serica)). Serica has passed the "cannot produce an executable" threshold; Taycho itself remains a zero-code placeholder.

---

## 1. Project Name and Positioning

**What it is**: a **project charter and design boundary document** for writing an operating system from scratch. Currently documentation only, with no implementation.

| Dimension | Positioning |
|---|---|
| **Subject** | A computing system based on no existing system: execution model, capability boundaries, message mechanism, windows and text |
| **Medium** | Serica (行简) — a self-developed Chinese-first general-purpose language with capability declarations built into the type system |
| **Not** | Not a Linux distribution, not a POSIX compatibility layer, not a containerisation or virtualisation solution |
| **Gate** | Serica can now produce native executables; Taycho still has no system code and has not entered its implementation phase |
| **Attitude** | Any claim of "implemented" or "in-house" requires a machine-checkable artifact; without an artifact, write "none" |

**One-line positioning**: based on no existing system — the execution model, capability boundaries, message mechanism, windows and text have all been rewritten in Serica. **Serica is the medium; Taycho is the result.**

**Current version**: none (placeholder stage) ｜ **Maintenance**: design stage, implementation not started ｜ **Default branch**: `main`

### 1.1 The name

| Item | Decision |
|---|---|
| Official Chinese name | **太初** (Taycho) |
| English identifier | `Taycho-OS`; used only for the repository, packages, protocols and release channels where Chinese is unavailable |
| Source | *Zhuangzi*: "before the Great Beginning there was nothing, not even a name"; *Liezi*: "the Great Beginning is the first breath of qi" |
| Meaning | The zero moment before even chaos existed — based on no system, starting from nothing |
| Motto | **太初开物，行简成文** — "Taycho opens the world, Serica gives it form" |

In Chinese contexts always write 「太初」. The English name may not stand alone in place of the official Chinese name. No abbreviation is defined.

**Why not "Serica OS"**: a system needs a name of its own. Calling it "Serica OS" would demote Taycho to an appendage of the language and obscure the core fact that it is built from scratch. Serica is the medium of expression; Taycho is an independent artifact.

---

## 2. Introduction

### 2.1 Background

The operating-system field has converged: Linux is the de facto standard, POSIX the de facto interface, and Windows / macOS are closed but equally burdened by decades of legacy. This has two consequences.

**First, readability is gone.** A modern Linux kernel is roughly 30 million lines; no individual can read it whole. The behaviour of modern systems was not *designed* — it *sedimented*. Large parts of it have only an archaeological explanation, not a design one.

**Second, the permission model was bolted on.** POSIX permissions (uid/gid/rwx) date from 1970s multi-user time-sharing, and assume "processes are trustworthy, users must be isolated". That does not match today's actual threat model, where the process itself may be compromised. Capability-based security has been discussed for decades but cannot replace POSIX at the root — because the entire application ecosystem sits on POSIX.

### 2.2 Problems addressed

| Problem | What existing systems do | Taycho's direction |
|---|---|---|
| The system cannot be read | Tens of millions of lines, decades of sediment | Every layer must be readable and understandable by a single reader |
| Permissions bolted on | POSIX uid/gid plus layered LSM patches | Capability declarations built into the language's type system; **undeclared means denied** |
| UI state held together by locks | Threads + locks + event queues | Single-threaded message loop; state converges in one place |
| UI and code are two things | Declarative UI frameworks separate from code | The interface *is* data; the UI tree and the AST share one source |
| Multi-device sync as an app-level protocol | Every app implements its own sync | Sync sinks down into system semantics |

### 2.3 Why the language has to be in-house

Not because "Chinese programming" has value in itself — that is only the medium. It is because **capability boundaries have to live in the type system.**

To know at compile time which system resources a function touches, the language must natively support effect declarations. That cannot be retrofitted onto a mature language: Rust's `unsafe` is an admission marker rather than a capability list, Java's checked exceptions cover only exceptions, and Haskell's monads require rewriting the whole stack. So it must be designed in from the language's first line. That is why Serica exists, and why Taycho has to wait for it.

---

## 3. Core Features

**Implemented features: none.** This repository contains no executable code.

What follows are **planned** features, organised by the layers in `docs/design/ARCHITECTURE.md`. Each is labelled with its layer and current status.

| Planned feature | Layer | Status |
|---|---|---|
| Capability declaration and runtime boundary checks | `kernel/capability/` | ⬜ empty directory |
| Allocator, virtual address space, page tables | `kernel/memory/` | ⬜ empty directory |
| Boot: hardware init, memory layout, capability root creation | `kernel/boot/` | ⬜ empty directory |
| Single-threaded message loop, inter-process communication | `kernel/message/` | ⬜ empty directory |
| Window creation, widget lifecycle, event routing | `kernel/ui/` | ⬜ empty directory |
| Window backend | `graphics/window/` | ⬜ empty directory |
| Glyph parsing | `graphics/font/` | ⬜ empty directory |
| Software rasterisation | `graphics/raster/` | ⬜ empty directory |
| Multi-device sync semantics: diffing, state convergence | `sync/` | ⬜ empty directory |
| Serica compiler (source → native executable) | `tools/compiler/` | ⬜ empty directory |
| AST visual editor | `tools/editor/` | ⬜ empty directory |
| Package manager: dependency declaration, version constraints, licence compliance | `tools/packagemgr/` | ⬜ empty directory |

**External dependency**: the Serica language implementation. At M8 all four emitter targets are connected and can produce executables; `go run ./seed gate` still has one Python-front consistency failure. Taycho has not yet introduced any Serica source.

---

## 4. Core Characteristics

The five items below are **design directions**, not implemented capabilities. Each "differentiation" note states the specific disagreement with existing systems.

### 4.1 Capability-based effects: undeclared means denied

**Value**: a program's permitted scope is written in the code, not in documentation or enforced only at runtime.

**Design**: effect scope (a capability list) is declared explicitly in function signatures; the compiler checks the call chain for privilege escalation; at runtime the kernel validates every system access against capability tokens. **Accesses not declared in the signature are rejected at compile time; accesses that bypass the compiler are rejected at runtime by the capability token.**

**Differentiation**: against three existing routes — POSIX uid/gid (the subject is the user, not the code path), SELinux/AppArmor LSMs (policy is bolted onto the kernel, separate from application code, and cannot be checked at compile time), and Rust's `unsafe` (an admission marker that does not distinguish resources). Taycho's direction is to put the capability list **into the type signature**, making "this function touches the network" a statically derivable fact.

**Evidence**: **none.** `kernel/capability/` is empty.

### 4.2 Single-threaded UI and message passing

**Value**: interface state converges in a single message loop instead of being held together with locks and concurrency primitives.

**Design**: UI state is mutated on exactly one thread; cross-thread communication goes through message passing, never shared memory. The language provides no concurrency primitives at all (no `mutex`, no thread-spawn syntax), removing the entire class of data-race bugs at the root.

**Differentiation**: against Erlang/Elixir's actor model (message passing too, but on the BEAM VM with GC and scheduler overhead), against Flutter's Isolates (message passing, but the UI thread remains a conventional thread model), and against traditional GUI frameworks (Qt/Win32 require manual locking or `invokeMethod` marshalling for cross-thread UI access). Taycho's direction is to **remove concurrency primitives at the language level** rather than document the correct usage at the framework level.

**Evidence**: **none.** `kernel/message/` and `kernel/ui/` are empty.

### 4.3 The interface is data

**Value**: windows, text and widgets are ordinary values; visual editing is just another view of the AST.

**Design**: the UI tree and the AST share one source and can be converted into each other. Dragging widgets in an IDE is, in essence, a structured edit of the AST — not the generation of a separate layout file.

**Differentiation**: against XAML/Storyboard (declaration files separate from code, two sources of truth), against Flutter's widget tree (it is code, but not editable data — changing the UI means editing code), and against Qt Designer's `.ui` files (XML plus code, with `uic` generating an intermediate layer). Taycho's direction is **exactly one source of truth**: the UI *is* data, and the code is that data's textual form.

**Evidence**: **none.** `tools/editor/` is empty.

### 4.4 Sync sunk into system semantics

**Value**: the difference must show up in the cost of building multi-device applications, not in a list of language features.

**Design**: sync is not an application-level protocol but a first-class system semantic: state changes are expressed in a mergeable form and conflict resolution is borne by the system rather than the application.

**Differentiation**: against CRDT libraries (adopted application by application; each app must understand merge semantics), against Git-style sync (file-oriented, not run-state-oriented), and against cloud drive sync (file-level, structure-unaware). Taycho's direction is to sink sync **into the message layer** — `sync/` depends only on the kernel message layer and the language runtime, not on the graphics stack, meaning sync is one kind of system message rather than an application add-on.

**Evidence**: **none.** `sync/` is empty.

### 4.5 Chinese-first expression

**Value**: a medium of expression, not a selling point.

**Design**: full-width punctuation *is* syntax (`（）【】《》；，。！？` participate in lexing and parsing), and identifiers are CJK characters. This is not translating English keywords into Chinese; it is letting the punctuation itself carry grammatical duty.

**Differentiation**: against E-language / 易语言 (keywords translated, syntax copied from C, punctuation still half-width), against wenyan-lang (classical Chinese style, experimental, not a general engineering language). Taycho/Serica's direction is **punctuation participating in syntax** — a full-width period and a full-width comma are distinct structural markers in the AST, not interchangeable decoration.

**Evidence**: see the [Serica](https://github.com/ntars/Serica) lexer (`seed/lex`, 845 lines) and parser (`seed/parse`, 1659 + 578 lines); the parser layer measures 74/74 cases. **Taycho itself offers no evidence here — it has no code yet.**

---

## 5. Design Details and Engineering Trade-offs

### 5.1 Why write the language before the kernel

**Scenario**: for an OS built from scratch, the intuitive starting point is the boot sector and memory management — that is the path where characters appear on screen quickly.

**Approach**: finish Serica to the point where it produces native executables, then write the first line of kernel code. That prerequisite is now met: Serica M8 can compile to four targets. Taycho is still waiting on its own implementation decision.

**Reason**: kernel code must be written in Serica (a hard constraint of the charter). Writing a prototype in C first would have two consequences. First, the prototype becomes the de facto standard and the promised "rewrite in Serica" never happens — the historical failure rate of such rewrites is very high. Second, capability declarations are a language feature; a C prototype has no such abstraction at all, so the rewrite amounts to redesigning. **The cost of prototyping and rewriting exceeds the cost of waiting for the language.**

### 5.2 Why not a mature language with a compile-time plugin for capability checks

**Scenario**: Rust procedural macros, Java annotation processors, and C++ static analysers can all perform some form of capability declaration check.

**Approach**: reject these options and insist on an in-house language.

**Reason**: they can only check **what was declared**; they cannot prevent bypass. A Rust macro can check a function signature, but the function body can still invoke `unsafe` and issue a raw syscall. A Java annotation processor sees annotations, but a runtime `Runtime.exec` slips past it. Capability completeness requires **a language with no back door** — and that is the only justification for the in-house language. If this does not hold, the project has no reason to exist.

### 5.3 Why single-threaded rather than an async runtime

**Scenario**: mainstream modern UI frameworks are single-threaded event loops plus async tasks (JavaScript's event loop, Flutter's `Future`, Rust's `tokio`).

**Approach**: no concurrency primitives at the language level; UI state is mutated only on a single message loop.

**Reason**: the complexity of an async runtime is not in the API but in the **mental model** — state may be changed by other tasks across an `await` point, and that class of bug cannot be fully excluded by types (Rust's `Send`/`Sync` guarantee memory safety, not logical ordering). A single-threaded message loop converts the problem from "handle with care" to "cannot occur". The cost is giving up CPU parallelism — acceptable for a system where every layer must be readable.

### 5.4 Why not POSIX compatibility

**Scenario**: any new system gets asked "can it run existing programs".

**Approach**: explicitly no. No POSIX compatibility layer, no Linux syscall mapping.

**Reason**: POSIX is not just a set of signatures; it is a set of semantic assumptions — process model, signals, file descriptors, uid/gid permissions. Compatibility requires implementing those semantics, and capability-based permissions are **semantically incompatible** with uid/gid permissions (a process holding an fd holds the permission, which directly conflicts with "capabilities must be explicitly passed"). POSIX compatibility means abandoning the project's core claim. **The cost is explicit: this system runs no existing software, and it will have no ecosystem.**

### 5.5 Why both `kernel/` and `src/kernel/` exist

**Scenario**: the repository currently has both `kernel/` (with `boot/ memory/ capability/ message/ ui/`) and `src/kernel/` (whose subdirectories have not even been created).

**Approach**: `kernel/` is described as "for early reference"; `src/kernel/` is the intended final location.

**Reason**: this is a placeholder-stage transitional arrangement, and it **is scaffolding that must be deleted in the implementation phase** (consistent with the "self-sufficiency" constraint in §5.9). It is kept now because it lets the repository structure express layer intent while there is no code. **Known issue: the two locations will cause confusion and must be merged when implementation starts.**

### 5.6 Why the spec document lives in this repository (`spec/SERICA_LANG_SPEC.md`)

**Scenario**: normally a language spec lives in the language's repository.

**Approach**: a 24-line status summary stays in the Taycho repository and points to the Serica repository.

**Reason**: Taycho is Serica's **first real user**, so it needs to be able to check, inside its own repository, how mature its dependency is. But **the source of truth for the spec is the Serica repository** — only a summary goes here, to prevent drift between two copies. This is the same discipline as "the manual has exactly one source of truth".

### 5.7 Why `NOTICE` already says "no third-party dependencies"

**Scenario**: compliance statements are usually needed only once dependencies exist.

**Approach**: `NOTICE` exists now and states explicitly: "placeholder state, no third-party runtime dependency introduced; the dependency list will be recorded here as items are added."

**Reason**: "no dependencies" and "not written yet" are different claims. This sentence exists so that every future dependency introduction forces an edit to this file. **The cost of editing one file is lower than the cost of remembering one rule.**

### 5.8 Why the badge says `design stage / placeholder`, not `alpha` or `WIP`

**Scenario**: the common badges are `alpha`, `beta`, `WIP`.

**Approach**: `design stage / placeholder` (grey, not yellow).

**Reason**: `alpha` implies "there is something runnable, but it is unstable"; this repository does not have a single line of code, so `alpha` would be misleading. A badge is the first signal others use to decide "can I use this" — **it must be conservative here.**

### 5.9 Why "self-sufficiency" is a system boundary, not a development habit

**Scenario**: one clause of the charter's "system boundaries" reads: "temporary scaffolding must be deleted once the fixed point is reached; transitional measures must not be made permanent."

**Approach**: written into **system boundaries** (alongside the other four), not into "development conventions".

**Reason**: the most common failure mode of self-hosting projects is "permanentised seed" — the C bootstrap stays forever, the Python build script stays forever, and eventually nobody knows which part is the actual system. Writing it as a boundary condition gives it the same force as "no ported Linux", rather than leaving it as advice.

### 5.10 Why "verifiable" demands command-level evidence

**Scenario**: research projects easily drift into "claiming success" — "we implemented the capability system" with nothing runnable.

**Approach**: the boundary states "key claims must be backed by machine-checkable command-level evidence; 'claimed to hold' is not accepted."

**Reason**: the price of this constraint is that **with no artifacts, nothing can be claimed** — which is exactly why this README says "zero code" and "no artifacts" throughout. Its value is that once artifacts exist, every claim can be verified externally without trusting the author. **Accept "nothing to say for now" in exchange for "everything said later is checkable".**

### 5.11 Why multi-device sync ranks first among the design origins

**Scenario**: intuitively, an OS would prioritise the kernel or security.

**Approach**: the design origins are ordered ① multi-device sync, ② capability-based effects, ③ single-threaded UI, ④ interface is data, ⑤ Chinese-first expression, and "the order must not be reversed".

**Reason**: this is not a ranking by importance but by **divergence** — whatever ranks first is what diverges most from existing systems and is least likely to be solved by imitating them. Sinking sync into system semantics has no precedent (existing systems all leave sync at the application layer), so it determines the architecture's shape; capability-based permissions, by contrast, have precedents (KeyKOS, seL4) and at least something to reference. **Putting the item with the fewest reference points first is how you avoid building an architecture that looks like existing systems and then discovering it cannot accommodate sync semantics.**

### 5.12 Why `docs/design/ARCHITECTURE.md` overlaps with the README

**Scenario**: both documents state the design origins and the roadmap.

**Approach**: `ARCHITECTURE.md` focuses on the layer diagram and dependency rules; the README focuses on charter, boundaries and status. Overlap is deliberate.

**Reason**: the division is "the README answers *what is this and where is it now*; ARCHITECTURE answers *how are the layers organised*". The overlapping part is the design origins, which must appear in both because a reader may enter via either. **Repeating the design origins five times is better than a reader missing them.** Where they conflict, the README wins (it is the charter).

---

## 6. Tech Stack and Dependencies

### 6.1 Planned stack

| Layer | Technology | Status |
|---|---|---|
| Implementation language | **Serica (行简)** — self-developed Chinese-first general-purpose language | 🟢 M8 four targets compile; `gate` has 1 Python-front consistency failure |
| Target platform | **arm64** (native, not emulated) | ⬜ specific hardware undecided |
| Kernel form | capability-based microkernel with a single-threaded message loop | ⬜ design stage |
| Graphics stack | in-house window backend + glyph parsing + software rasterisation | ⬜ design stage |
| Build toolchain | self-sufficient (eventually hosted by Taycho itself) | ⬜ design stage |

### 6.2 Runtime dependencies

| Dependency | Status |
|---|---|
| Third-party runtime libraries | **none** (none introduced at placeholder stage) |
| Existing kernels / runtimes / graphics stacks | **forbidden** (boundary #1: no porting, no translation, no wrapping) |
| Host language runtime | **forbidden** (the artifact must be a native executable) |

### 6.3 External project dependency

| Project | Relationship | Status |
|---|---|---|
| [**Serica (行简)**](https://github.com/ntars/Serica) | Taycho's **only implementation language**; its compiler is a hard prerequisite | `0.0.1`, M8: four targets compile; `gate` has 1 failure |

**This is no longer a hard blocker.** Serica M8 has connected LLVM IR / Rust / C / Go. Taycho has no code because its own implementation phase has not started, not because the language cannot compile.

### 6.4 Explicitly excluded

| Category | Excluded |
|---|---|
| Existing kernels | Linux, BSD, Windows NT, seL4, Fuchsia Zircon |
| POSIX compatibility | Cygwin, WSL, Wine |
| Graphics stacks | X11, Wayland, DirectFB, Skia, Cairo, FreeType |
| Language runtimes | CPython, JVM, BEAM, V8, Go runtime |
| Bootloaders | GRUB, U-Boot, systemd-boot |

**Note**: this table is about **architectural exclusion**, not "not yet used". Every item admitted means giving up "every layer can be read".

---

## 7. Installation and Deployment

### 7.1 Nothing to install

**This repository has nothing to install, build or run.** No `Makefile`, no `build.sh`, no package definition, no binary artifact. `git clone` yields 11 files (8 Markdown + 3 `.DS_Store` + licence and notice files).

### 7.2 How to read this repository

```bash
git clone https://github.com/ntars/Taycho-OS.git
cd Taycho-OS
ls            # only documents and empty directories
cat README.md # project charter (this document)
cat docs/design/ARCHITECTURE.md   # layers and dependency rules
cat spec/SERICA_LANG_SPEC.md      # status summary of the dependency language
```

### 7.3 How to tell whether Taycho is usable yet

All three conditions must hold:

1. Serica can produce native executables (**met**: M8 four targets are connected)
2. The repository contains a first `.serica` source file that compiles (**not met**)
3. That artifact boots on real hardware or an emulator and outputs a character (**not met**)

**Currently none of the three is met.** Until they are, any statement that "Taycho implements X" does not hold.

### 7.4 Build system (planned)

| Stage | Build method |
|---|---|
| Now | none |
| After the language matures | the Serica compiler (`tools/compiler/`) emits native executables directly |
| After self-hosting | Taycho hosts its own compiler; the temporary seed is deleted (the "self-sufficiency" boundary clause) |

---

## 8. Quick Start

### 8.1 The most valuable thing you can do now

**Read the design origins, then point out the problems.** The only valuable input to a zero-code project is "here is the wall this design will hit during implementation".

Entry points:

| Order | Read | Why |
|---|---|---|
| 1 | §4 Core Characteristics | five design directions, each with the specific disagreement with existing systems |
| 2 | `docs/design/ARCHITECTURE.md` | layer diagram and inter-layer dependency rules (also in `src/README.md`) |
| 3 | §5 Design details and trade-offs | 12 trade-offs, including "why the language first" and "why no POSIX" |
| 4 | §15 Known issues and limitations | explicitly lists unverified assumptions and structural risks |

### 8.2 Want to contribute code? Check the Serica prerequisite first

Serica is no longer the blocker: M8 can produce four-target executables. The commands below verify that prerequisite:

```bash
git clone https://github.com/ntars/Serica.git
cd Serica
go build -o serica ./seed/
go run ./seed gate
```

Current consistency scope: 199/199 consistency cases (1 skipped, 0 failed), 45/45 standard library, 180/180 four-target, 140/140 built-in names (35 × 4 targets) and 10/10 examples. `gate` currently has one failure (`TestPython前端四目标一致`, cases 「成绩」 and 「排序」, failing in python3). Serica M8 can already produce four-target executables; when Taycho writes its first kernel code is now Taycho's own design decision, not a language-compiler blockage.

### 8.3 Check whether the repository is still empty

```bash
cd Taycho-OS
find . -type f -not -path "./.git/*" -not -name ".DS_Store" | wc -l   # expect 11
find . -name "*.serica" -o -name "*.c" -o -name "*.rs" | wc -l        # expect 0
```

A non-zero second result means the repository has started to contain code — at which point §3, §12 and §15 of this README all need rewriting.

---

## 9. Configuration

**This repository has no configuration.** No `config.toml`, no environment variables, no build flags. Reason: there is nothing to configure — no build system, no runtime, no tooling.

What follows records the **planned** configuration surface for the implementation stage; none of it exists today.

### 9.1 Planned configuration (not implemented)

| File | Planned content | Status |
|---|---|---|
| Kernel build config | target hardware, memory layout, boot parameters | ⬜ absent |
| Capability policy file | initial capability grants for system services | ⬜ absent |
| Graphics stack config | resolution, font fallback chain, rasterisation parameters | ⬜ absent |
| Package manifest | dependency declarations, version constraints, licence records | ⬜ absent |

### 9.2 Deliberately absent

| Not provided | Reason |
|---|---|
| Compile-time macros / switches | a system where every layer is readable should have no compile-time branches producing behavioural differences |
| Kernel module loading | capability boundaries require all code to be visible at build time; dynamic loading conflicts |
| Runtime policy engine | capability-based permissions mean "declaration decides", not "policy can be changed" |

### 9.3 The only current "configuration" is a git branch

| Item | Value |
|---|---|
| Default branch | `main` |
| Branch strategy | none (single-developer project, commits straight to `main`) |
| Version tags | none |

---

## 10. Modules and API

**There are currently no modules and no API.** Every directory is empty.

What follows lists the **planned** module responsibilities and inter-layer dependency rules according to `docs/design/ARCHITECTURE.md`. These rules are binding during implementation.

### 10.1 Layers (planned)

```text
┌─────────────────────────────────────┐
│           Application layer (TBD)    │
├─────────────────────────────────────┤
│  sync/   multi-device sync semantics │
├─────────────────────────────────────┤
│  graphics/  graphics and text        │
│    window/   window backend          │
│    font/     glyph parsing           │
│    raster/   software rasterisation  │
├─────────────────────────────────────┤
│  kernel/    kernel                   │
│    boot/       boot                  │
│    memory/     memory management     │
│    capability/ capability system     │
│    message/    message loop          │
│    ui/         UI foundation         │
├─────────────────────────────────────┤
│  src/language/  Serica                │
│    lexer/      lexing                │
│    parser/     parsing               │
│    typechecker/ type checking        │
│    ir/         intermediate repr.    │
│    codegen/    code generation       │
│    runtime/    runtime               │
└─────────────────────────────────────┘
```

### 10.2 Inter-layer reference rules (from `src/README.md`, binding)

| Layer | May depend on | Must not depend on |
|---|---|---|
| `language/` | nothing | anything else |
| `kernel/` | `language/runtime` | graphics stack, sync layer |
| `graphics/` | `kernel/ui`, `language/runtime` | sync layer |
| `sync/` | kernel message layer, `language/runtime` | graphics stack |
| top-level `src/` | subdirectories only | any path outside subdirectories |

### 10.3 Module responsibilities

| Module | Responsibility | Constraint |
|---|---|---|
| `kernel/boot/` | boot flow: hardware init, memory layout, capability root creation | the capability root is created at boot; afterwards it can only be passed, never conjured |
| `kernel/memory/` | allocator, virtual address space, page tables | — |
| `kernel/capability/` | permission declaration, boundary checks, capability passing | declared at compile time, validated at runtime; undeclared means denied |
| `kernel/message/` | single-threaded event dispatch, inter-process communication | cross-thread only via messages, never shared memory |
| `kernel/ui/` | window creation, widget lifecycle, event routing | UI state mutated only on the single message loop |
| `graphics/window/` | window backend | links no external graphics library |
| `graphics/font/` | glyph parsing | in-house; no FreeType |
| `graphics/raster/` | software rasterisation | — |
| `sync/` | diffing, state convergence | must not depend on the graphics stack |
| `tools/compiler/` | Serica compiler: source → native executable | must not depend on a foreign language toolchain |
| `tools/editor/` | AST visual editing | the UI tree and AST share one source |
| `tools/packagemgr/` | dependency declaration, version constraints, licence compliance | record every licence and dependency individually |

### 10.4 No external API

Taycho exposes no API — it has no implementation, therefore no interface. Nor does it plan to expose a POSIX interface or any compatibility layer (see §5.4).

---

## 11. Directory Structure

**Measured: 11 files + 18 empty directories.**

```text
Taycho-OS/
├── README.md                        # project charter (this document)
├── README_EN.md                     # English version
├── LICENSING.md                     # licence routing table (29 lines)
├── LICENSE                          # Apache-2.0
├── LICENSE-MIT                      # MIT
├── NOTICE                           # third-party notices (placeholder)
├── .DS_Store                        # macOS metadata (3 files, not gitignored)
│
├── docs/
│   ├── design/
│   │   └── ARCHITECTURE.md          # layers and dependency rules (57 lines)
│   └── .DS_Store
│
├── spec/
│   └── SERICA_LANG_SPEC.md          # Serica status summary (24 lines; the source of truth is in the Serica repo)
│
├── kernel/                          # kernel modules (empty)
│   ├── README.md                    # responsibility notes
│   ├── .DS_Store
│   ├── boot/                        # ⬜ empty
│   ├── memory/                      # ⬜ empty
│   ├── capability/                  # ⬜ empty
│   ├── message/                     # ⬜ empty
│   └── ui/                          # ⬜ empty
│
├── src/
│   ├── README.md                    # inter-layer reference rules
│   └── language/                    # Serica implementation (all empty)
│       ├── lexer/                   # ⬜ empty
│       ├── parser/                  # ⬜ empty
│       ├── typechecker/             # ⬜ empty
│       ├── ir/                      # ⬜ empty
│       ├── codegen/                 # ⬜ empty
│       └── runtime/                 # ⬜ empty
│
├── graphics/                        # graphics and text (all empty)
│   ├── window/                      # ⬜ empty
│   ├── font/                        # ⬜ empty
│   └── raster/                      # ⬜ empty
│
├── sync/                            # multi-device sync (⬜ empty)
│
└── tools/                           # toolchain (all empty)
    ├── README.md                    # responsibility notes
    ├── compiler/                    # ⬜ empty
    ├── editor/                      # ⬜ empty
    └── packagemgr/                  # ⬜ empty
```

### 11.1 On `kernel/` and `src/kernel/` coexisting

The relationship between `kernel/` (with 5 subdirectories) and `src/kernel/` (**not even created**) is unclear:

- `kernel/README.md` says `kernel/` is "the implementation directory of the minimal system core"
- `src/README.md` says `src/kernel/` covers "kernel modules: boot, memory management, capability system, message loop, UI foundation"
- The previous README explained `kernel/` as "same as `src/kernel`, for early reference"

**This is a placeholder-stage transitional arrangement and is scaffolding that should be deleted when implementation starts.** See §15.1 item 3.

### 11.2 On `.DS_Store`

3 `.DS_Store` files (root, `docs/`, `kernel/`) are committed and **not covered by `.gitignore`** (the repository has no `.gitignore`). This is hygiene debt, see §15.1 item 4.

---

## 12. Performance

**No performance data. There is no runnable artifact, therefore nothing measurable.**

This section cannot contain real data before implementation. What follows records only **design directions**, not measurements.

### 12.1 Design directions (not measurements)

| Dimension | Direction | Reason |
|---|---|---|
| Boot time | fast target | no systemd-style service management, no dynamic loading, short boot path |
| Memory footprint | small target | no host language runtime (no GC, no VM), no POSIX compatibility layer |
| Graphics performance | **slow accepted** | software rasterisation + in-house glyph parsing; no GPU acceleration is an explicit trade-off |
| Concurrency performance | **single-core accepted** | no concurrency primitives at the language level; single-threaded message loop |
| Binary size | small target | no external libraries linked |

### 12.2 Explicit performance costs

**This system gives up three classes of performance advantage by design**, and does not intend to recover them:

1. **No multi-core parallelism** — a single-threaded message loop buys the elimination of an entire class of data-race bugs
2. **No GPU acceleration** — software rasterisation buys readability in place of a driver stack
3. **No JIT** — native compilation, but no runtime optimisation

**These are design choices, not "not yet optimised".** If someone benchmarks Taycho against Linux on throughput, the comparison is meaningless — the two have different objective functions.

### 12.3 When real data will exist

When all three hold: Serica can produce native executables → the kernel can boot → the graphics stack can draw one character. **None holds today.**

---

## 13. Security and Privacy

### 13.1 Security model (design)

| Layer | Mechanism | Status |
|---|---|---|
| Compile time | capability declarations in function signatures; privilege escalation fails compilation | ⬜ unimplemented |
| Runtime | the kernel validates every system access against capability tokens | ⬜ unimplemented |
| Capability origin | a capability root is created at boot and can only be passed afterwards, never conjured | ⬜ unimplemented |
| Default posture | **deny by default** | ⬜ unimplemented |

### 13.2 Difference from existing permission models

| Dimension | POSIX uid/gid | Taycho capability-based |
|---|---|---|
| Subject granularity | user / process | code path (function) |
| Authorisation moment | runtime check (`open()` returns `EACCES`) | compile-time derivation + runtime validation |
| Scope | coarse (files, sockets) | fine (individual capability tokens) |
| Passing | implicit (same uid means access) | explicit (capabilities must be passed) |
| After compromise | inherits all of the process's permissions | only the tokens that process holds |

### 13.3 Privacy

| Item | Status |
|---|---|
| Data collection | none (no code, nothing to collect with) |
| Telemetry | none (no code) |
| Network communication | none (no code) |
| User data | none |

**Planned privacy direction**: a capability-based model means "a program without a declared network capability cannot reach the network" — by design this is more proactive than "intercept with firewall rules".

### 13.4 Unverified security assumptions

The following assumptions are **not supported by any implementation or formal verification**; they are design intent only:

1. A capability list can cover all side effects without imposing an excessive annotation burden
2. Compile-time checks cannot be bypassed by any language construct (no `unsafe` equivalent)
3. A single-threaded message loop can express every necessary UI interaction, including long-running work
4. A usable application ecosystem can be built without any POSIX compatibility layer

**Assumption 4 is the most fragile**, see §15.2.

---

## 14. Compatibility

### 14.1 Target platform

| Platform | Status |
|---|---|
| arm64 native | 🟡 planned; specific hardware undecided |
| x86_64 | ⬜ not planned |
| RISC-V | ⬜ not planned |
| Virtualisation / emulation | 🟡 expected to run there first (QEMU etc.), undecided |

### 14.2 Software compatibility

| Category | Compatible |
|---|---|
| Linux binaries (ELF) | ❌ no |
| POSIX API | ❌ no |
| Windows PE | ❌ no |
| Existing GUI applications | ❌ no |
| Existing package formats | ❌ no |

**Explicit incompatibility is a design decision, not a temporary state.** See §5.4.

### 14.3 Version coupling with Serica

| Serica version | Taycho state |
|---|---|
| `0.0.1`, M8 (current: four targets compile) | Language prerequisite met; Taycho has not entered implementation |
| Historical M3 (monomorphisation + lowering to `.sir`) | Passed; no longer a stage boundary |
| M8 (four emitters connected) | **Compilation prerequisite met; no Taycho kernel code yet** |
| self-hosting complete | can start the self-sufficient toolchain |

**Taycho makes no commitment to support multiple Serica versions** — it tracks Serica's latest and keeps no compatibility matrix. Reason: Taycho is Serica's first real user, and its job is to **expose the language's problems**, not to accommodate its older versions.

### 14.4 Document compatibility

This README describes the **placeholder stage** prior to `0.0.1`. As soon as the repository contains its first line of code, §3, §12 and §15 must all be rewritten.

---

## 15. Known Issues and Limitations

### 15.1 Repository-level issues

| # | Issue | Impact | Status |
|---|---|---|---|
| 1 | **Zero code** | nothing about the design can be validated | expected at placeholder stage, but must be stated plainly |
| 2 | ~~Hard dependency on an immature Serica~~ | Serica M8 can compile; Taycho implementation has not started | language blocker removed |
| 3 | **`kernel/` and `src/kernel/` overlap** | structural confusion; `src/kernel/` is not even created | merge when implementation starts |
| 4 | **3 `.DS_Store` files committed, no `.gitignore`** | repository hygiene | to fix |
| 5 | ~~`spec/SERICA_LANG_SPEC.md` drifted from Serica's actual state~~ | Updated to the M8 baseline; the source of truth remains the Serica repository | fixed |
| 6 | **No version number, no tags** | cannot refer to "which version of Taycho" | expected at placeholder stage |

### 15.2 Structural risks (design level)

| # | Risk | Note |
|---|---|---|
| 1 | **No ecosystem** | no POSIX compatibility means no existing software runs. Whether a system survives without an ecosystem is an **unverified assumption** |
| 2 | **Performance ceiling of software rasterisation** | frame rate for CJK glyphs rendered by software rasterisation at modern resolutions is not estimated |
| 3 | **Annotation burden of capability declarations** | every function declares a capability list, which may take longer to write than the business logic. This cost is unverified |
| 4 | **Whether a single-threaded UI can carry long tasks** | a single-threaded message loop blocks the UI on expensive computation; the design relies on splitting via messages, but the granularity is undesigned |
| 5 | **Feasibility of sinking sync into the message layer** | sync ranks first among the design origins, but "how state changes at the message layer become mergeable" has no concrete mechanism yet |
| 6 | **Double bootstrap of language and system** | Serica needs to self-host and Taycho needs Serica; the interaction of the two bootstraps is undesigned |

### 15.3 Explicitly not done / not possible

| Item | Reason |
|---|---|
| Run existing Linux software | POSIX-incompatible (§5.4) |
| POSIX compatibility layer | conflicts with capability-based permission semantics |
| Multi-core parallelism | no concurrency primitives at the language level (§5.3) |
| GPU acceleration | the driver stack is unreadable |
| Dynamic kernel module loading | conflicts with "all code visible at build time" |
| Commercial support / SLA | single-developer research project |
| Timeline commitments | Taycho implementation slice is not defined; no commitment is given |

### 15.4 In one sentence

**This is a design manifesto, not a system.** Its entire value is to state clearly what "an operating system where every layer is readable and capability boundaries are written into the type system" means, and to expose — in the process of stating it — where that design will hit walls. **The wall list is §15.2, six items.** Serica can now produce four-target executables, but no Taycho implementation evidence has shortened that list.

---

## 16. Changelog

### Unreleased — placeholder stage (current)

**Documentation** (`git log`, 4 commits)

| Commit | Content |
|---|---|
| `665b382` | docs: add repository structure notes, Serica language spec document, kernel/graphics/tools directory READMEs |
| `1bc6e0d` | docs: correct Serica status and stage-gate wording |
| `5e23bca` | add English README and project introduction |
| `6ea1225` | create the Taycho system repository placeholder: project charter, system boundaries, Apache-2.0 + MIT layered licence |

**This round (README normalisation)**

- README rewritten to the 20-section specification, Chinese and English corresponding section by section (144 lines → this version)
- New "current state must read" block at the top with measured values: 11 files, 0 source files, 0 artifacts, 18 empty directories, no version, no release
- New §5 with 12 engineering trade-offs (including the history of `kernel/` vs `src/kernel/`)
- New §9 Configuration and §10 Modules and inter-layer reference rules (with binding force stated)
- New §12 Performance (explicitly "no data", plus the design's performance costs)
- New §13.4 with 4 unverified security assumptions and §15.2 with 6 structural risks
- New §15.1 with 6 repository-level issues (including `.DS_Store` and the drifted spec document)

### Version history

| Version | Status |
|---|---|
| (none) | placeholder stage, unversioned |

---

## 17. Roadmap

**Advance in dependency order; the next stage must not begin until the previous one passes its hard gate.** This is a constraint, not a suggestion.

| # | Stage | Content | Hard gate (condition to enter the next stage) | Status |
|---|---|---|---|---|
| **0** | **Serica prerequisite** | Serica's four emitters and toolchain take shape | Serica can compile a `.serica` file to a native executable | 🟢 prerequisite met (M8 four targets compile) |
| **1** | **Language matures** | Serica reaches its self-hosting fixed point; the temporary seed is deleted | the compiler can compile itself; the seed directory is gone | ⬜ not started (outside the Taycho repository) |
| **2** | **Minimal system core** | define boot, memory, capability boundaries and the message loop in Serica | boots to "output one character on screen", and that output passes a capability check | ⬜ not started |
| **3** | **Native graphics and text** | in-house window backend, glyph parsing and software rasterisation | can draw the first CJK glyph, replacing all transitional implementations | ⬜ not started |
| **4** | **Multi-device sync** | sink sync into system semantics rather than an application-level protocol | state changes in two instances converge automatically by the system | ⬜ not started |
| **5** | **Self-sufficient toolchain** | compiler, editor and package manager all hosted by Taycho itself | on Taycho, edit Taycho's code in Taycho's editor and recompile Taycho | ⬜ not started |

### On timelines

**There is no schedule, and none will be given.** Reason: stage 0's prerequisite is met, but Taycho has no implementation slice or boot artifact yet. Promising "a first bootable version in 2027" would be a commitment without evidence.

### What will not be done

| Not done | Reason |
|---|---|
| Write a C prototype "to get it running" | the prototype becomes the de facto standard and the Serica rewrite never happens (§5.1) |
| Provide a transitional POSIX layer | conflicts with the core claim (§5.4) |
| Build the GUI before the capability system | a permission model added later is no permission model (§2.1) |
| Open-source code early "to show progress" | without artifacts, code is only a draft and misleads others about usability |
| Promise to run existing software | explicitly incompatible (§14.2) |

---

## 18. Contributing

### 18.1 What is welcome at this stage

| Welcome | Not welcome |
|---|---|
| Pointing out which of the six structural risks in §15.2 is fatal | "when will it run" style pressure |
| Pointing out problems with the ordering of design origins (why sync ranks first) | suggestions to adopt Linux / POSIX / an existing graphics library |
| Pointing out concrete holes in the capability model (how to bypass compile-time checks) | PRs that only reword |
| Providing precedents and lessons from comparable systems (KeyKOS, seL4, Fuchsia) | proposals to prototype in C/Rust |
| Pointing out how `kernel/` and `src/kernel/` should be merged | demands for a schedule |

### 18.2 Process

1. **Read the six structural risks in §15.2 first.** Your idea is probably already listed there as an unverified assumption.
2. Open an issue stating: which item you are addressing, why it is a problem, and what you think should change.
3. Design-affecting changes update `docs/design/ARCHITECTURE.md` first, then this README.
4. **Implementation PRs are not accepted for now** — the language prerequisite is met, but Taycho still has no compilable system code and no agreed first implementation slice.

### 18.3 Commit message conventions

| Prefix | Purpose |
|---|---|
| `docs:` | documentation (the only currently valid type) |
| `design:` | architecture decision change (reason required) |
| `fix:` | correcting a factual error (e.g. a status description that does not match measurement) |

**This round**: Serica status updated from "lexer + parser" to M8 four-target compilation; `spec/SERICA_LANG_SPEC.md` synchronised; Taycho remains a zero-code placeholder.

---

## 19. Copyright and Licence

Copyright © 2026 星玖工作室 Ntarstudio. Licensed under Apache-2.0 / MIT.

**Layered licensing by directory**:

| Scope | Licence |
|---|---|
| Code (including future `src/`, `kernel/`, `graphics/`, `sync/`, `tools/`) | **Apache-2.0** |
| Documentation and design content (`README*`, `docs/`, `spec/`, per-directory `README.md`) | **MIT** |

Full texts in [LICENSE](./LICENSE) (Apache-2.0) and [LICENSE-MIT](./LICENSE-MIT); routing table in [LICENSING.md](./LICENSING.md).

**Project names, icons and trademarks are not licensed with the code.** 「太初」 and 「Taycho-OS」 are project names.

---

## 20. NOTICE Compliance

### 20.1 Third-party components

| Component | Status |
|---|---|
| Third-party runtime dependencies | **none** |
| Third-party build tools | **none** |
| Third-party graphics libraries | **none** |
| Prebuilt binaries | **none** |

This is a placeholder repository with no third-party dependencies introduced. Full statement in [NOTICE](./NOTICE).

### 20.2 Dependency-record discipline

The current text of `NOTICE`:

> Placeholder state: no third-party runtime dependency introduced; the dependency list will be recorded here as items are added.

**This is not "nothing to write for now", but "every introduction must edit this file".** Introducing any third-party component requires recording: component name, version, licence, purpose, whether it is distributed.

### 20.3 Relationship to existing systems

Taycho **does not contain, link against, or derive from** any existing operating system's code:

| System | Relationship |
|---|---|
| Linux | contains no Linux kernel code; uses no GPL code |
| BSD | contains no BSD code |
| seL4 / KeyKOS | design reference only; no code included |
| Fuchsia / Zircon | design reference only; no code included |
| X11 / Wayland / FreeType / Cairo / Skia | none included, none linked |

**"Design reference" and "code derivation" are two different things.** The former needs no licence; the latter does. This repository has only the former.

### 20.4 Trademarks

- 「太初」 is the official Chinese name of the project
- 「Taycho-OS」 is the English identifier, used only for the repository, packages, protocols and release channels where Chinese is unavailable
- No third-party trademark is used as a project identifier
- No algorithm or design patents are claimed

### 20.5 Redistribution requirements

1. Retain `LICENSE` (Apache-2.0), `LICENSE-MIT` and `NOTICE`
2. Retain the layered routing description in `LICENSING.md`
3. Note modifications where made (Apache-2.0 §4(b))
4. Do not imply the original author endorses the derivative
5. Record any third-party dependency individually in `NOTICE`

---

## Related Files

- Architecture design (kernel layering, module boundaries and boot flow): [`docs/design/ARCHITECTURE.md`](./docs/design/ARCHITECTURE.md)
- Licence layering and per-path routing (kernel / userland / docs): [`LICENSING.md`](./LICENSING.md)
- Third-party components and trademark notice: [`NOTICE`](./NOTICE)
- Chinese version: [`README.md`](./README.md)
- **Related projects**: Serica (行简) <https://github.com/ntars/Serica> — Taycho's only implementation language; M8 has met the compilation prerequisite; profile <https://github.com/ntars>
