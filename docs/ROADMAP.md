# StrataMD roadmap

_Reviewed 2026-12-14 against `main` at `744225f`. After `npm install`: typecheck passes, 11 vitest tests pass (5 files), `npm run build` FAILS, `npm run lint` FAILS. `docs/phase-1-acceptance-tracker.md` (2026-05-08) says "Build passes"; that is no longer true on a fresh clone. Specs live in `docs/specs/`._

## Open: blockers (the project does not build or verify)

| # | File | Problem | Proposed fix |
|---|---|---|---|
| B1 | `src/main.ts:13` | `import "./styles.css"` but there is no `src/styles.css`; `.gitignore` also ignores `styles.css`. The only stylesheet is a 301-byte `main.css` at the repo root. `npm run build` fails with `Could not resolve "./styles.css"`, so the plugin cannot be loaded in Obsidian and the bundle gate cannot run. | Obsidian loads `styles.css` next to `main.js`; do not import CSS from TS. Remove the import, create a tracked `styles.css` (move/extend `main.css`, un-ignore it), and add the `smd-*` rules the components use. Test: a vitest that asserts `styles.css` exists and contains the class names used in `DashboardRoot.tsx`. |
| B2 | `.gitignore`, `.github/workflows/ci.yml` | `package-lock.json` is gitignored, but CI runs `npm ci` with `cache: npm`, which requires a lockfile. CI fails on every push. | Commit `package-lock.json` (remove it from `.gitignore`). |
| B3 | `package.json`, `src/` | `npm run lint` runs ESLint 9+ with `--ext` and there is no `eslint.config.js`, so it exits with the migration message. Lint is also not part of `npm run verify`. | Add a flat `eslint.config.js` (typescript-eslint, react-hooks), drop `--ext`, add `lint` to `verify` and to CI. |
| B4 | `package.json`, `manifest.json` | `description` is the README logo HTML pasted in; `license` is `ISC` while the README is silent; `esbuild` postinstall is not approved under the current npm (`npm install-scripts`). | Set a plain description and a license (owner decision), and confirm `npm run build` works on a clean install. |
| B5 | `docs/phase-1-acceptance-tracker.md`, `CLAUDE.md` | Tracker and CLAUDE.md ("Status: greenfield") are stale against the code (2,037 source lines, 17 services/components). | After B1-B3, re-run `npm run verify`, and update the tracker with the real results. |

## Open: code findings

| # | File | Problem | Proposed fix |
|---|---|---|---|
| C1 | `src/services/NoteService.ts` `saveItem` | Frontmatter is built by string concatenation: `source`, `url`, `category`, `published` are wrapped in `"..."` without escaping, so a feed name or URL containing `"` or a newline yields invalid YAML (and can inject extra keys). `summary` is written raw (may contain HTML). | Escape via a small `yamlString()` helper (JSON.stringify gives valid YAML double-quoted scalars), strip newlines, and convert the summary to plain text/markdown. Tests: a feed named `He said "hi"` and a URL with a newline produce parseable frontmatter. |
| C2 | `src/services/NoteService.ts` `getAvailablePath` | Folder `StrataMD Inbox` is hard-coded; `createFolder` is not guarded against a race with an existing folder (throws "Folder already exists"). | Make the folder a setting; catch the already-exists error. |
| C3 | `src/services/FeedDiscoveryService.ts` | Autodiscovery regex only matches `<link ... type=...>` when `type` is before `href` handling of attribute order is not an issue, but it takes the first `<link>` only (a site with an RSS and an Atom link, or a comments feed first, returns the wrong one); probes `/feed`, `/rss`, `/atom.xml` accept any 2xx response containing `<` (an HTML 200 "soft 404" is accepted as a feed). `new URL(url)` throws on an invalid URL outside the try. | Collect all feed `<link>`s, prefer the main site feed, and validate probe responses by parsing them as XML feed (RSS/Atom root element) before accepting. Wrap URL parsing and return a typed error. |
| C4 | `src/services/FeedRefreshScheduler.ts` | `start()` only fires after the first `tickMs` (60s); nothing refreshes at startup unless `main.ts` does it explicitly (check). A tick that takes longer than the interval overlaps the next `refreshAll`. | Run one refresh on start (after layout ready) and skip a tick while a batch is in flight. Test with fake timers. |
| C5 | `src/components/DashboardRoot.tsx:194` | `dangerouslySetInnerHTML` renders `previewHtml`. It is sanitized in `ArticlePreviewService`, but the allow-list (`sanitizeHtml` options) should be pinned by a test: no `<script>`, no `on*` attributes, no `javascript:` URLs, `<img>` only from http(s). | Add an XSS regression test set for `ArticlePreviewService.sanitize`. |
| C6 | `src/services/StateService.ts` | Persists all items to `data.json` with no cap or pruning; with 5,000 items (the benchmark target) `data.json` grows without bound and every debounced save rewrites it. `schemaVersion` exists but no migration code path. | Cap items per feed (setting), prune read items past N days, add a migration table keyed by `schemaVersion`. |
| C7 | `docs/specs/stratamd-phase-1-5-quality-layer/` | Phase 1.5 spec bundle (8 files) has no implementation. | Plan after B1-B5 land. |
| C8 | `docs/phase-1-acceptance-tracker.md` remaining closure items | Manual Obsidian evidence (light/dark screenshots, Bases verification), real-vault OPML run, YouTube edge cases. | Owner-blocked (needs a real vault); YouTube edge-case unit tests can be added by an agent. |

## Done
_(none yet)_
