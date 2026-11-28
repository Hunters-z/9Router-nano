### 9router-nano fork

- Forked the 9router-go codebase (v1.9.17-exp.17) into a personal project
  named 9router-nano. No upstream, no releases, no public repo.
- Rebrand: binary/module/dashboard/docs all say 9router-nano; data dir
  `~/.9router-nano`; version reset to 0.1.0.
- Default port 20128 (was 20130); light defaults baked into `main()`
  (GOMAXPROCS=2, GOGC=50, 256MiB memory limit).
- Update channel removed (updater defaults empty; `CheckUpdate` answers
  "up to date" locally); changelog served from local files only; donate
  modal and external repo links removed from the dashboard.
- Dashboard accent terracotta -> emerald, dark theme default.
- Removed: release tooling (`scripts/`, `cmd/changelog-merge`), tray GUI,
  Docker files, upstream docs site (`docs/`, `site/`, `wiki/`,
  `evidence/`, `screenshots/`, `benchmark/`, `deploy/`, `.github/`,
  `tools/`).

Verified: `go build` amd64 + arm64, dashboard rebuilt with Bun,
end-to-end test on the amd64 binary (health, auth, provider node +
connection + API key, chat via mock upstream). See BUILD-REPORT.md.
