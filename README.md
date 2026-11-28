# 9router-nano

Personal fork of a high-throughput AI gateway in Go — an OpenAI-compatible
router with a built-in dashboard. One static binary, no Node.js at runtime,
SQLite storage, dashboard embedded.

> Forked from the 9router-go codebase (MIT, see `LICENSE`). This build is a
> personal project: rebranded, slimmed down, and reskinned. It has **no
> update channel** — it never checks any GitHub repo for updates.

## Quick start

```bash
# Build (needs Go 1.27+ and Bun for the dashboard)
bun run build --cwd web        # or: make web-build
CGO_ENABLED=0 go build -trimpath -ldflags "-s -w" -o 9router-nano ./cmd/9router-nano/

# Run (default port 20128, data in ~/.9router-nano)
./9router-nano
```

Open the dashboard at `http://127.0.0.1:20128`. First login password is
`123456` — change it in Settings.

## Setup in the dashboard

1. **Provider Node** — add an OpenAI-compatible provider, note its prefix.
2. **Connection** — add an active connection under that node (your provider
   API key). Without it, chat returns `502 no active connections`.
3. **API Keys** — create one client key; point your tools at
   `http://127.0.0.1:20128/v1` with that key, model `prefix/model`.

## Defaults baked in (light)

- Default port **20128** (same as the original 9Router).
- `GOMAXPROCS=2`, `GOGC=50`, memory limit `256MiB` — baked into `main()`,
  still overridable with env vars (`GOMAXPROCS`, `GOGC`, `GOMEMLIMIT`).
- Static binary (`CGO_ENABLED=0`, `-s -w`, `-trimpath`).
- No update checks, no external fetches: the dashboard loads everything
  from the gateway itself.

## What is in this repo

- `cmd/9router-nano/` — the server binary (CLI + daemon + API + proxy).
- `internal/` — proxy, providers, dashboard handlers, SQLite layer.
- `web/` — Svelte 5 dashboard (dark theme, emerald accent), embedded
  into the binary via `web/embed.go`.
- `skills/` — API skill docs for AI clients.

## Differences from the upstream codebase

- Name, binary, data dir (`~/.9router-nano`), and dashboard branding are
  `9router-nano` throughout.
- Update channel removed: `CheckUpdate` reports "up to date" locally and
  never dials a release server; the dashboard changelog comes only from
  the local `CHANGELOG.md`.
- Dashboard accent changed from terracotta to emerald; dark theme default.
- Theme toggle (dark/light) as a visible TopBar button — it used to live
  only inside the Menu dropdown. Light theme is the upstream warm-paper
  look (`#fdfaf6` cream + white surfaces, emerald `#10b981` accent);
  dark is the charcoal default. The choice is stored in `localStorage`
  (`9router-nano-theme`) and applied before first paint.
- Release tooling (`scripts/`, `cmd/changelog-merge`, tray GUI, Docker
  files, upstream docs site) removed — this fork is built and run locally.
