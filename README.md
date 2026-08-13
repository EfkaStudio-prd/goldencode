<div align="center">
  <h1>⚙️ Golden Code</h1>
  <p><strong>Fast, Efficient, & Powerful Engineering OS for Solo AI Developers</strong></p>
  <p>
    <a href="#-one-click-install"><img src="https://img.shields.io/badge/install-one--click-brightgreen" alt="One-Click Install"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License"></a>
  </p>
  <br>
</div>

**Golden Code** is a universal, zero-dependency Engineering OS that turns any AI coding harness (ZCode, Claude Code, OpenCode, Cursor, Cline) into a disciplined, token-efficient, self-improving virtual engineering team.

Built on **Anthropic's Agent Loops**, **Sakana AI's Fugu (Dynamic Orchestration)**, and the **EES Constitutional constraints**, Golden Code solves the biggest problems in modern AI development: context bloat, hallucination loops, and token bankruptcy.

## 🌟 Why Golden Code?

Most AI agents operate as chaotic juniors — reading too many files, hallucinating architectures, failing silently. Golden Code enforces senior-level engineering discipline natively.

| Feature | How It Works | Why It Matters |
|---|---|---|
| **🐡 Fugu Routing** | Routes tasks by complexity. Simple fix? 1 fast model. Complex feature? Manager plans (Gemini 1M ctx) → Builder codes (DeepSeek) → QA tests (Qwen). | Saves **70-80% on API costs** while increasing output quality. |
| **⚖️ The 9 Laws** | Constitutional invariants injected into every prompt (Verify Before Proceed, Zero Secrets, Minimum Diff). | Code is production-ready, secure, minimal by default. |
| **🔄 Closed-Loop Verification** | Agents forbidden from claiming "Done" without running linters, unit tests, or E2E tests (Playwright). | Eliminates the "LGTM" hallucination. |
| **🧠 Anti-LitM System** | Forbids full-repo ingestion. Enforces AST Repo-Mapping and Graph-native memory lookup. | Fixes "Lost-in-the-Middle" amnesia in 1M+ context windows. |
| **🧬 Self-Improving** | `Reflect` phase appends bug fixes + architectural decisions to local markdown memory after every task. | The agent never makes the same mistake twice. |

## 🏗️ Architecture

Golden Code cuts the bloat: 76 hypothetical agents → **8 Core Roles**, 356 skills → **5 Phases**.

### The 5-Phase Adaptive Lifecycle
1. **Plan:** Scope, token budget, rollback formulation.
2. **Design:** AST mapping, architecture, DB schema.
3. **Build:** Minimum Diff execution (Additive by default).
4. **Verify:** Hooks (Lint, Tests, Mimosa Security Scan).
5. **Reflect:** Compounding knowledge → `.goldencode/memory/`.

## 🚀 Installation (One-Click BMAD Method)

Zero packages. Pure markdown. Universal for any agent that reads workspace files.

**Method 1: Prompt Injection (Recommended)**
1. Open your AI Harness (ZCode, Claude Code, Cursor) in your project directory.
2. Copy the initialization prompt from [install-prompt.md](install-prompt.md).
3. Paste it. The agent autonomously builds the `.goldencode` OS in seconds.

**Method 2: Manual Clone**
```bash
git clone https://github.com/EfkaStudio-prd/goldencode.git temp-gc
mv temp-gc/.goldencode ./your-project/
mv temp-gc/AGENTS.md ./your-project/
rm -rf temp-gc
```

## 🛠️ Max Potential: ZCode + MCP (WSL)

- **GraphRAG MCP (Semantica/LightRAG):** Architectural recall, not naive vector search.
- **GitHub MCP:** Orchestrator reads issues, branches, codes, verifies, submits PRs autonomously.
- **BrowserOS Neo / Playwright:** `Verify` phase tests Web UI visually before reporting success.

## 📜 The Constitution (Sneak Peek)
Law #4: **Verify Before Proceed** — *Never assume code works. Run tests/lint/build. If it fails, fix it. Do not prompt the user until the verification loop turns green.*

---
*Designed for the Solo 10x Developer. Stop generating code. Start engineering systems.*
