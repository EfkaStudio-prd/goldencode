# Adaptive Lifecycle (5 Phase)

Effort mengikuti kompleksitas task, bukan template kaku.

## Fugu Mode (task trivial: typo, one-liner, boilerplate)
1 model. `Build -> Verify -> Done`.

## Ultra Mode (fitur / perubahan arsitektural / >2 file)
1. **Plan** — Scope, token budget, rollback plan.
2. **Design** — Arsitektur, DB schema, API contract.
3. **Build** — Implementasi Minimum Diff (Additive default).
4. **Verify** — Lint/unit test + E2E (Playwright) + security scan (Mimosa).
5. **Reflect** — Ekstrak pola, tulis ke `.goldencode/memory/`.

## Aturan transisi
- Dilarang lompat fase. Verify gagal = kembali ke Build, bukan lapor selesai.
- Plan/Design wajib untuk perubahan yang menyentuh >2 file atau DB schema.
