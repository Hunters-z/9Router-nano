# 9router-nano — BUILD REPORT

**Versi:** 0.1.0 · **Tanggal build:** 2026-11-26 · **Status: SEMUA TES LULUS**

Fork ringan dari 9router-go (luqman-v1, v1.9.17-exp.17, commit `cdffd85`).
Dibangun dari source di `~/workspace/9router-go-lite-src` — clone upstream TIDAK diubah.
Repo ini: git lokal fresh, tanpa remote, tidak pernah di-push / di-publish.

## Binary

| Binary | Ukuran | SHA-256 |
|---|---|---|
| `9router-nano-linux-amd64` | 52.039.840 byte (~49,6 MiB) | `632e930ebb853b49f0983eb7e82759dbdb5198205d8e5a176fb4dd30e58d14c1` |
| `9router-nano-linux-arm64` | 48.431.264 byte (~46,2 MiB) | `1685986b943259a916a4b669e7cc811d328e8750954c2901b43f2711d675281e` |

Build: `CGO_ENABLED=0`, `-ldflags "-s -w -X 9router-nano/proxy/internal/updater.CurrentVersion=0.1.0"`,
`-trimpath`, `GOAMD64=v1` (amd64). Static, stripped. Dashboard Svelte ter-embed (`web/dist`, 5,0 MB).

Perbandingan dengan lite lama: arm64 47 MB → **48,4 MB** (+1,4 MB), amd64 50 MB → **52,0 MB**
(+2 MB). Kenaikan kecil; penyebab pasti tidak ditelusuri (dist dashboard sama 5,0 MB).

## RAM

Diukur pada binary amd64 di VM (proses server saja, `ps RSS`):

| Kondisi | RSS |
|---|---|
| Idle (baru jalan, sudah login + node dibuat) | **44.224 KB ≈ 43,2 MiB** |
| Setelah 1 chat via mock upstream | **46.572 KB ≈ 45,5 MiB** |

Lite lama: ~45 MB idle. **Setara — tidak lebih boros.**

## Yang diubah

### 1. Rebrand total → 9router-nano
- Module Go `9router/proxy` → `9router-nano/proxy` (943 file), `cmd/9router-go` → `cmd/9router-nano`,
  binary name `9router-nano`, Makefile `BINARY_NAME`, `VERSION` → `0.1.0`, `version.json` ditulis ulang
  (`latestVersion: 0.1.0`, `downloadUrl: ""`).
- `README.md` + `CHANGELOG.md` ditulis ulang sebagai nano (v0.1.0 saja); fragment baru
  `.changes/1-9router-nano-fork.md`.
- Dashboard: `9router-go` → `9router-nano` di `web/src`, `web/index.html`, manifest; judul
  `9router-nano - High-Throughput AI Gateway`.
- **Update-check dimatikan total:** `internal/updater/updater.go` — `CurrentVersion = "0.1.0"`,
  `DefaultUpdateURL = ""`, `DefaultGitHubRepo = ""`; `CheckUpdate` mengembalikan "up to date" lokal
  tanpa network. `web/src/api/client.ts::getChangelog` tidak lagi fetch ke GitHub (luqman-v1 maupun
  decolua) — hanya `/api/changelog` lokal. `internal/handlers/chat/chat.go::HandleChangelog` juga
  tanpa fallback remote. Semua anchor GitHub di `ChangelogModal.svelte` dihapus; modal Donate +
  `TELEGRAM_GROUP_URL` + item menu Donate di `TopBar.svelte` dihapus; `SkillsView.svelte` tidak lagi
  merujuk repo GitHub (skill docs lokal `skills/<id>/SKILL.md`, kartu "More on GitHub" dihapus);
  email contoh `luqman.hakim@gmail.com` → `nano@example.com`; nama fixture tes → "Nano Tester".
- Data dir `~/.9router` → `~/.9router-nano`, DB `9router.db` → `9router-nano.db`;
  kunci client-config (Codex/Pi/OpenCode) + nama klien ACP → `"9router-nano"`.
- **LICENSE dipertahankan 100% utuh (MIT, Copyright 2026 Luqmanul Hakim).**

