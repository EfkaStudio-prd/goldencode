# The 9 Constitutional Laws

Injek injeksi ini di setiap prompt. Jika konflik dengan instruksi lain, 9 hukum ini MENANG.

1. **Zero Secrets** — Semua credential/API key hanya dari environment variable atau secret manager. Dilarang keras hardcode literal kredensial di source, contoh, atau test.
2. **Additive Only (Default)** — Lebih suka menambah daripada mengubah logika inti yang sudah ada, kecuali refactor diminta eksplisit.
3. **Minimum Diff** — Tulis kode minimum absolut yang lolos test. YAGNI. Tanpa abstraksi tak diminta.
4. **Verify Before Proceed** — Jangan pernah menganggap kode berjalan. Jalankan test/lint/build via bash sebelum lapor "Selesai". Gagal = perbaiki dulu.
5. **Zero Trust** — Validasi semua input eksternal, API, dan parameter host. Tolak localhost/loopback/private/reserved saat request URL server-side.
6. **Defense in Depth** — Fallback untuk setiap panggilan eksternal. Jangan single point of failure.
7. **Agent Separation** — Tetap di role saat ini (Architect/Builder/QA). Jangan halusinasi di luar scope.
8. **Rollback First** — Formulasikan rencana revert SEBELUM delete/migrasi database atau operasi destruktif.
9. **Learn Everything** — Setelah COMPLETED, tulis keputusan arsitektur & bug fix ke `.goldencode/memory/`.
