# 🚀 Delphi Superpowers

<div align="center">

**A complete software development methodology for Delphi AI coding agents, powered by composable skills.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Delphi](https://img.shields.io/badge/Delphi-Object%20Pascal-red?logo=delphi)](https://www.embarcadero.com/products/delphi)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-Ready-blue?logo=github)](https://github.com/features/copilot)
[![Cursor](https://img.shields.io/badge/Cursor-Rules-purple)](https://cursor.sh)
[![Claude](https://img.shields.io/badge/Claude-Code-brown?logo=anthropic)](https://claude.ai)
[![Gemini](https://img.shields.io/badge/Gemini-Skills-orange?logo=google)](https://gemini.google.com)
[![Kiro](https://img.shields.io/badge/Kiro-Steering-teal)](https://kiro.dev)

</div>

## Sponsorship

**[Inovefast](https://www.inovefast.com.br/) — Delphi/Lazarus components**

Integrations with payment platforms and services (Asaas, MercadoPago, Cielo, PagSeguro, D4sign, Webstore, MelhorEnvio, Groq)

**[i9DBTools](https://www.inovefast.com.br/i9dbTools/)**

Manage MySQL, PostgreSQL, Firebird and SQLite in one place, with AI to generate and explain SQL in natural language, optimize queries and create Brazilian fake data in seconds.

## 📋 Index

- [What is this project?](#-what-is-this-project)
- [Why use it?](#-why-use-it)
- [Supported AI Tools](#-supported-ai-tools)
- [Key Guidelines](#-key-guidelines-taught-to-ai)
- [Supported Frameworks](#libraries)
- [Kit Structure](#-kit-structure)
- [Quick Start](#-quick-start)
- [Examples](#-examples-of-good-practices)
- [Workflow and commands](#workflow-and-commands)
- [Run the discount example](#run-the-discount-example)
- [Contributions](#-contributions)

## 💡 What is this project?

Choose a skill for the problem in front of you. For a crash on form close, reproduce the fault, follow the worker lifetime and add a regression before changing the code. For a feature, start with design and test-driven development.

## 🤔 Why use it?

A service can raise the expected exception after writing invalid data. The [discount walkthrough](examples/workflow.md) shows how a fake writer reveals that defect.

## 🤖 Supported AI Tools

| Tool | Copy alongside AGENTS.md | Invocation |
|---|---|---|
| Codex | `.agents/skills/` | Use `$dsp-using-delphi-superpowers` with the feature request |
| Claude Code | `.claude/` | Use `/dsp:using-delphi-superpowers` or request the named skill |
| GitHub Copilot | `.github/copilot-instructions.md` | Ask chat to follow the named step |
| Cursor | `.cursor/rules/` | Attach the framework rule to chat |
| Gemini / Antigravity | `.gemini/skills/` | Ask for the named skill |
| Kiro | `.kiro/steering/` | Reference the steering document |
| Other assistants | `AGENTS.md` | Provide the workflow as context |

## 🌟 Key Guidelines Taught to AI

Keep form events thin, inject interfaces and protect unowned allocations immediately. Verify behavior with isolated DUnitX tests. Read the [full conventions](AGENTS.md).

<a id="libraries"></a>
## 🛠️ Supported Frameworks and Libraries

VCL, FMX, FireDAC, Firebird, PostgreSQL, MySQL, Horse, DMVCFramework, Dext, DevExpress, ACBr, IntraWeb and DUnitX.

## 📂 Kit Structure

- `AGENTS.md` contains Delphi standards and workflow instructions.
- `skills/` contains individual development procedures.
- `templates/` contains reusable feature documents.
- `examples/` contains Object Pascal examples and a walkthrough.
- `scripts/` contains local validation tools.

## ⚡ Quick Start

Download or clone delphi-superpowers. Copy `AGENTS.md`, `templates/` and the relevant directories from [supported tools](docs/supported-ai-tools.md) to the project root. Merge existing instructions manually. Keep the source checkout available for examples. No package manager or sibling checkout is required.

Alternatively run from the extracted kit in PowerShell.

```powershell
.\Install.ps1 -Target "C:\Projects\MyERP" -Agent All -WhatIf
.\Install.ps1 -Target "C:\Projects\MyERP" -Agent Codex
```

Choose Codex, Claude, Copilot, Cursor, Gemini, Antigravity, Kiro or All. The installer adds a marked instruction block to existing UTF-8 instruction files and preserves conflicting files. Review warnings and merge custom changes by hand. Reinstalling leaves existing blocks intact. For upgrades, compare the installed block with the current source before replacing it manually. Keep feature work separate from templates.

## 💡 Examples of Good Practices

> /dsp:using-delphi-superpowers Add an order discount with a maximum of 10%. Reject 11% before writing to FireDAC. Preserve the total for zero discount.

[Test the boundary with a fake](examples/workflow.md) and review the [service example](examples/service-pattern.pas).

## 🚫 AI Ignore / Context Checklist

Exclude credentials, IDE caches and compiled output. See the [context policy](docs/ai-ignore-strategy.md).

## 🤝 Contributions

Use English for code, comments, documentation and commits. Include a reproduction and test evidence. Run `.\scripts\Test-Kit.ps1` in a clean checkout. Original content uses the [MIT license](LICENSE).

## Workflow and commands

Keep the design, red and green test outcomes, review findings and verification in a feature note. Use the skills that match the requested work.

| Command alias | Natural language request | Example |
|---|---|---|
| `/dsp:using-delphi-superpowers` | Choose skills for a Delphi development request | For a crash on form close, investigate first, then review thread ownership. |
| `/dsp:brainstorming` | Explore Delphi design alternatives | Compare polling a worker snapshot with queuing progress callbacks to a VCL form. |
| `/dsp:writing-plans` | Break a Delphi design into tested steps | Test cancellation in a fake copier before adding the Cancel button. |
| `/dsp:executing-plans` | Execute an approved Delphi plan | Run the cancellation fixture before wiring the button. |
| `/dsp:test-driven-development` | Drive a behavior with DUnitX | Cancel_BeforeSecondFile_SkipsRemainingFiles checks the fake write count. |
| `/dsp:systematic-debugging` | Reproduce and diagnose a Delphi fault | Delay completion until after form close and check whether a callback retains a freed control. |
| `/dsp:memory-management` | Audit Delphi object ownership | Check whether an anonymous method stored by a service retains its own interface. |
| `/dsp:thread-safety` | Check VCL and FMX thread boundaries | Block a fake worker at a progress boundary and request shutdown. |
| `/dsp:database-development` | Design safe FireDAC changes | For Firebird use Open for INSERT RETURNING and check rollback after a failed stock update. |
| `/dsp:legacy-refactoring` | Restructure existing Delphi code safely | Move pricing out of btnSaveClick while preserving the event signature. |
| `/dsp:requesting-code-review` | Prepare a focused Delphi review | Review whether a failed write leaves the transaction active. |
| `/dsp:receiving-code-review` | Validate Delphi review findings | Check whether a claimed leak is already covered by a component owner. |
| `/dsp:verification-before-completion` | Verify Delphi delivery claims | A green console exit with zero executed tests leaves the feature pending. |
| `/dsp:finishing-development` | Prepare a Delphi change for delivery | Exclude generated DCUs and document the supported compiler target. |


[Worked example](examples/workflow.md) · [Methodology reference](https://github.com/obra/superpowers) · [Changelog](CHANGELOG.md)

[AI Ignore Strategy](docs/ai-ignore-strategy.md) · [Architecture](docs/architecture.md) · [Commands](docs/commands.md) · [Delphi Conventions](docs/delphi-conventions.md) · [FAQ](docs/faq.md) · [Getting Started](docs/getting-started.md) · [Installation](docs/installation.md) · [Supported AI Tools](docs/supported-ai-tools.md) · [Testing](docs/testing.md) · [Troubleshooting](docs/troubleshooting.md) · [Workflows](docs/workflows.md)

## Run the discount example

From a RAD Studio PowerShell session, run [Test-Example.ps1](scripts/Test-Example.ps1) from the repository root. It compiles the [DUnitX runner](examples/discount/DiscountTests.dpr) in a temporary directory and checks three acceptance IDs against a fresh NUnit XML report. The [test fixture](examples/discount/Discount.Tests.Orders.Service.pas) verifies the zero and maximum discounts and proves an invalid discount never reaches persistence.