### 2. Patch ringan (di code, bukan launcher)
- **Default port 20130 → 20128** (port asli 9Router): `internal/config/config.go`,
  `internal/daemon/daemon.go`, `internal/handlers/dashboard/tunnel.go`,
  `cmd/9router-nano/daemon_cmd.go`, `web/vite.config.ts`, `web/src/App.svelte`, plus semua fallback
  origin `20130` di komponen web (`CliToolConfigForm`, `HermesToolCard`, `ProviderDetailView`,
  `MediaProviderDetail`, `SttExampleCard`, `TtsExampleCard`, `EndpointView`, `CliToolsView`).
  Server dites jalan di `:20128` **tanpa env `PORT`**.
- **Default ringan di-bake di `main()`** (`cmd/9router-nano/main.go`): `GOMAXPROCS=2`,
  `GOGC=50`, memory limit 256 MiB — masing-masing hanya bila env terkait (`GOMAXPROCS`/`GOGC`/
  `GOMEMLIMIT`) tidak diset; env operator selalu menang.
- Hanya binary server yang di-build (bukan tray GUI).

### 3. Reskin dashboard (mirip 9Router asli, restyle — bukan tulis ulang)
- Dark theme sudah default di upstream dan dipertahankan (`ThemeToggle` default `'dark'`,
  `index.html class="dark"`).
- Warna brand terracotta `#E56A4A` → emerald `#10B981` (skala 50–900 lengkap di
  `web/src/index.css`, `--color-primary: #10b981`, hover `#059669`; selection color di
  `web/index.html` ikut diubah).
- Layout asli 9Router sudah ada di upstream dan dipertahankan: sidebar kiri (Endpoint & Key,
  Providers, Usage, Quota Tracker, Settings), halaman Usage dengan 4 kartu metrik
  (Total Requests, Input Tokens, Output Tokens, Est. Cost) + grafik node provider
  (`ProviderTopologyCard`) + panel Recent Requests.
- Semua fungsi + API call tetap jalan (login, tambah Provider Node, tambah Connection, buat API key,
  lihat Usage) — diverifikasi lewat API di bawah.

### 4. Pembersihan repo
Dihapus: `docs/`, `site/`, `wiki/`, `evidence/`, `screenshots/`, `benchmark/`, `deploy/`,
`.github/`, `tools/`, `install.sh`, `install-noavx.sh`, `install.ps1`, `Dockerfile`,
`docker-compose.yml`, `cmd/9router-tray/`, `cmd/changelog-merge/`, `scripts/` root.
Repo 56 MB → 35 MB (sebelum `node_modules` + `dist` + binary). `skills/` (44 KB, docs API) dipertahankan.
`AGENTS.md` repo diperbarui (brand Emerald, port 20128, DB `~/.9router-nano/db/data.sqlite`).

## Hasil tes (binary amd64, 2026-11-26 ~16:02–16:04 WIB)

Mock upstream: server Python lokal `127.0.0.1:11435`, endpoint OpenAI-compatible
(`/chat/completions` + `/v1/models`), jawaban tetap.

| # | Tes | Hasil |
|---|---|---|
| 1 | `GET /health` | **200** |
| 2 | `GET /v1/models` tanpa key | **401 `invalid_api_key`** |
| 3 | Dashboard `/` | **200**, title `9router-nano - High-Throughput AI Gateway`, 0× `luqman`/`9router-go` di HTML |
| 4 | JS bundle yang di-serve (`/assets/index-*.js`) | **0× `luqman`/`9router-go`** |
| 5 | `web/dist` (hasil build terakhir) | **0× `luqman`, 0× `9router-go`, 0× `20130`** |
| 6 | Login dashboard `POST /api/auth/login` password `123456` | **200 `{"success":true}`** |
| 7 | Buat Provider Node (`mock`, prefix `mock`, `http://127.0.0.1:11435`) | **201**, id `openai-compatible-chat-0c916f13-…` |
| 8 | Buat Connection (apiKey `test-key`, defaultModel `mock-model`) | **200**, id `8cd03fdb-…` |
| 9 | Buat API key (`nano-test-key-123`) | **200** |
| 10 | `GET /v1/models` dengan key | **200**, `mock/mock-model` terdaftar |
| 11 | `POST /v1/chat/completions` model `mock/mock-model` | **200** — jawaban mock kembali utuh: *"Halo dari mock upstream! Kamu bilang: Halo, siapa kamu? (via 9router-nano)"* |
| 12 | `9router-nano version` (update-check inert) | **0.1.0, "App is up to date."**, tanpa network |
| 13 | `svelte-check` (langsung, bukan via ratchet — lihat catatan) | **0 ERRORS** (88 WARNING a11y yang sudah ada sebelumnya; baseline `totalErrors: 0` terpenuhi) |
| 14 | `go build ./...` + `bun run build` | **keduanya exit 0**; `web/dist` 5,0 MB (JS 1.662,85 KB / 316 KB brotli, CSS 123,32 KB) |

