### Theme toggle (dark/light)

- Theme switch is now a visible TopBar button (sun/moon) next to Search —
  it used to live only inside the Menu dropdown. The menu item stays and
  shares the same state, so the two cannot disagree.
- Light theme is the upstream warm-paper look: cream `#fdfaf6` background,
  white surfaces, emerald `#10b981` accent. Dark theme is the charcoal
  default, unchanged.
- The stored choice (`localStorage`, `9router-nano-theme`) is now applied
  by a small inline script in `index.html` before first paint, so a stored
  light choice no longer flashes dark on load — including on the login
  page, which has no TopBar.
- Removed the unused `ThemeToggle.svelte` component (a second, unwired
  implementation of the same toggle).

Verified: `bun run build` (tsc + vite + precompress) clean;
`svelte-check` 0 errors (baseline 0, 88 pre-existing warnings);
amd64 binary run + Playwright: toggle button present, click switches
`documentElement` class dark -> light, choice survives reload, Providers
page renders correctly in light mode, 0 page errors. See
`nano-dark.png`, `nano-light.png`, `nano-light-providers.png`.
