# Changelog — 9router-nano

## [0.1.0] - 2026-11-26

### Added

- First build of 9router-nano, a personal fork of the 9router-go codebase.
- Default port 20128 (same as the original 9Router) — no `PORT` env needed.
- Light defaults baked into `main()`: `GOMAXPROCS=2`, `GOGC=50`, memory
  limit 256 MiB (env vars still win when set).
- Dashboard reskinned to the original 9Router look: dark theme by default,
  emerald accent, sidebar with Endpoint & Key / Providers / Usage / Quota
  Tracker / Settings, Usage page with KPI cards, provider topology and
  Recent Requests.
- Own data dir `~/.9router-nano` and database `9router-nano.db`, so it
  never collides with another gateway install on the same machine.

### Changed

- Project renamed to 9router-nano everywhere: binary, module path
  (`9router-nano/proxy`), dashboard strings, docs, version `0.1.0`.
- Client-config provider keys are now `9router-nano` (Codex, Pi, OpenCode).

### Removed

- Update channel: no version-manifest fetch, no GitHub Releases check,
  no external changelog fetch (dashboard and CLI report the local build).
- Donate modal and all links to external repos/groups in the dashboard.
- Release tooling, tray GUI, Docker files, and upstream docs site.