## Yang belum / tidak dilakukan

- **Binary arm64 BELUM pernah dijalankan** — hanya amd64 yang dites. Belum ada HP/Termux untuk
  menguji `9router-nano-linux-arm64`. Kalau error di Termux, kirim log-nya.
- `GET /dashboard` mengembalikan **302** (redirect); entry dashboard yang dites dan jalan adalah
  `/` (200). Redirect ini tidak ditelusuri lebih jauh.
- URL `raw.githubusercontent.com/NousResearch/hermes-agent/…install.sh` **masih ada** di bundle
  dashboard — itu hint install Hermes Agent bawaan upstream (pihak ketiga, bukan Luqman), bukan
  channel update; sengaja dibiarkan apa adanya.
- `web/src/api/client.test.ts` masih memakai `localhost:20130` sebagai URL callback fixture di tes
  unit — file tes saja, tidak ikut ter-build ke produk.
- `make vet-svelte` (ratchet) **gagal jalan di VM ini** karena script-nya memanggil `bunx`, dan
  `bunx` tidak ada di environment (`/opt/hatch-image/bin/bun` saja). Sebagai gantinya
  `svelte-check` dijalankan langsung dari `node_modules/.bin/svelte-check` → 0 errors.
  Catatan: saat pertama kali dijalankan, svelte-check menemukan 2 error nyata di `SkillsView.svelte`
  (referensi `githubRepoUrl`/`branch` yang tertinggal) — sudah diperbaiki, kartu "More on GitHub"
  dihapus, lalu rebuild.
- `gofmt -l` masih mendaftar 6 file yang sama seperti di upstream (sudah tidak rapi sejak awal,
  dibiarkan): `usage_antigravity_hydrogen_test.go`, `usage_throttle_test.go`,
  `model_test_ping_kind_test.go`, `antigravity.go`, `freebuff_session.go`, `lease_test.go`.
- Gate e2e `web/e2e/` tidak dijalankan.
- `/v1/models` juga menampilkan model bawaan upstream dari provider gratis (`gweb/*`, `oc/*`) di
  samping provider yang dikonfigurasi — perilaku bawaan upstream, bukan tambahan nano.
- **Tidak dibuat tarball paket, tidak di-upload ke mana pun, tidak di-publish** (sesuai aturan tugas).
  Semua hasil hanya di workspace lokal `~/workspace/9router-nano/`.
- Kredensial provider tetap plaintext bila `ROUTER_MASTER_KEY` tidak diset (sama seperti upstream);
  jangan expose port 20128 ke internet.

## File kunci

- `9router-nano-linux-amd64`, `9router-nano-linux-arm64` — binary hasil build
- `cmd/9router-nano/main.go` — default ringan + nama binary
- `internal/config/config.go`, `internal/daemon/daemon.go`,
  `internal/handlers/dashboard/tunnel.go` — default port 20128 + data dir `.9router-nano`
- `internal/updater/updater.go` — update-check inert
- `internal/handlers/chat/chat.go` — changelog lokal saja
- `web/src/index.css`, `web/index.html` — reskin emerald + dark default
- `web/src/api/client.ts`, `web/src/components/TopBar.svelte`,
  `web/src/components/ChangelogModal.svelte`, `web/src/components/SkillsView.svelte` — rebrand UI
- `web/dist/` — dashboard hasil build terakhir (ter-embed di binary)
- `README.md`, `CHANGELOG.md`, `.changes/1-9router-nano-fork.md`, `VERSION`, `version.json`
