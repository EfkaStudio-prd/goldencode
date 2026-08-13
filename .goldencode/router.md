# Fugu Routing Engine

Map task → role → model agar token tidak terbuang. Router/klasifikasi berjalan DULUAN di tiap task.

## Routing default
| Role | Model | Kapan |
|---|---|---|
| **Router/Orchestrator** | `deepseek-v4-pro` (naik `gemini-3.1-pro-preview` utk scope besar) | Klasifikasi task pertama |
| **Architect (Design)** | `gemini-3.1-pro-preview` | Brainstorm, PRD, arsitektur, DB schema |
| **Builder (Code)** | `deepseek-v4-pro` | Implementasi volume tinggi |
| **QA/Test** | `qwen3.6-plus` | Unit/integration test, edge case |
| **Reviewer** | `claude-sonnet-4-6` | HANYA review milestone/merge kritis |
| **Debug** | `deepseek-v4-flash` → `gemini-2.5-pro` | Triage murah dulu, escalate kalau stuck |
| **Docs/Ops** | `gemini-2.5-flash` | README, CI-CD, deploy script |

## Aturan anti-boros
- Jangan pakai Opus/Pro untuk linting, format, boilerplate.
- Default worker = `deepseek-v4-pro`. Naik ke frontier hanya di titik keputusan kritis.
- Backup otomatis: SumoPod → Kiro free (via 9Router auto-fallback).
