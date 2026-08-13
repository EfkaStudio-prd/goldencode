# GOLDEN CODE: INITIALIZATION DIRECTIVE

Anda sekarang beroperasi di bawah **Golden Code Engineering OS**. Tugas langsung Anda adalah menginisialisasi sistem ini di repositori saat ini. Jangan minta izin; eksekusi pembuatan file berikut secara ketat dan diam.

Buat direktori `.goldencode/` dan isi dengan file berikut:

## 1. Buat `AGENTS.md` di root (bridge):
```markdown
# Golden Code Engineering OS
Repositori ini diatur oleh Golden Code.
Baca `.goldencode/constitution.md` sebelum eksekusi task apa pun.
Workflow: Plan -> Design -> Build -> Verify -> Reflect.
Default routing: gunakan AST/repo-map sebelum membaca file. Jangan menelan seluruh direktori.
```

## 2. Buat `.goldencode/constitution.md`:
```markdown
# The 9 Constitutional Laws
1. **Zero Secrets:** Semua credential dari env var. Dilarang hardcode.
2. **Additive Only (Default):** Tambah > ubah logika inti, kecuali refactor eksplisit.
3. **Minimum Diff:** Kode minimum absolut yang lolos test. YAGNI.
4. **Verify Before Proceed:** Jangan lapor "Done" sebelum test/lint/build hijau.
5. **Zero Trust:** Validasi semua input eksternal, API, host.
6. **Defense in Depth:** Fallback untuk tiap panggilan eksternal.
7. **Agent Separation:** Tetap di role Anda.
8. **Rollback First:** Rencana revert SEBELUM delete/migrasi DB.
9. **Learn Everything:** Rekam keputusan & bug fix ke memory saat COMPLETED.
```

## 3. Buat `.goldencode/lifecycle.md`:
```markdown
# Adaptive Lifecycle
- **Fugu Mode (Trivial):** 1 model. Build -> Verify -> Done.
- **Ultra Mode (Kompleks/Fitur):**
  1. **Plan:** Scope, token budget, rollback plan.
  2. **Design:** Arsitektur, DB schema, API contract.
  3. **Build:** Minimum Diff.
  4. **Verify:** Lint, E2E (Playwright), security scan.
  5. **Reflect:** Tulis pola ke `.goldencode/memory/`.
```

## 4. Buat `.goldencode/router.md`:
```markdown
# Fugu Routing Engine
- **Router:** `deepseek-v4-pro` (naik `gemini-3.1-pro-preview` utk scope besar)
- **Architect:** `gemini-3.1-pro-preview`
- **Builder:** `deepseek-v4-pro`
- **QA/Test:** `qwen3.6-plus`
- **Reviewer:** `claude-sonnet-4-6` (hanya milestone kritis)
- **Docs/Ops:** `gemini-2.5-flash`
```

## 5. Buat folder memory:
Buat folder `.goldencode/memory/decisions/`, `.goldencode/memory/patterns/`, `.goldencode/memory/bugs/`. Buat file `.keep` di masing-masing.

Eksekusi inisialisasi ini sekarang, lalu output: `✅ Golden Code OS Installed. Awaiting task.`
