<div align="center">

<img src="assets/branding/pacior-logo.svg" width="112" height="112" alt="Pacior Code Logo" />

# Pacior Code

**Autonomous AI Coding Agent powered by TrueFoundry's TrueForge Harness & Cline IDE Architecture**

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-2563EB?style=for-the-badge)](./LICENSE)
[![Node.js >= 22](https://img.shields.io/badge/Node.js-%E2%89%A522.0-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org)
[![Bun >= 1.2](https://img.shields.io/badge/Bun-%E2%89%A51.2-FBF0DF?style=for-the-badge&logo=bun&logoColor=black)](https://bun.sh)
[![Python >= 3.10](https://img.shields.io/badge/Python-%E2%89%A53.10-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![TrueForge Runtime](https://img.shields.io/badge/TrueForge-v0.185.1-7C3AED?style=for-the-badge)](http://localhost:8790)
[![MCP](https://img.shields.io/badge/MCP-Streamable_HTTP-0F172A?style=for-the-badge)](#architecture)

*IIT Bombay Forge-a-thon 2026 Submission — Built by Team Hackuna Matata*

[Overview](#overview) •
[Capabilities](#core-capabilities) •
[Architecture](#architecture) •
[Quick Start](#quick-start) •
[Configuration](#model-configuration--zero-secrets-policy) •
[Scorecard](#evaluation-scorecard) •
[Team](#team)

</div>

---

## Overview

**Pacior Code** is an autonomous software engineering agent that pairs the **TrueForge Agent Runtime (`v0.185.1`)** with a rich **VS Code Extension IDE Host**. It delegates model streaming, turn management, tool approvals, and context compaction to TrueForge over Server-Sent Events (SSE), while exposing full IDE and filesystem capabilities through a local **Streamable HTTP Model Context Protocol (MCP)** server.

Instead of interrupting developers on every single file edit, Pacior Code executes autonomously with AST-guided context assembly, resilient multi-model failover, and an intuitive **post-task hunk diff review** right inside VS Code.

---

## Core Capabilities

| Capability | Component | What It Does |
| :--- | :--- | :--- |
| **TrueForge Native Agent Loop** | `TrueForgeSessionHost.ts` | Streams all model turns, SSE events, and tool approvals through TrueForge (`http://localhost:8790`). |
| **Full Editor MCP Server** | `WorkspaceMcpServer.ts` | Exposes `read_files`, `editor`, `write_to_file`, `run_commands`, `list_files`, `search_files`, and `assemble_context` over `127.0.0.1`. |
| **PACIOR AST Context Engine** | `PaciorContextEngine.ts` & `pacior_ast_analyzer.py` | Slices structural AST dependency graphs and ranks symbols with IDF lexical scoring within a strict token budget. |
| **Automatic Context Compaction** | `agent.pacior.yaml` | Calibrated at `18,000` input tokens (`contextManagement.compaction`) to prevent prompt bloat (~200k–300k total tokens/task). |
| **Dynamic Model Failover** | `shiftToNextAvailableModel()` | Detects `429` rate limits or provider failures, shifts seamlessly to the next configured model, and resumes without losing edits. |
| **Post-Task Diff Review** | `PaciorDiffReviewManager.ts` & `PostTaskDiffReviewBar.tsx` | Provides non-blocking execution followed by in-editor hunk CodeLenses (`✓Accept \| ✕Reject`) and a chat review summary. |

---

## Architecture

```mermaid
flowchart LR
    subgraph IDE["VS Code IDE Host"]
        UI["Pacior Chat UI (React 18 / Vite)"]
        DIFF["PostTaskDiffReviewBar & CodeLenses"]
        HOST["TrueForgeSessionHost.ts"]
        MCP["WorkspaceMcpServer.ts (127.0.0.1)"]
        UI --> HOST
        HOST --> DIFF
    end

    subgraph TF["TrueForge Agent Harness (Port 8790)"]
        LOOP["Agent Loop (agent.pacior.yaml)\nCompaction @ 18k tokens | Iter Limit: 80"]
        ROUTER["Dynamic Model Failover & Approvals"]
        LOOP <--> ROUTER
    end

    HOST <-- "HTTP / SSE" --> LOOP
    LOOP -- "Streamable HTTP MCP Tool Calls" --> MCP
```

### Key Architectural Replacements from Upstream Cline

| Upstream Cline Component | Replaced / Integrated With | Role |
| :--- | :--- | :--- |
| `Cline.ts` monolithic loop | `TrueForgeSessionHost.ts` | Delegates turn streaming, session state, and compaction to TrueForge. |
| In-process filesystem & shell tools | `WorkspaceMcpServer.ts` | Exposes workspace operations as standard Streamable HTTP MCP tools. |
| Modal per-edit diff approvals | `PaciorDiffReviewManager.ts` & `PostTaskDiffReviewBar.tsx` | Enables uninterrupted autonomous execution with post-task hunk review. |
| Naive grep/file context | `PaciorContextEngine.ts` & `pacior_ast_analyzer.py` | Provides AST structural dependency slicing and explainable context cards. |

---

## Quick Start

### Prerequisites

- **Node.js** `>= 22.0.0` ([nodejs.org](https://nodejs.org))
- **Bun** `>= 1.2.0` ([bun.sh](https://bun.sh))
- **Python** `>= 3.10` (for AST analysis & `pytest` verification)
- **VS Code** installed with `code` available on `PATH`

### Option A: Turnkey Windows Launchers

```bash
git clone https://github.com/HAFIZ-HAASHIM/Pacior-code.git
cd Pacior-code
```

| Script | Purpose |
| :--- | :--- |
| `setup.bat` | Turnkey launcher: clones `pallets/flask` (`v3.1.3`), builds the extension, starts TrueForge (`ALLOW_OUTBOUND=true`), opens `http://localhost:8790`, and launches VS Code. |
| `run-trueforge.bat` | Starts the TrueForge agent server on port `8790` with outbound network access enabled and opens the dashboard. |
| `run-extension.bat` | Ensures the `Flask Practice` evaluation workspace exists and opens VS Code with the Pacior Code extension loaded. |

### Option B: Step-by-Step Manual Setup (macOS / Linux / Windows)

1. **Install dependencies and build the SDK:**
   ```bash
   bun install
   bun run build:sdk
   ```

2. **Build the VS Code extension and React webview:**
   ```bash
   bun --cwd apps/vscode build:webview
   bun --cwd apps/vscode esbuild.mjs --production
   ```

3. **Start the TrueForge Agent Harness** (outbound network access must be enabled):
   - **Linux / macOS:**
     ```bash
     NETWORK_POLICY_ENABLED=false ALLOW_OUTBOUND=true npx @truefoundry/trueforge
     ```
   - **Windows (PowerShell):**
     ```powershell
     $env:NETWORK_POLICY_ENABLED="false"; $env:ALLOW_OUTBOUND="true"; npx @truefoundry/trueforge
     ```
   - **Windows (CMD):**
     ```cmd
     set NETWORK_POLICY_ENABLED=false&& set ALLOW_OUTBOUND=true&& npx @truefoundry/trueforge
     ```

4. **Configure your LLM provider** in the TrueForge dashboard at **`http://localhost:8790`** (**Settings → Models**).

5. **Launch VS Code with the extension:**
   ```bash
   code --extensionDevelopmentPath="apps/vscode" "path/to/your/workspace"
   ```
   Click the **Pacior Code** icon in the VS Code Activity Bar to start coding.

---

## Model Configuration & Zero-Secrets Policy

> **Zero Secrets Guarantee:** This repository contains **no hardcoded API keys, tokens, or credentials**. All model access is routed through TrueForge using user-supplied credentials.

1. **TrueForge Web UI (Recommended):** Start TrueForge and add your provider key under **Settings → Models** at `http://localhost:8790`.
2. **Environment Variables:** Copy the template and add your keys locally (`.env` is gitignored):
   ```bash
   cp .env.example .env
   ```
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   OPENROUTER_API_KEY=your_openrouter_api_key_here
   ANTHROPIC_API_KEY=your_anthropic_api_key_here
   OPENAI_API_KEY=your_openai_api_key_here
   ```
3. **YAML Reference:** See [`models.config.example.yaml`](./models.config.example.yaml) and [`agent.pacior.yaml`](./agent.pacior.yaml) for full model routing and agent configuration schemas.

---

## Evaluation Scorecard

| Criterion | Focus | Implementation Highlights |
| :--- | :--- | :--- |
| **A1** | Inline Edit & Human-in-the-Loop | All model turns run on TrueForge (`http://localhost:8790`); `tool.approval_required` pauses for approval when auto-approval is OFF. |
| **A2** | Explainable Agent Context | `PaciorContextEngine.ts` uses AST parsing & IDF ranking within a 900-token budget and renders an explainability card in chat. |
| **A3** | Streaming & Auto-Compaction | `contextManagement.compaction` in `agent.pacior.yaml` triggers at `18,000` tokens, keeping tasks lean (~200k–300k tokens). |
| **B1** | Context Assembly & Recovery | `shiftToNextAvailableModel()` switches models seamlessly on `429` or provider errors without restarting or duplicating UI cards. |
| **B2** | Post-Task Diff Safety | `PaciorDiffReviewManager.ts` renders in-editor hunk CodeLenses (`✓Accept \| ✕Reject`) plus a summary review footer. |
| **B3** | Rate-Limit Resilience | Paced MCP tool calls (`1,200ms` delay) prevent RPM spikes while preserving all workspace edits across retries. |
| **B4** | TrueForge Integration Depth | Runs natively on the local TrueForge daemon with MCP tools, human-approved calls, deferred loading, and visible compaction. |
| **C1** | Demo Video (`03:56`) | [Watch Demo on YouTube](https://youtu.be/08m6h5bHbS0?is=rmNmpkpnni00zo_e) |
| **C2** | Technical Write-Up (3 Pages) | [View Write-Up PDF](https://drive.google.com/file/d/1TPpWoX0aznPkzo8twnTXxYzeMkeFqbFo/view?usp=sharing) · [`TrueForge_Pacior_Project_Documentation.pdf`](./TrueForge_Pacior_Project_Documentation.pdf) |

---

## Fork Attribution

Pacior Code is built as an open-source integration on top of **Cline**:

- **Upstream Repository:** [`cline/cline`](https://github.com/cline/cline)
- **Base Upstream Commit:** `5413dc180c10700ce2e26547ab75991360dd0486`
- **Active Working Branch:** `feat/trueforge-integration`
- **License:** Apache 2.0 (preserved in [`LICENSE`](./LICENSE))

---

## Team

**Team Hackuna Matata**

| Member | Email | GitHub |
| :--- | :--- | :--- |
| **Muhammad Haashim** | `haashimmuhammad7@gmail.com` | [@HAFIZ-HAASHIM](https://github.com/HAFIZ-HAASHIM) |
| **Mohammed Rifaz** | `mohammedrifaz0192@gmail.com` | [@MuhammedRifaz](https://github.com/MuhammedRifaz) |
| **Muaiz Hassan** | `muaizhassan07@gmail.com` | [@Muaizhassan](https://github.com/Muaizhassan) |
| **Muhammed Rafil** | `rafilmuhammed94@gmail.com` | [@rafilverse](https://github.com/rafilverse) |
| **Aboobakker Siddiq** | `aboobakkersiddiq82@gmail.com` | [@siddiq-malik](https://github.com/siddiq-malik) |

---

## Additional Documentation

- [`CHANGELOG.md`](./CHANGELOG.md) — Release history and integration milestones
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — Contribution guidelines
- [`SECURITY.md`](./SECURITY.md) — Security reporting policy
- [`TRUEFORGE_COMPLETE_DATA_DOSSIER.md`](./TRUEFORGE_COMPLETE_DATA_DOSSIER.md) — Detailed engineering dossier

## License

Licensed under the **Apache License 2.0**. See [`LICENSE`](./LICENSE) for the full text.
