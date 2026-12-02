# Agents

This is the local project AGENTS.md for the JellySort repository.

Use this file as the project handbook. Keep it compact and practical. Update existing sections when new related learning is added. Do not turn this file into a dated chat log.

## Skills

No jellysort skill is installed in this environment yet — do not try to load one. The repo-root `SKILL.md` that used to describe one was a stale, unfinished template (unfilled `{{PLACEHOLDER}}` values, old REST-only workflow) and has been removed. The service is MCP-first (JSON-RPC 2.0 on port 18328) with legacy REST scan endpoints still present for compatibility.

## Commands

- Test: python3 -m pytest tests/
- Rebuild after source changes: docker compose build && docker compose restart
- Note: on hosts without the compose plugin, `.:/app` is bind-mounted into the container, so host edits are live and `docker restart jellysort` alone picks them up (no rebuild needed). Verify with `docker exec jellysort grep -c <marker> /app/<file>` after restart.
- Web UI: enabled via WEB_UI_ENABLED=true in .env, served on the MCP port (single port)
- MCP API: port 18328 (external), 18327 (internal). The Web UI is mounted at `/` on the same server, so UI (``/``, `/settings`, `/api/*`) and MCP (`/mcp`) all share port 18328.
- Domain is dynamic — do not hardcode `localhost` or `10.69.1.164`. Discover at runtime: `docker ps` shows `0.0.0.0:18328->18327/tcp`, `docker inspect jellysort` for IP, or `cat .env` for `JELLYFIN_BASE_URL` host. Prefer `docker exec jellysort curl http://127.0.0.1:18327/mcp` (container-internal) or `curl http://<discovered-host>:18328/mcp` for MCP; never assume a fixed host.

## Project Structure

- app/core/config.py: settings and config models
- app/core/logging.py: logging setup
- app/core/auth.py: MCP auth dependency (require_mcp_auth, JELLYSORT_MCP_TOKEN as single admin token; MCP_DEFAULT_TOKEN/ADMIN_UI_TOKEN deprecated aliases)
- app/models/schemas.py: Pydantic models
- app/core/constants.py: single source for VIDEO_EXTENSIONS + BROWSE_* caps
- app/core/db.py: SQLite `config/app.db` (WAL, `get_db`/`init_db`, migration from JSON)
- app/services/api_key_manager.py: hashed MCP API-key store (now `config/app.db` `api_keys`, `get_db`/`init_db`) — deprecated, single-token auth via `JELLYSORT_MCP_TOKEN` is used instead (file still present but no longer imported)
- app/services/classifier.py: backward-compat shim — re-exports from `app/classification/` (do not add logic here)
- app/classification/: classification package — `patterns.py` (all regexes incl. JellyJake-ported), `episodes.py` (`_extract_season_episode` + x-notation/word-form/anchor guards), `titles.py` (folder-hierarchy title logic), `kinds.py` (`series/movie/extra/skip` inference), `classifier.py` (`classify_candidate` orchestrator), `__init__.py` (public re-exports)
- app/services/env_manager.py: ENV_SPEC manifest + .env read/write/reload (settings page backend, live vs restart)
- app/services/history_store.py: per-group confirm history (`config/app.db` `history_groups`/`history_items`, `path_history_json`, `suspect`/`corrected`/`cross_drive`, `MAX_HISTORY=200` not applicable — confirm history kept, scan snapshots `200`)
- app/services/jellyfin.py: Jellyfin API client (`scan_library` via `Items/{id}/Refresh`, `Library/Media/Updated` for moves)
- app/services/move_executor.py: confirm executor (cross-drive copy via `.partial`, `confirm_progress`, queue drain)
- app/services/presenters.py: shared report/confirm progress formatters (MCP + UI, `format_report_grouped` by `sourceFolder`, `format_report_items` with `extra`/`suspect`)
- app/services/release_tracker.py: ongoing-release tracking (now `config/app.db` `ongoing_releases`, was `ongoing_releases.json`)
- app/services/resolver.py: PathResolver path-matching logic (`series_aliases` targeted globs, token overlap, apostrophe strip, `SxxEyy` file-exists)
- app/services/retarget.py: retarget logic (`_effective_type` source `SxxEyy` ground truth, `_source_episode_tag`, `reclassify_as_movie`)
- app/services/scan_history.py: scan snapshots + singleton (source of truth `config/app.db` `scans` table via `get_db`/`load_report`/`list_history`; `reports/history/*.json` and `reports/current.json` are legacy compat mirrors only)
- app/services/scan_manager.py: scan-plan workflow (thin delegate, `create_scan` incremental vs `fullRescan`, singleton persist, queue)
- app/services/scan_orchestrator.py: scan loop (candidates, `classify_candidate`, `_resolve_sync`, `group_retarget_pass`, planned coverage, `single_report` merge)
- app/services/scan_store.py: in-memory `ScanStore` (`current` singleton + `history` map)
- app/services/scanner.py: filesystem scanner (`scan_candidates`, `container_path`/`sourceFolder` for downloads folder, incomplete-download marker detection via `PARTIAL_FILE_MARKERS`/`PARTIAL_FILE_PREFIXES`)
- app/services/confirm_queue.py: confirm queue (`_confirm_queue`, `_start_confirm`, `_start_queued_confirms`)
- app/services/path_validator.py: path validation (`_is_path_within` root check)
- app/services/undo.py: undo (`undo_items`/`undo_from_report`, only `move` restorable)
- app/main.py: FastAPI entry point and MCP handlers
- app/ui/server.py: Web UI FastAPI server (serves React bundle, native `/api` routes, panel auth, `/api/admin/*` env endpoints); mounted at `/` on the MCP app in `main.py` so UI and MCP share one port
- app/ui/react/: React.js web UI (Vite build, source)
- app/ui/react-dist/: built React bundle served at `/` (`/react` and `/react/assets` are backward-compat mounts that 308-redirect/re-serve)
- app/ui/react/src/store/AppStore.jsx: Context + useReducer store
- app/ui/react/src/api/apiClient.js: REST API client (apiGet/Post/Patch/Delete, auth token)
- app/ui/react/src/components/: React components (ReportPanel, ConfirmModal, PathPills, LoginScreen, SettingsPage, etc.)
- app/ui/react/src/utils/report.js: pure helpers (item mapping, grouping, filters, smart path sync)
- plans/: project plans and roadmap documents (markdown)
- tests/: pytest test suite
- config/: config files plus runtime state (`config/app.db` WAL — source of truth for scan reports + history; `reports/history/*.json` and `reports/current.json` are read-only compat mirrors, never read directly for agent work)
- logs/: runtime logs
- reports/: generated reports (legacy compat mirrors only — `reports/history/*.json` + `reports/current.json` singleton, `MAX_HISTORY=200`; DB `scans` table is canonical)
- .env: active configuration
- docker-compose.yml: container orchestration
- Dockerfile: image build definition
- requirements.txt: Python dependencies
- README.md: project documentation

## Web UI (React)

Current state: **the React app is the main UI at `/`**. Old `/react` bookmarks 308-redirect to `/`. The legacy HTML panel (`app/ui/index.html`, served at `/legacy`) has been deleted.

- React source lives in `app/ui/react/` (Vite, JavaScript, no TS). `npm run build` outputs to `app/ui/react-dist/`.
- `server.py` serves `react-dist/` as static files under `/assets` (plus backward-compat `/react/assets`) and routes `GET /` to the built `index.html`; `GET /react` redirects to `/` (308). `main.py` mounts this UI app at `/` on the MCP app, so UI and MCP share the single port 18328.
- The React client calls native `/api` REST routes on the UI server (`app/ui/server.py`), which share the backend `ScanManager`/`ReleaseTracker`. The old `/mcp` JSON-RPC proxy has been **removed** — the panel is fully independent of the MCP server. Dev: `npm run dev` in `app/ui/react` with a Vite proxy to `http://localhost:18328` (`/api`).
- Panel auth: `UI_PANEL_PASSWORD` in `.env`. When set, `/api` routes except `/api/status`, `/api/login`, and static assets require a Bearer token from `POST /api/login`; the React app shows `LoginScreen` and stores the token in `localStorage`. When empty, `GET /api/status` reports `auth.required: false` and the panel is open.
- Frontend tests: `npm test` from `app/ui/react` (Vitest + React Testing Library, jsdom). **Run vitest via `npm test` in `app/ui/react`, never via `npx vitest` from the repo root** — the root install has no jsdom/vite config and fails confusingly.
- After any React source change: `npm run build` in `app/ui/react`, then `docker restart jellysort` (the compose file bind-mounts `.` into `/app`, so the built `react-dist/` and edited `server.py` are picked up on restart).

## Project Rules

### Report retrieval is via SQLite/MCP — never via `reports/current.json`

**Source of truth:** `config/app.db` `scans` table (`app/core/db.py:get_db`, `app/services/scan_history.py:load_report`/`list_history`). `reports/current.json` and `reports/history/*.json` are legacy compat mirrors written by `save_report`/`save_singleton` — do not `cat` them for agent work.

**Correct approach for agents:**
- Preferred: `POST /mcp` `tools/call` `downloads_scan_report` (or `docker exec jellysort curl http://127.0.0.1:18327/mcp` with same body) — this reads `ScanStore`/`scans` DB.
- Fallback (inside container): `python3 -c "from app.services.scan_history import load_report; print(load_report(scan_id))"` or `sqlite3 config/app.db "SELECT report_json FROM scans ORDER BY saved_at DESC LIMIT 1"` — never `cat reports/current.json` directly.
- History: `GET /api/scans/history` or `load_report`/`list_history`, not `ls reports/history`.

This avoids the multi-call fallback loop (localhost → file cat → python summarize) that leaked history paths. Previous mistake was `docker exec cat /app/reports/current.json` + manual python `Counter` summaries — replaced by single MCP/DB call.

### Domain/port is dynamic — never hardcode

**Problem:** `curl localhost:18328` fails when the service is only reachable via host IP (`10.69.1.164:18328`) or container-internal `127.0.0.1:18327`. Hardcoding `localhost` or a fixed IP breaks on every host move.

**Correct approach:** Discover at runtime every time: `docker ps` → `0.0.0.0:18328->18327/tcp`, `docker inspect jellysort`, or `cat .env` `JELLYFIN_BASE_URL` host. Use `docker exec jellysort curl http://127.0.0.1:18327/mcp` (always works) or `curl http://<discovered-host>:18328/mcp`. Apply same to Web UI (`/` and `/history` share the same port).

### Docker rebuild after code changes

The app code is copied into the Docker image at build time. Editing source files on the host does not update the running container unless the container is rebuilt.

After changing any app/ source file, run: docker compose build && docker compose restart

Verify by rerunning the affected scan or API behavior after restart.

### Never mention real file/media names in code

Real file names, series/movie titles, and release groups must never appear in code, comments, commit messages, or logs. Use neutral placeholders (`[Group] Show Name`, `Show S01E01.mkv`, `Movie (2020)`) — the same obfuscation rule as the corpus. If a bug report contains a real name, replace it with a generic example before commenting or committing.

### Corpus fixtures must be obfuscated before commit

The classifier is the central point of this project. Every time a classifier issue appears, the affected real paths are added to the regression corpus so the same bug cannot come back.

`tests/corpus/download_paths.json` is committed, so it must never contain anything that reveals what media the user actually downloaded:

- Replace real series names with random words (they do NOT need to look like plausible shows).
- Replace real release groups with neutral fakes (e.g. `[RlsGrp]`) — real release groups are recognizable as torrent group tags.
- Replace real root paths like `/media3/torrents/` with neutral ones (e.g. `/media1/downloads/`). The generic word "torrents" is fine when it refers to the download-root concept in code/config; the repo must never contain the user's real download paths, real media names, or real release groups.
- Keep the formatting tokens identical so the classifier runs on the same patterns: `SxxEyy`, `v2`, `REPACK`/`REPACK2`, years in parens (year value may change), `1_2`-style underscore junk, dot-separated long titles, bracket-wrapped tags, codec/resolution strings (`1080p`, `x265`, `FLAC`, `Opus 2.0`), episode-per-folder counts and per-season splits.
- Keep `2.5`-style leading decimals because they are formatting, not identification.
- Update the container-name-based regression tests (e.g. the underscore-junk consistency test) to match the obfuscated names.
- Do not commit any reverse mapping back to the real names.

### Release workflow

Use a two-branch release model:

- dev for active development
- prod for stable production releases

Feature and fix branches merge into dev first.

When ready to release:

1. Merge or fast-forward dev into prod.
2. Update version in app/core/version.py.
3. Run python3 -m pytest tests/.
4. Run docker compose build.
5. Create the release commit.
6. Tag from prod as vX.Y.Z.

app/core/version.py is the single source of truth for the service version.

## Known Patterns And Fixes

### Anime extra classification patterns

Problem:

Some anime extra files are classified as normal series episodes. Some real episodes can also be incorrectly skipped when codec or version strings look like decimal episode numbers.

Affected file:

- app/services/classifier.py

Cause:

- Regex boundaries were too strict for short markers followed by digits.
- Decimal episode matching was too loose because bare decimals like 2.0 could match.

Correct approach:

- Keep short extra markers explicit with optional digits.
- Require an SxxE prefix for decimal episode matching.
- Update this same section when new related anime extra patterns are discovered.
- Do not create a new standalone learning block for each new marker.

Current regex guidance:

- EXTRA_MARKERS should include ncop\d*, nced\d*, op\d*, ed\d*, sp\d*, ova, ona, special, extras?, bonus, recap, trailer.
- DECIMAL_EPISODE_RE should require an SxxE prefix before decimal episode numbers.

Known examples:

- NCED1: should be kind=skip. Numbered creditless ending.
- NCOP2: should be kind=skip. Numbered creditless opening.
- OP1: should be kind=skip. Numbered opening extra.
- ED3: should be kind=skip. Numbered ending extra.
- SP01: should be kind=skip. Special marker followed by digits.
- SP02: should be kind=skip. Special marker followed by digits.
- A nested `Show (2001) OAV/Show - S01E01.mkv` must be `kind=extra`, `extra_type=special`, routed to `extras/`, while sibling `Show (2001) S1/Show - S01E01.mkv` remains series. `OAV` is an alternate spelling of `OVA`; `EXTRA_MARKERS` and `_GENERIC_EXTRA_SET` include it. Previously the OAV took the normal S01E01 destination and the real episode became a lower-revision skip. Confirm correctly leaves such unmoved skips visible; never hide them merely because another file reached the same target. Regression: `tests/test_scan_oav_collision.py` covers classification, distinct targets, both moves and an empty post-confirm report; obfuscated paths are in the corpus. Run `python3 -m pytest tests/test_scan_oav_collision.py tests/test_classifier.py`.
- S01E01 with Opus 2.0: should be kind=series. Codec decimals must not be treated as special or decimal episodes.
- S01E01 with DDP2.0: should be kind=series. Audio format decimals must not trigger skip logic.
- spider.mkv: should not be skipped because of sp.
- space.mkv: should not be skipped because of sp.

Verification:

1. Run python3 -m pytest tests/.
2. Manually test the known examples above.
3. Confirm real episodes with codec decimals remain series.
4. Confirm numbered anime extras are skipped.

### Bundle containers that declare extras (anime batches)

**Problem:** A batch container like `[Seto_Otaku]_Show!_Ep1-12_+_Extras_&_OST_[1080p...]` held root episodes plus nested subfolders (OST/, NCOP/, Extras/). Nested OST files (`OST/01 - Theme.mkv`) classified as `kind=series episode 1`; nested files that were caught as extras still got a garbage title (`_Show!_Ep1-12_+_Extras_&_OST`), and the resolved show title was stolen from the junk container.

**Affected file:** `app/classification/titles.py`, `app/classification/classifier.py`.

**Fix:**

- `app/classification/titles.py`: `_BUNDLE_EXTRA_SIGNALS_RE` (extras/ova/ona/specials/bonus/ost/soundtrack words), `_BUNDLE_EP_RANGE_RE` (`Ep1-12` tail), `_BUNDLE_DECL_WORDS`, `_container_declares_extras(container_name)`, `_extract_bundle_show_title(raw_name)` (base show title, stopping at the ep-range / extras tail), `_bundle_show_title_from_container(candidate)`.
- `app/classification/classifier.py`: after the extra_type + folder-title hierarchy blocks, if the container declares extras (`_bundle_show_title_from_container` non-None) the title becomes the bundle show title; when the file is nested in a subfolder (`"/" in candidate.relative_path`) and kind is series/movie, reclassify as `kind=extra` with `reason="Bundle container extras"`, filling `extra_type="special"` when unset. No `episode is None` guard — guessit sets a bare number on `01 - Theme.mkv`, and the block must run after `extra_type` is computed so the extra_type result isn't overwritten.

**Correct behavior:**

- Root episode `Show! - 05.mkv` in bundle → kind=series, title `Show!`, episode 5.
- `OST/01 - Theme.mkv` → kind=extra, title `Show!`, extra_type special.
- `NCOP/NCOP01.mkv` / `Extras/...` → kind=extra, title `Show!`.
- Container without an extras/OST signal → no bundle override.

**Verification:** `tests/test_classifier.py` (`test_bundle_nested_ost_is_extra_of_bundle_show`, `test_bundle_root_episode_keeps_series_with_bundle_title`, `test_bundle_declares_extras_only_when_signal_present`). Full suite 440 passed.

### Decimal-style titles and numeric junk in classifier

**Problem:** Series with a decimal in the title (e.g., `2.5`-prefixed titles) and folders with underscore numeric junk (e.g., `Nimbus 7_9 (2020)`) were mangled.

**Affected file:** `app/services/classifier.py`

**Cause:**

- `CONTAINED_BARE_EPISODE_RE` matched `2.5` (in `2.5.Crumpled.Staircase...`) as a bare episode number with title `5.Crumpled...`, mangling every episode title.
- `_is_fuller_title` preferred the container folder name over the parsed title, so junk like `7_9` (from `Nimbus 7_9 (2020)`) won over the clean title `Nimbus`.
- `_has_container_episode_context` treated a leading number in a file inside a folder as a bare episode even when the folder was the movie's own title folder — `3 Idiots (2009)` containing `3 Idiots (2009).mkv` became kind=series episode 3 with title `3 Idiots (2009)`.

**Regex change:**

- `CONTAINED_BARE_EPISODE_RE` requires `\.` to NOT be followed by a digit, so floats never match:
```python
r"^(?P<episode>\d{1,3})(?:v\d+)?\s*(?:[-_ ]|\.(?!\d))\s*(?P<title>\S.*)$"
```

**Title preference changes:**

- `_extract_title` prefers the parsed title over the folder name when the folder name contains extra numeric words that are not years (1900-2100), via `_is_fuller_title`.
- The parsed title is also skipped in favor of the folder name when the parsed title has no alphabetic characters (e.g., bare-episode files whose guessit title is just `1`).

**Contained bare-episode guard:**

- `_container_is_movie_folder(candidate)` returns True when the container folder tokens are a prefix of the file stem tokens (e.g. folder `3 Idiots (2009)` + file `3.Idiots.2009.1080p.BluRay.mkv`). In that shape the leading number is part of the movie title, not an episode number.
- The contained-bare-episode inference in `classify_candidate`, `_extract_container_series_for_bare_episode`, and the `_extract_episode_title` bare-title path are all skipped when `_container_is_movie_folder` is True, so the folder name is not stolen as the title either.

**Correct behavior (names below are the obfuscated corpus equivalents):**

- `2.5.Crumpled.Staircase.2021.S01E01...` → title `2.5 Crumpled Staircase (2021)`, kind=series, episode 1.
- `[RlsGrp] Nimbus 7_9 (2020) (Season 02) ...` → title `Nimbus`, season 2, not `Nimbus 7_9 (2020)`.
- Both Nimbus S01 and S02 folders must resolve to the same title `Nimbus` so they merge into one series.
- `4.The.Conclusion.mkv` in a show folder → kind=series, episode 4. Dot-separated bare episodes still work.
- `3 Idiots (2009).mkv` inside a `3 Idiots (2009)` folder → kind=movie, title `3 Idiots`, year 2009, season/episode None. The leading `3` is a title prefix, not episode 3.

**Verification:**

1. Run python3 -m pytest tests/.
2. The corpus regression tests in `tests/test_classifier.py` classify every path in `tests/corpus/download_paths.json` and fail if any title/episode_title contains release junk (codecs, resolutions, group names) or brackets.
3. `tests/corpus/download_paths.json` is the full snapshot of real download-roots paths — refresh it after significant scanner/config changes with a sweep over `scan_candidates(cfg.paths)`. Obfuscate the snapshot before committing (see the "Corpus fixtures must be obfuscated before commit" rule).

### Pattern fixes must be documented with examples

Whenever fixing a pattern-based bug, update the closest existing pattern section instead of creating a new standalone learning block.

For each new pattern, document:

- Actual input that failed
- Old behavior
- Correct behavior
- Code or regex change
- Verification command or manual check

Prefer adding the new case to the existing examples list.

### Strict-hint bare absolute numbering (anime batches)

**Problem:** A strict hint (`downloads_scan_start` with `hints=[{sourcePrefix, title, kind: series, season: S}]`) on a folder of bare-numbered files (`[RlsGrp] Show - 13.mkv` … `- 24.mkv`, absolute numbering, no SxxEyy) resolved every file to the same target. Only the first file was actionable; the rest skipped with "Lower revision v0 skipped; keeping v0 for same episode".

**Cause:** `_classification_from_hint` (`app/services/scan_orchestrator.py`) only called `_extract_season_episode`, which matches SxxEyy tags — bare numbers yielded `episode=None` for every file, and the resolver defaults `episode=None` to 1 (`episode_number = classification.episode or 1` in `app/services/resolver.py`), so all files collided on S0SE01 and the revision-dedup skipped all but the first.

**Fix (`app/services/scan_orchestrator.py`):**
- `_extract_hint_bare_number` parses the trailing standalone number of the file stem only (end-anchored, so mid-name codec decimals like Opus 2.0 / DDP2.0 and resolutions like 1080p never match; a `\d\.\d+$` tail is rejected outright; 4+-digit runs can't match `\d{1,3}$`). Called only when no SxxEyy tag exists, so tagged files behave exactly as before.
- Absolute→relative conversion with hint season S: `episode = N - 12*(S-1)` when that yields 1..99; otherwise keep N as the episode of the hint season and flag `hint-episode-ambiguous` (suspect) instead of collapsing. Never emits two files to the same target+revision. Every strict reason still contains "hint".

**Verification:** `tests/test_scan_hints_absolute_numbering.py` (placeholder-only names: season-2 absolute mapping, SxxEyy control, codec-decimal guard, ambiguous-flag case). Live check needs `fullRescan: true` — incremental scans preserve existing report items verbatim, so a re-scan without it will not re-classify already-reported files.

### JellyJake-ported robust S/E parsing (single-file collapse, no kind change)

**Scope:** `app/classification/episodes.py:_extract_season_episode` ports JellyJake (`/www2/jellyjake/src/utils/queryBuilder.js:classifyTorrent`) robustness without its pack taxonomy — kinds stay `series/movie/extra/skip`, ranges collapse to their start episode (`S01E01-E13` → S1E1, `S01 1-2` → S1E1). No `episodeEnd`/`seasonRange` outputs.

**Ported (with guards):**
- x-notation `1x05` → S1E5; season 1..60 (kills `1920x1080`), ep never 264/265 (kills `1 x264` codec tails).
- Word form without dash `Season 1 Episode 5` / `Ep 03` (season kept, previously only dash forms matched).
- E-only with same-label anchor `S04 ... e07` → S4E7 (`_bare_season_anchor`, word-boundary only).
- Anime `Part 2 - 06` + anchor → episode; `S2 - 12 END` finale → S2E12.
- Year/resolution rejection: `S02 - 2019` / `Season 1 - 720p` → season-only, never episode 201/720.

**Verification:** `tests/test_classification_episodes.py` (11 adapted JellyJake cases). Full suite `docker exec jellysort python3 -m pytest tests/` = 418 passed.

### Year-first season/episode filtering (guessit year-as-season hole)

**Problem:** `Kimi ga Suki. The Animation - 01 (2021)` resolved to `Season 2021 / S2021E01`. Guessit reads `(2021)` as `season: 2021` (plus correct `episode: 1`, `year: 2021`), and `classify_candidate` took guessit's season verbatim — `_sane_season` (1..60 cap) was only applied to the custom-regex path, never to guessit/folder values. Any `Show - NN (YYYY)` file without SxxEyy hit this.

**Fix (`app/classification/episodes.py` + `classifier.py`):**
- New `_sanitize_season(value, year)` / `_sanitize_episode(value, year)`: drop the value when it equals the year (year-first filtering), then apply the sane caps so any other year-like/resolution-like number dies too. `0` (E00/S00 specials) passes through unchanged — the caps must not tighten the pre-existing lower bound.
- `classify_candidate` sanitizes guessit season/episode immediately after extracting `year`, sanitizes the regex fallback + folder/bare/foreign fallbacks, and re-sanitizes the final pair before kind inference — no unsanitized number reaches the resolver (which defaults `season None` → 1, so the example now lands `Season 01 / S01E01`).
- Re-exported in `app/classification/__init__.py`.

**Rule:** every season/episode source (guessit, regex fallback, folder, bare, foreign) must go through `_sanitize_*` — never trust a raw number.

**Verification:** `tests/test_classifier.py::test_year_in_parens_is_not_a_season` + `test_year_like_season_and_episode_are_dropped` (neutral placeholder names). Full suite 420 passed. Live check needs `fullRescan: true` — already-persisted report items keep their old `Season 2021` targets until re-classified.

### Series N episode marker (foreign-episode word list)

**Problem:** `Neutral Show Series/Neutral Show Series 1 Subbed [RlsGrp].mp4` (119–145MB, 4 files numbered 1–4) classified as `skip` with `Detected sample file`. Guessit reads the title as movie `Neutral Show Series 1` with no season/episode, so `kind=movie`, and the size heuristic (`file_size < 150MB` → sample) fired.

**Old behavior:** `FOREIGN_EPISODE_RE` covered `episode/episodio/capitulo/...` but not `series` — `Series 1` yielded no episode, kind stayed movie, sub-150MB files skipped as samples.

**Correct behavior:** `Series N` feeds the foreign-episode path like `Episode N`: title splits to the show part, `episode=N`, `kind=series` (size skip is movies-only). Folder hierarchy then promotes the title to the container folder (`Neutral Show Series`), episode 1–4. Bare `Series` without a number still yields no episode; 4-digit `Series 2020` never matches (`\d{1,3}` + non-alnum boundary backtracks out on year tails).

**Code change (`app/classification/patterns.py`):** added `series` to the `FOREIGN_EPISODE_RE` alternation (`series|episodio|episode|capitulo|...`). No classifier change — `_split_foreign_episode_title` + folder-title promotion handle the rest.

**Verification:** `tests/test_classifier.py::test_series_number_marker_is_episode_not_sample` (145MB in-folder file → series E1) + `test_series_marker_ignores_four_digit_year`. Full suite `docker exec jellysort python3 -m pytest tests/` = 453 passed. Live check needs `fullRescan: true` — already-persisted `skip` items keep their old reason until re-classified.

### Update scan path validation bug

**Problem:** `downloads_scan_update` failed with `tuple expected at most 1 argument, got 7`.

**Cause:** `app/services/scan_manager.py:388` used `tuple(".mkv", ".mp4", ...)` but `tuple()` accepts at most 1 positional argument.

**Fix:** Remove the `tuple()` call — the parenthesised literals already form a tuple.

**Before:**
```python
if not new_target.endswith(tuple(".mkv", ".mp4", ".avi", ".mov", ".m4v", ".wmv", ".flv")):
```

**After:**
```python
if not new_target.endswith((".mkv", ".mp4", ".avi", ".mov", ".m4v", ".wmv", ".flv")):
```

**Verification:** `python3 -m pytest tests/` and call update with at least one item.

### Incomplete-download detection via file markers (replaces download-client API)

**Problem:** In-progress downloads were detected by querying a download client's API (qBittorrent/Transmission/Deluge) and "stop seeding" was attempted before moves. This added a hard dependency on those clients, leaked API keys into `.env`, and the seeding step is no longer wanted.

**Replacements:**
- `app/services/download_client.py` (all client classes + `_extract_paths`) is **deleted**. The `QBT_*`/`TRANSMISSION_*`/`DELUGE_*`/`DOWNLOAD_CLIENT`/`ENABLE_DOWNLOAD_CLIENT_CHECK` config fields, ENV_SPEC entries, `ui/server.py` test endpoint, and the seeding-stop path in `move_executor.py` are all removed.
- In-progress detection is now **filesystem-only**: `app/services/scanner.py` flags a candidate `in_progress=True` when a sibling incomplete-file marker exists, using case-insensitive suffix markers `PARTIAL_FILE_MARKERS` (qBittorrent `.!qb`, uTorrent `.!ut`/`.utpart`, BitTorrent `.!bt`, BitComet `.bc!`/`.bc`, BitSpirit `.bt!`, Vuze `.az!`, Transmission/rTorrent `.part`/`.partial`, libtorrent/Deluge `.parts`, Xunlei `.td`/`.xltd`, aria2 `.aria2` sibling-only, generic `.incomplete`/`.downloading`/`.crdownload`/`.download`/`.opdownload`/`.tmp`/`.temp`) and prefix markers `PARTIAL_FILE_PREFIXES = ("incomplete.", "incomplete$")`. Renamed files themselves (`Show.mkv.!qB`, `incomplete.Show.mkv` — the standard client shape, no complete sibling on disk) are reported as in-progress candidates via `_candidate_in_progress` so they show as `In-progress download` skips instead of staying invisible; control sidecars (`.aria2`) stay hidden via `_is_hidden_sidecar`.
- `scan_orchestrator.py` skips in-progress candidates (reason `"In-progress download"`) only when `ENABLE_INCOMPLETE_DOWNLOAD_DETECTION` is true (read via `_incomplete_detection_enabled()` from `get_settings()`).
- The `stopping_seeding` confirm phase is removed from `schemas.py`, `types.ts`, and `format.js`.
- Requires the download client to append an incomplete-file marker (e.g. qBittorrent "Append .!qB extension to incomplete files"). Documented in the Settings page Downloads section.
- Incremental scans drop the stale marker when the download completes: `_completed_path_for_marker_rename` (`scan_orchestrator.py`) strips the suffix/prefix to the finished path, and the final missing-mark pass removes the old marker entry (decrementing `counts.skipped`) when that path exists on disk or arrived as a new candidate — so `Show.mkv.!qB` (In-progress) → `Show.mkv` (ready) never shows as ready + `Source missing` duplicates. Genuine missing files with no completed counterpart are still flagged, never dropped.

**Verification:** `python3 -m pytest tests/` (scanner marker tests, `test_create_scan_skips_incomplete_download_by_marker`, toggle-off test, `test_incremental_scan_drops_completed_marker_rename` / `prefix_rename` / `keeps_genuine_missing` in `test_scan_errors.py`). Frontend `npm test` in `app/ui/react`.

### Replace existing checkbox default

**Problem:** Good candidates like Mortal Kombat (1995) were skipped with reason "Matched movie pattern" despite being correctly classified as a movie.

**Cause:** The legacy `app/ui/index.html` (now deleted) had the "Replace existing files" checkbox unchecked by default, sending `replaceExisting: false` to the backend. When the target path already exists AND `replaceExisting` is false, the scan manager (line 281 in `scan_manager.py`) sets the action to `"skip"`.

**Fix:** Set `checked` on the checkbox input so it defaults to ON, matching the backend default of `replace_existing=True` in `ScanRequest`. The React UI has no such checkbox and relies on the backend default `replace_existing=True`.

**The checkbox label matters:** Use clear labels like "Replace existing files" not "Override existing scan".

**Verification:** After rebuild, a file whose target already exists should show as "replace" not "skip" when the checkbox is left at its default state.

### Jellyfin library scan trigger endpoint

**Problem:** `jellyfin_library_scan` can return success while Jellyfin does not show a real library scan if the handler calls the wrong update path or only trusts a fast HTTP response.

**Correct approach:** For a named library scan, resolve the library through `GET /Library/VirtualFolders`, then call Jellyfin's library item refresh endpoint using the library `ItemId`:

```http
POST /Items/{libraryItemId}/Refresh?Recursive=true&ImageRefreshMode=Default&MetadataRefreshMode=Default&ReplaceAllImages=false&ReplaceAllMetadata=false
```

Use `JellyfinClient.scan_library()` for the MCP tool `jellyfin_library_scan`. Do not replace this with the global scheduled task endpoint or with `Library/Media/Updated` for named library scans.

**Path update distinction:** `Library/Media/Updated` is useful after moving or replacing known media files because it can notify Jellyfin about specific updated paths. Keep this for organizer/confirm flows that already know the changed target paths.

**Verification:** After changing scan behavior, run `python3 -m pytest tests/`, rebuild/restart Docker, and manually trigger a real library such as `Movies` or `Shows R` to confirm Jellyfin shows the scan.

### Confirms must persist the singleton, or restarts resurrect moved items as failed

**Problem:** A history group showed `status=failed` with `ENOENT` on the source, yet the file was correctly sitting at its target (verified byte-identical size). A duplicate group for the same source→target existed: first `moved`, then `failed` minutes later. Scan summary counts also reset between confirms.

**Cause:** `run_confirm_task` (`app/services/move_executor.py`) re-persisted the history report but never `save_singleton`'d `current.json`. `ScanManager` init restores that singleton, so any container restart between confirms reloaded pre-confirm state (`confirmed=False`, `counts=0`). The already-moved item re-appeared as actionable, a re-confirm hit the gone source → `ENOENT` → spurious `failed` history group. Same staleness zeroed the archived scan counts on the next fullRescan, and `_is_cross_drive` re-stat of the gone source misreported cross-drive moves as same-drive.

**Fix (`app/services/move_executor.py`, `run_confirm_task`):**
- `finally` block now also `await to_thread(save_singleton, scan, ...)` after `save_report`.
- Idempotency guard: source gone + target present with expected `file_size` → `item.confirmed=True`, count nothing, `continue` (still bumps `confirm_processed` via `finally`).
- History is built from `acted_items` only, so already-moved skips create no duplicate group; a further re-confirm then correctly 400s ("No matching unconfirmed items").
- History `crossDrive` prefers the scan-time `it.cross_drive` flag over re-statting (`bool(getattr(it, "cross_drive", False)) or _is_cross_drive(...)`).

**Verification:** `docker exec jellysort python3 -m pytest tests/` (regressions `test_confirm_persists_singleton_with_confirmed_flags`, `test_reconfirm_already_moved_item_is_skipped_not_failed` in `tests/test_scan_errors.py`). Live: target file size matched `history_items.file_size` exactly, confirming the first move had succeeded.

### Source library must also be scanned on library-to-library re-move

**Problem:** When moving a file between two Jellyfin libraries (e.g. from Library A to Library B via history re-move), only the destination library was scanned. The item stayed as a ghost in the source library until Jellyfin naturally resynced.

**Cause:** `run_confirm_task()` in `move_executor.py` only collected `item.target_path` in `updated_paths`. Non-library source paths (e.g. downloads folders) are correctly ignored by `libraries_for_paths()` since they don't match any configured media root.

**Fix:** Also add `item.source_path` to `updated_paths`. The existing `libraries_for_paths()` already filters by configured media roots, so:
- **Downloads → Library:** source path won't match any root → only destination library scanned (unchanged behavior).
- **Library → Library:** both paths match configured roots → both libraries scanned.

**Affected file:** `app/services/move_executor.py` (`run_confirm_task`, `trigger_jellyfin_scans`)

**Verification:** `python3 -m pytest tests/` (27 move-executor tests pass). Rebuild/restart Docker.

### Incremental scan must revive undone items, or they stick in Skipped as "Lower revision"

**Problem:** Confirm an item, undo it from History (file moves target→source), then Scan (incremental): the item reappears in Skipped with `Lower revision v0 skipped; keeping v0 for same episode`. Only Scan-all (fullRescan) shows it normally.

**Cause:** History undo restores the file but never touches the scan report — the item stays `confirmed=True` with its old target. Incremental seeding (`run_scan_sync` in `app/services/scan_orchestrator.py`) excludes confirmed sources from `initial_source_paths` but still seeds `planned_targets` from them, so the restored file collides with its own stale entry (rev 0 vs 0) and is filed as a revision-dedup skip, creating a duplicate row for the same source.

**Fix (`run_scan_sync`, before the incremental seed):** revive every `confirmed` move/replace item whose `source_path` is a file on disk again (`confirmed=False`, `error=None`, decrement `counts.moved`/`replaced`), then drop stale skips for those sources whose reason contains `Lower revision`/`Superseded by higher revision` (decrementing `counts.skipped`). The revived item then dedupes normally via `initial_source_paths` and stays a single actionable row.

**Rule:** confirmed + source-back-on-disk = undone. Never let a confirmed entry seed `planned_targets` against its own restored source.

**Verification:** `tests/test_scan_errors.py::test_incremental_scan_revives_undone_item_instead_of_revision_skip` (fails without the fix with 2 rows for one source, passes with it). Full backend suite 457 passed. Live: confirm → undo → scan shows the item as an actionable move, no skip; re-confirm moves it again.

### Resolver scan hang with sorted(rglob) in series_aliases

**Problem:** Scan hangs for minutes on the first candidate during the "resolving target" step. No progress past 0%.

**Cause:** `app/services/resolver.py:59` used `sorted(root.rglob("*"))` in `series_aliases()`. `sorted()` consumes the entire rglob iterator before the `break at 12` takes effect. On a series folder with thousands of files (e.g., One Piece with 20+ seasons), this walks and sorts every file. With 132+ existing series folders, the first resolution takes minutes.

**Affected files:**
- `app/services/resolver.py` (`series_aliases`, `_pick_exact_path_match`)

**Fixes (four parts):**

1. **Remove `sorted()` from `series_aliases`** — let `rglob("*")` stop at the `break` naturally.
2. **Use targeted extension globs** (`root.rglob(f"*{ext}")` for each extension) instead of `root.rglob("*")` — only yields video files, no directory entries to filter.
3. **Token overlap check in `_pick_exact_path_match`** — before calling `series_aliases(path)` (which walks the dir tree), check if `tokenize(title) & tokenize(folder_name)` is non-empty. Non-matching directories like "One Piece" when searching for "Mushoku Tensei" skip the walk entirely. This is the most impactful optimization.
4. **Token overlap check in `_shortlist_target_paths`** — same check before calling `series_aliases(path)` during the shortlist scoring loop. The shortlist runs across all existing paths when no exact match is found. Without this check, every path's directory tree is walked even when the folder name shares no tokens with the target title.

**Before (resolver.py) — series_aliases:**
```python
for file_path in sorted(root.rglob("*")):
    if sample_count >= 12:
        break
    if not file_path.is_file() or file_path.suffix.lower() not in VIDEO_EXTENSIONS:
        continue
    ...
```

**After:**
```python
for ext in VIDEO_EXTENSIONS:
    for file_path in root.rglob(f"*{ext}"):
        if sample_count >= 12:
            break
        ...
    if sample_count >= 12:
        break
```

**Before (resolver.py) — _pick_exact_path_match:**
```python
alias_values = series_aliases(path) if media_kind == "series" else {folder_name}
```

**After:**
```python
if not tokenize(title) & tokenize(folder_name):
    continue
alias_values = series_aliases(path)
```

**Additional performance logging added:**
- `[resolver] resolving series=... season=... episode=...` — shows what's being resolved
- `[resolver] existing paths count: N` — number of existing paths to match against
- `[resolver] exact path match looking for TITLE among N paths` — when matching starts
- `[resolver] exact match checked 50/132 paths...` — progress every 50 paths
- `[resolver] exact match via folder name: PATH` — match found by folder name
- `[resolver] exact match via file alias in FOLDER: PATH` — match found by file alias fallback

**Verification:** Scan 226 candidates with 132 existing series folders completes in ~3 seconds (previously stuck for 5+ minutes). Run `python3 -m pytest tests/` to confirm no regressions.

### Docker bind mount I/O error (Errno 5) on scan

**Problem:** Scan fails with `OSError: [Errno 5] Input/output error` on a `/media*/` path. Host can access the path fine.

**Cause:** Docker bind mount can enter a stale I/O state when the underlying filesystem has a transient error. The container's view of the mount becomes broken even though the host can still access files.

**Fix:** Restart the container with `docker compose down && docker compose up -d` (or `docker compose restart`). This re-establishes the bind mount and resolves the I/O error without rebuilding the image.

**Verification:** `docker exec jellysort ls /media3/series/` should list directories. Then run the scan again.

**Note:** If a full restart doesn't help, check the host mount (`mount | grep media3`), disk health (`smartctl -H /dev/sdX`), and kernel messages (`sudo dmesg | grep -iE "sdX|EXT4-fs error"`) for hardware or filesystem issues.

### Apostrophe normalization in path matching

**Problem:** Series with apostrophes in the name (e.g., `Fox's Den`) would not match the same show classified without apostrophes (e.g., `Foxs Den` from dot-separated filenames). `normalize_series_text("Fox's Den")` produced `"fox s den"` (3 tokens) while `normalize_series_text("Foxs Den")` produced `"foxs den"` (2 tokens). This caused folder matching to fail.

**Affected file:** `app/services/resolver.py` (`normalize_text`)

**Fix:** Strip apostrophes in `normalize_text()` so punctuation is ignored during normalization:
```python
def normalize_text(value: str) -> str:
    value = value.replace("'", "")
    return " ".join(WORD_RE.findall(value.lower()))
```

This is global — `normalize_series_text` calls `normalize_text`, so both series and movie matching benefit.

**Verification:** `normalize_series_text("Fox's Den")` now returns `"foxs den"` matching `normalize_series_text("Foxs Den")`.

### File existence by episode number in resolver

**Problem:** The resolver constructed target filenames from scratch using a template (`{episode_title} - S{ss}E{ee}{ext}`) but never checked if a file for that episode already existed in the season directory under a different name. Existing files like `[RlsGrp] Fox Den - S01E04v2.mkv` were missed because the constructed path `Fox Den - S01E04.mkv` didn't match, causing `file_exists=False` and action `"move"` instead of `"replace"`.

**Affected file:** `app/services/resolver.py` (`_resolve_series`)

**Fix:** After constructing the target path, scan `season_dir` for existing video files containing the same `S{ss}E{ee}` pattern with optional `v\d+` suffix. If found, use that file's path as `target_path`:
```python
episode_tag = f"s{season_number:02d}e{episode_number:02d}"
if season_dir.exists():
    for f in season_dir.iterdir():
        if f.is_file() and f.suffix.lower() in VIDEO_EXTENSIONS:
            if re.search(rf"{re.escape(episode_tag)}(?:v\d+)?(?=[^a-z0-9]|$)", f.stem.lower()):
                target_path = str(f)
                break
```

This ensures `Path(target_path).exists()` returns `True` in `scan_manager.py`, correctly setting `file_exists=True` and action to `"replace"`.

**Edge cases handled:**
- `S01E04v2` → matches (v2 suffix captured)
- `S01E04 - Title` → matches (space after is non-alphanumeric)
- `S01E0423` → no match (digit after would need to be non-alphanumeric)

### Group-scoped path sync in Web UI

**Problem:** Smart path sync changed root-level segments (e.g., `/media1/` → `/media2/`) across ALL groups, not just the current show.

**Fix:** `syncPathChanges` (the legacy panel, now deleted) filtered by `item.title !== groupTitle` so changes only propagate within the same show group. `computePathSync` in `app/ui/react/src/utils/report.js` keeps this behavior.

### Path editing for solo groups

**Problem:** Editing the target path of any row whose title group has no other rows always reverts immediately — `syncPathChanges` reverts the input when `anySynced` is false, and there are no siblings to sync. Since every movie is its own group, **Update Paths was broken for all movies** (and single-episode series).

**Correct behavior:** Only revert when the group actually has other rows that could have been synced but none matched. A row alone in its group keeps the edit.

**Change:** `computePathSync` in `app/ui/react/src/utils/report.js` tracks `hasSameGroupSibling`:
- No same-group sibling → return `null` (keep the edit, no sync, no revert).
- Siblings exist but none share the changed prefix/chunk → `{ revert: true }`.
- Siblings synced → `{ updates: [...] }`.
- Solo = rendered group size 1: no link icon (`showLink = groupSize > 1` in ReportPanel/HistoryPage) and no sync. `computePathSync` uses `syncGroupKey`, the same generic-root fallback as `groupItems` (`torrents`/`downloads`/etc. → title), so loose files sharing a generic `sourceFolder` but with different titles are solo, not siblings. Without this, a solo Lanterns row saw other `torrents`-root rows as siblings and every edit reverted.

The store's `onTargetInputChange` (AppStore.jsx) already skips revert when `computePathSync` returns `null`.

**Verification:** Unit test `keeps the edit (no revert) when the row is alone in its group` in `report.test.js`. Live check: type a change into a movie's target input — it persists instead of snapping back.

### Confirm progress tool name mismatch (React UI)

**Problem:** After clicking "Start Move" in the confirm modal, the progress never updated and the backend logged `TOOL xxx get move new downloads scan confirm progress (not found)` on every poll. The cross-drive copy ran fine in the background; only the UI polling failed.

**Cause:** `app/ui/react/src/store/AppStore.jsx` `pollConfirmProgress()` called the tool `'get move new downloads scan confirm progress'`, but the backend registers `'downloads_confirm_progress'` (`app/main.py` tool list + handler dispatch).

**Fix:** `AppStore.jsx:484` → `'downloads_confirm_progress'`.

**Verification:** After `npm run build` + container restart, confirm a cross-drive move and watch the modal update live (Phase, Copied, Speed, File %). Backend logs show `✅ Ran "downloads_confirm_progress"` with no `(not found)`.

### Confirm progress counts were cumulative across confirms

**Problem:** Confirming items in multiple batches on one scan showed wrong progress in the confirm modal — e.g. after confirming 4 movies one-by-one, the last 1-item confirm showed `Overall: 5/1 (100%)` and `Counts: Moved: 5`. The processed/moved counts accumulated across confirms while the total reset per confirm.

**Cause:** `_format_confirm_progress` (`app/main.py`) computed `processed = scan.counts.moved + scan.counts.replaced + scan.counts.failed` — but `scan.counts` is cumulative for the whole scan (used by the final report), while `total = scan.confirm_total` is per-confirm.

**Fix (per-confirm scoped progress):**
- `ScanPlan` (`app/models/schemas.py`) gained `confirm_processed`, `confirm_start_moved`, `confirm_start_replaced`, `confirm_start_failed`.
- `run_confirm` (`scan_manager.py`) resets `confirm_processed = 0` and snapshots the cumulative counts as baselines when a confirm starts.
- The move loop increments `confirm_processed` in a `finally` block per item.
- `_format_confirm_progress` now reports `processed = confirm_processed` and per-confirm counts as `counts.* - confirm_start_*`.

The scan report still uses the cumulative `scan.counts` (unchanged), so the post-confirm report summary stays correct.

**Panel total spans queued batches:** the transfer panel shows `total = confirm_total + queue_items`, so "Moving 1 of 5" covers the running batch plus files queued behind it. `processed`/`counts` stay per-confirm (above).

**Verification:** `python3 -m pytest tests/` (the confirm-progress test in `tests/test_scan_errors.py` now asserts `processed`/`total` and per-confirm `counts`). Live: after several one-by-one confirms, each modal shows `Overall: N/N (100%)` with per-batch counts, never `5/1`.

### Transfer panel (persistent single box, grouped, minimizable)

**Design:** one persistent `.transfer-panel` bottom-right (`Toasts.jsx`: `TransferPanel`/`TransferGroup`/`TransferRow`), not one toast per file. Rows are grouped by show/movie title with per-group counts; queued batches get a `Queued` badge. Recovered from the lost `02adad0` bundle (plan 15); the drive-style collapsed toasts it replaced are gone (tests in `Toasts.test.jsx` rewritten for the panel).

- Minimize (▾/▴, terminal-agnostic) persists in `localStorage jsort_transfer_minimized` via `setTransferMinimized`; dismiss (✕, terminal states only) clears queue+summary and refreshes the report.
- Done rows fade after 5s (`TRANSFER_DONE_REMOVE_MS=5000`, done-only — failed rows stay); a terminal panel persists until dismissed (no auto-dismiss). Terminal states clear the transfer-active flag and the removal timers so rows don't vanish under the completed header.
- Queue items carry `group`/`kind`/`batch` (`buildTransferQueue` from report `title`/`itemType`, batch `running`; `buildTransferQueueFromGroups` ports backend `queue_groups` for reload restore, preserving payload order as `order` so progress polls keep aligning rows).
- Live polls rebuild sections from `queue_groups` (keeping locally-done rows the payload doesn't know yet) and mark `current_file` copying; without the payload they fall back to order-aligned `deriveTransferQueue`.
- Reload restore is gated behind `localStorage jsort_transfer_active` (set on every confirm start incl. queued starts, cleared on dismiss/terminal/empty restore) so unrelated page loads never poll confirm-progress. `restoreTransfer()` runs after `checkConnection` auth success, rebuilds rows from `queue_groups`, resumes polling, restores minimized state.
- The panel itself persists in `localStorage jsort_transfer_snapshot` (queue + summary + minimized, written on every transfer-state change, seeded into the store initializer so a refresh brings back the identical panel — minimized strip included). Restored mid-copy rows drop to queued; done rows get a fresh fade timer. Dismiss clears the snapshot; the panel also stays mounted on its summary after rows fade, until dismissed.

**Backend (`queue_groups`):** `format_confirm_progress` (`presenters.py`) adds `queue_groups` — running batch from `ScanPlan.confirm_item_ids`, then one section per queued batch from `confirm_queue_item_ids` (both snapshotted in `scan_manager`: `_start_confirm` / `_update_confirm_state` via `_match_confirm_items`). Grouping rule mirrors frontend `mapReportItems` title logic (`_transfer_group_title`: series → third-from-last target part, else second-from-last). Items carry `failed: bool(item.error)` (failed keeps `confirmed=False`).

**Verification:** `docker exec jellysort python3 -m pytest tests/` (`test_presenters.py` queue-group tests, `test_scan_errors.py` snapshot test) + `npm test` in `app/ui/react`. Live: confirm a series then queue another confirm — panel shows both groups under their names; reload mid-move — panel restores; minimize, reload — still minimized; dismiss a completed panel — report refreshes.

### Auto-load report on scan complete and page load

**Pattern:** The report should load automatically without requiring the user to click "Get Report". Two triggers:
1. `pollScanProgress` calls `setTimeout(fetchReport, 500)` when `result.status === 'completed'`
2. `checkConnection` calls `fetchReport()` after loading libraries on page load

`fetchReport` uses a `finally` block to re-enable the "Get Report" button so it never stays disabled on error.

**New groups on top + summary toast:** scan-triggered loads (only those — `scanFreshRef` set in `handleScanProgress`, consumed by `fetchReport`) diff the fresh items against the previous report (`summarizeReportDiff` in `utils/report.js`: new vs updated by source path), lift groups with new sources first (`bringNewGroupsToTop`, stable), force-expand them (positional `group-N` ids are unknown to the stored collapse), and toast `Scan complete: X new files found, Y files updated` (`no new files` when zero). Page-load/undo/confirm-dismiss loads pass no prev items → no reorder, no toast.

### React UI routes: path-based SPA routing

**Problem:** The app used hash routing (`/#/settings`). Direct links to `/settings` returned FastAPI's `{"detail": "Not Found"}`. Relative build asset URLs (`./assets/...`) also break on nested paths.

**Fix (current):** Path-based routing. The React app is the **main UI at `/`**:
- `app/ui/react/src/store/AppStore.jsx` reads `window.location.pathname` (`pageFromPath`) and navigates with `window.history.pushState` + a `popstate` listener (no server round-trip on nav).
- `vite.config.js` builds with `base: '/'` (absolute asset URLs) so the bundle loads on any route.
- `app/ui/server.py`: `GET /` serves `react-dist/index.html`, and `/scan`, `/settings`, `/apikeys` serve the same SPA page (deep-link refresh). `/assets` and `/react/assets` both mount `react-dist/assets` (backward compat); `GET /react` and `GET /react/` 308-redirect to `/`.

**Verification:** `curl -s -o /dev/null -w '%{http_code}' http://host:18328/settings` returns 200 with the React HTML; `http://host:18328/react` returns 308 → `/`; frontend tests assert `window.location.pathname` (`/apikeys`, `/`) after navigation.

### React UI tests must run via npm test in app/ui/react

**Problem:** Running `npx vitest` from the repo root (no local vitest, no vite config with jsdom) installs a fresh vitest, runs with the node environment, and fails confusingly (no `document`, real network attempts, hung polls).

**Fix:** Always run frontend tests with `npm test` in `app/ui/react`. The local `vitest.config` (jsdom + `src/test/setup.js`) is picked up only there. Frontend test files live next to the code (`src/*.test.jsx`, `src/utils/*.test.js`, `src/components/*.test.jsx`).

**Verification:** `cd app/ui/react && npm test` → all test files green.

### Filesystem rollback hazard on this host

**Problem:** Edits under `/www1/...` occasionally reverted after a container restart (lost `server.py` changes, lost frontend test files), with no error reported by the edit/write tools.

**Fix:** After making changes and before relying on them, re-verify the file content (e.g. `grep`/`cat`), rebuild React (`npm run build`), and restart the container. Keep changes small and re-appliable; re-check critical files after each `docker restart jellysort`.

**Verification:** After a restart, confirm `grep react_redirect app/ui/server.py` and `grep -c 'rel="icon"' app/ui/react/index.html` still match.

### MCP auth + admin pages

**Design:** Single-token auth via `JELLYSORT_MCP_TOKEN` (env var, `.env`). When set, every `/mcp` request must present it as `Authorization: Bearer <token>` or `X-API-Key`; when empty, MCP is open (no auth). Deprecated aliases `MCP_DEFAULT_TOKEN` and `ADMIN_UI_TOKEN` are accepted as fallbacks. The activity log line appends `as <user>` (`admin` on valid token, `anonymous` when open). Full write-up: `docs/backend/auth.md`.

**Key code locations:**
- `app/core/auth.py` — `require_mcp_auth` dependency + `MCPUnauthorizedError`; handler in `app/main.py:273`.
- `app/core/config.py` — `Settings.mcp_token` property resolves `JELLYSORT_MCP_TOKEN` → `MCP_DEFAULT_TOKEN` → `ADMIN_UI_TOKEN` fallback chain.
- `app/services/env_manager.py` — `ENV_SPEC` manifest drives the Settings page. Only `JELLYSORT_MCP_TOKEN` is in `ENV_SPEC` (the old `MCP_ALLOW_UNAUTHENTICATED`, `MCP_KEYS_FILE`, per-key API key management have been removed). `apply` classification: Jellyfin/incomplete-download-detection/MCP-UI vars are `live` (read via `get_settings()` per request, which re-parses `.env`); model/paths/`WEB_UI_*` vars are `restart` (baked into the `ScanManager` snapshot). `update_env` validates via `Settings(**merged)` where `merged = {**_read_dotenv(), **updates}`, rewrites `.env` preserving comments, calls `reload_settings()`, and returns `{appliedLive, needsRecreate}`.
- `app/ui/server.py` — `/api/admin/env` (Settings page CRUD). **Routes are under `/api/admin/*`, not `/admin/*`**, because the React apiClient prepends `/api`. All admin routes use `require_panel_auth` (the UI login), not a separate token.
- React: `TopBar.jsx` nav (Scan & Move / Settings), `SettingsPage.jsx`, page switching in `App.jsx` via `state.page`. The standalone `ApiKeysPage.jsx` has been removed — MCP key management is now a single token in Settings.

**Live config reload:** `.env` is bind-mounted into `/app`, so Settings saves take effect on disk instantly. `reload_settings()` re-parses `.env` via `_read_dotenv()` and resets the `Settings` cache (`reset_settings()`); `.env` is fed as init kwargs to `Settings` (no `os.environ` patching). This makes `live` vars take effect on the next per-request read without a restart. `restart` vars need `docker compose up -d --force-recreate`.

**Verification:** `python3 -m pytest tests/` (388 backend tests incl. `test_mcp_auth.py`, `test_env_manager.py`, admin endpoint tests in `test_ui_api.py`). Frontend: `npm test` in `app/ui/react` (112 tests).

### MCP hints must drive the agent autonomously (never "ask the user")

**Problem:** Agents using the MCP stopped after every tool call ("Want me to check progress?", "Should I confirm?") because the server's own `next`/`llm_instructions` said "Ask the user if they want to check progress. Do not call any tool automatically." They also grepped a huge report to find one release.

**Rule:** A user request to scan/move downloads is the approval for the whole chain: scan → progress → report → confirm → confirm progress → summary. Hints in `app/main.py` (tool handlers, `MCP_SERVER_INSTRUCTIONS` returned from `initialize`) and `app/services/presenters.py` (`format_scan_progress`, `format_confirm_progress`, `format_scan_report`, `report_next_step`) must tell the agent to continue, never to ask. Only ask on genuine ambiguity or before `downloads_scan_delete_items`.

- Progress tools take `waitSeconds` (default 30, clamped 0–55; `_wait_while_running` polls once a second and returns as soon as the scan/confirm stops running), so one call is the "sleep 30s and check" step. The agent doesn't need its own sleep tool.
- Report tool takes `search` (`_item_matches_search`: every token must match name/source/target, case- and punctuation-insensitive, glued spelling allowed) → `summary.matched`, `search_hint` when empty.

**Verification:** `tests/test_mcp_autonomous_workflow.py`.

### MCP tool surface: compact lists, detail tools, spec names, isError

**Problem:** `jellyfin_library_items` gave only per-series totals (no episodes per season, no episode languages); adding detail to the list tool would bloat every browse. Separately: spaced tool names (`get jellyfin library items`) break spec-strict clients, no tool had annotations, five near-identical release-tracker tools (`... next release` vs `... next releases`) confused the model, library items made one `/Shows/{id}/Seasons` call per series, and tool failures came back as JSON-RPC errors that many clients hide from the model.

**Rules:**
- **Lists stay compact, detail is a second call.** `jellyfin_library_items` returns movies `name/type/year/path` and series `name/type/ongoing/path/season_count/episode_count` only (no languages, no `MediaStreams` in Fields). Series totals come from one library-wide Season query (`JellyfinClient._library_season_totals`: season `ChildCount` sum, season 0 excluded; verified identical to the old per-series numbers on the live server). `downloads_recent_files` mirrors that shape.
- **`jellyfin_item_details`** (`JellyfinClient.get_item_details`, args `libraryName` + `name`, legacy `seriesName` accepted, optional `season`): series → `_get_series_episodes` (one `/Shows/{id}/Episodes` call incl. virtual items): per season `episode_numbers` ranges, `missing_episodes` gaps, `aired_not_downloaded`/`upcoming` from `LocationType=Virtual` items (empty unless Jellyfin has missing-episode metadata — this server currently has none), languages, `language_groups` when they differ, `episode_list` with `season`; `IndexNumberEnd` expands multi-episode files; season 0 flagged `specials`, excluded from totals. Movie → `_movie_details` (`/Items?Ids=` with `MediaSources`): runtime + per-version path/size/container/resolution/codec/audio tracks/languages.
- **Names** are snake_case (`^[a-zA-Z0-9_-]{1,64}$`). Old spaced names are call-only aliases (`MCP_TOOL_ALIASES`; internal dispatch keys are still the old names). Hint/description text must reference the new names. Release tracker = `release_tracker_lookup` (`seriesName` → one marker, `dueOnly` → due, neither → list) + `release_tracker_update` (`action=store|delete`), routed by `_resolve_tool_name`.
- **Every tool has `title` + `annotations`** (`readOnlyHint`/`destructiveHint`/`idempotentHint`/`openWorldHint`). Destructive: `downloads_scan_confirm`, `downloads_scan_delete_items`, `release_tracker_update`.
- **Tool failures are `isError: true` results** (`{"error": msg}` text), converted in one place: `mcp()` wraps `_mcp_dispatch()`; only unknown tool (`-32601`) stays a JSON-RPC error. Handlers may keep using `_mcp_error_response`. The activity log reads `isError` as ❌.
- **`jellysort_panel_link`** returns the panel LAN URL + Scan/History/Settings links. Resolution: `PANEL_PUBLIC_URL` → MCP request `Host` header (skipped when loopback or the internal port 18327) → `JELLYFIN_BASE_URL` host + `PANEL_PORT` (flagged as a guess). Never hardcode an IP (see the dynamic-domain rule). Tests: `tests/test_mcp_panel_link.py`.
- `initialize` echoes a supported client `protocolVersion` (`2025-06-18`/`2025-03-26`/`2024-11-05`).

**Verification:** `tests/test_jellyfin_item_details.py` (details, batching, aliases, routing, isError, protocol), `tests/test_mcp_errors.py::test_mcp_tools_list_includes_scan_progress_tool` (names, count 17, annotations).

### Test suite counts

Backend `python3 -m pytest tests/` runs **510 tests** (uses the container: `docker exec jellysort python3 -m pytest`). Frontend `npm test` in `app/ui/react` runs **168 tests**. Keep both green after changes.

On a dev box without the container (host Python too new for the pinned `pydantic-core`), run the suite in the Dockerfile's base image: `docker run --rm -v "$PWD":/app -w /app <FROM digest> sh -c 'pip install -q -r requirements.txt pytest && python -m pytest tests/ -q'`. ~23 MCP tests then fail with HTTP 401 because the bind-mounted `.env` sets `JELLYSORT_MCP_TOKEN` — pre-existing test isolation gap, not a regression.

### Browse + retarget (smart correction UI)

**Feature:** The report UI lets a user pick a different target folder for a planned item. Each report item carries `candidateTargets` (scored alternatives incl. `reclassify_as_movie` and "New folder" options) plus `suspect`/`corrected`/`flags`/`correctionNote`. Rows show a "Browse…" button that opens the browse modal (no per-row dropdown — the "Suggested targets" select was removed as useless; browse/search is the correction path).

- Backend routes (all in `app/ui/server.py`, panel-auth protected): `GET /api/browse/roots`, `GET /api/browse?path=`, `GET /api/browse/search?q=`, `POST /api/scans/current/items/retarget` + `/api/scans/{scan_id}/items/retarget`.
- `ScanManager.retarget_item(scan_id, confirm_id, directory, apply_to_group, reclassify_as_movie)` recomputes the target: series → show dir + existing season dir (via `_pick_existing_season_dir`) or `Season {ss:02d}`; movie → `directory / basename`; reclassify → `item_type="movie"` + `directory / directory.name + ext`. 400s: confirmed/running scan, skip item, reclassify+applyToGroup combo, non-root dir, multi-season group with a season-level pick.
- **The source path is ground truth for retargeting** (`_effective_type`): an `SxxEyy` tag in the immutable source filename wins over a mutated `item.item_type`, and `_source_episode_tag` seeds the rebuilt episode filename — so a series→movie→series round-trip fully restores `Season {ss}` + `SxxEyy` (a movie basename never leaks into the series target; a season-level pick uses the parent folder as the show name). Regression: `TestBrowseAndRetarget::test_retarget_series_to_movie_and_back`.
- Frontend: `BrowseModal.jsx` opens on a **combined "All libraries" view** — no root/kind chips to pick first (the user may not know which library the show belongs to). All media roots are listed as folder rows; clicking one browses into it, and the breadcrumb/`..` return to the combined view. Search (`/api/browse/search`) already searches every movie + series root. `AppStore.retargetItem`, `ReportPanel` Browse/Suspect/Corrected badges, `report.js` passthrough of `candidateTargets`/`flags`/`suspect`/`corrected`/`correctionNote`.

**Browse/search must be cheap — never walk the whole tree.** Media roots have 130+ series folders, some with thousands of files per season:
- `_browse_entries` counts videos by direct `iterdir()` only. Show folders (subdirs, no direct videos, no season number) report the count of season subfolders instead of a recursive video count. Recursive `rglob` counting hung the listing (same root cause as the resolver hang).
- `_browse_search_root` is a depth-limited walk (root → show → season, max depth 3) using `os.scandir` (d_type, no stat) with a per-dir child cap (`BROWSE_SEARCH_CHILD_CAP`), junk-name pruning (`BROWSE_IGNORED_NAME_PARTS`: trickplay/extras/sample/…), and results sorted by depth. A full `os.walk` over the roots took ~18s; the depth-limited scandir walk takes ~0.3s.
- Browse/search read roots from `request.app.state.scan_manager._config`, **not** `get_config()` — the global settings read the real `.env` media roots and must not be trusted for UI listing.
- **Resolve takes the full file target, not the dirname.** `BrowseModal.jsx` passes `item.targetPath` verbatim to `GET /api/browse/resolve`; `_browse_resolve_target` starts at `dirname` for file paths and at itself for existing dir paths (so a pre-stripped `Season 01` dir no longer walks up to the show folder). Never strip in both places — that double-strip opened every replace-item one level too high.

**Verification:** backend `tests/test_ui_api.py::TestBrowseAndRetarget` (5 tests: listing/season numbers, out-of-root + missing-dir 400s, search, movie retarget, retarget validation); frontend `BrowseModal.test.jsx` (drill-down + retarget POST body, search hit) and `report.test.js` (candidate passthrough). Backend suite is 390 tests, frontend 73.

### Confirms are queued, not rejected, when a move is already running

**Problem:** Clicking Confirm/Start Move while a move was running showed "A move is already running — wait for it to finish" and dropped the request.

**Fix (backend queue is the source of truth, frontend mirrors it):**

- `ScanManager` gains `self._confirm_queue` (list of dicts: scan_id, item_ids, source_paths, source_prefixes, total). `confirm_scan` no longer raises 409 when `confirm_status == "running"` — it computes the total, appends to the queue, and returns the scan immediately.
- `_start_confirm(...)` is the extracted "start a batch" helper (resets `confirm_processed`/baselines, sets `confirm_status="running"`, creates the task). `_run_confirm_task` ends with `finally: self._start_queued_confirms(scan_id)`, which pops the next queued batch and starts it synchronously — so the frontend never observes a `completed` state while batches remain queued (the backend flips straight back to `running`).
- `_run_confirm_task` recomputes `scan.confirm_total = len(selected_items)` so queued batches whose items were confirmed by an earlier batch show accurate totals.
- `ScanPlan` gained `confirm_queue_length`/`confirm_queue_items`, refreshed by `_update_confirm_state`. `format_confirm_progress` exposes `queue_length`/`queue_items` and mentions the queue in `next`. UI server `_confirm_started_response` and the MCP `downloads_scan_confirm` handler return a "was queued" message when `queue_length > 0`.

**Frontend** (`app/store/AppStore.jsx`):
- The three `confirmActive` toast-blocks in `openConfirmModal`/`confirmSelected`/`confirmGroup` were removed — the modal opens and Start Move always POSTs.
- `runConfirm` reads `result.queue_length`: when `> 0` it pushes `{ itemIds }` to `pendingBatchesRef`, toasts "Added to queue — will start after the current move finishes", and does NOT rebuild the transfer queue (the running batch's toast queue stays intact). When `0` it starts immediately as before.
- `pollConfirmProgress` detects a queued batch starting via `result.status === 'running' && p < confirmStateRef.current.completed` (processed reset = new batch), pops `pendingBatchesRef`, rebuilds the transfer queue, resets `confirmStateRef`, and toasts "Queued move started". The button/label and transfer header append "· N queued".
- `ConfirmModal` shows a warn box ("A move is already running — this batch will be added to the queue…") when `confirmActive`.

**Verification:** backend `tests/test_scan_errors.py::test_confirm_queues_batch_behind_running_move` (two confirms, first runs, second queued, both complete, moved=3); frontend `App.test.jsx` "queues a confirm batch instead of blocking…" and `Toasts.test.jsx` queued-batch header cases. Backend suite is 390 tests, frontend 73.

### Report UI and History UI must stay in sync

**Problem:** `ReportPanel.jsx` (scan report rows) and `HistoryPage.jsx` (confirmed-group rows) render the same row chrome — action badge, type label, cross-drive/suspect/corrected badges, `PathPills`, editable target + link-toggle, `target-tools` Browse button — but the markup was duplicated. Fixes applied to one side (browse-btn sizing, toolbar borders, cross-drive verdict, badge labels) silently diverged from the other.

**Rule:** shared row chrome lives in shared code; both pages consume it. Any visual/behavioral change to a report row must be mirrored to the history row and vice versa.

- Shared helpers (`app/ui/react/src/utils/report.js`): `typeLabelFor`, `actionLabelFor`, `isCrossDriveItem`, `compareReportItemsAsc`, `computePathSync` — all accept camelCase (report) and snake_case (history) shapes. Never inline a one-off label/verdict in either page; use the helper. History adapts its edit state (`{ ...item, _liveTarget: isEdited ? edited : undefined }`) instead of reimplementing the verdict.
- Shared component (`PathPills.jsx`): tolerates both shapes and missing `pathExists` (treats as nothing-exists). Callers pass the item through directly.
- Shared component (`TargetPathEditor.jsx`): library-root dropdown + remainder input as one joined group (report + history rows). `splitTarget`/`joinTarget` in `utils/report.js` (longest-prefix match, slash-terminated root); roots cached once in `AppStore.libraryRoots` via `GET /api/browse/roots`; full-path paste passes through so the dropdown re-splits it.
- Shared CSS (`theme.css`): `.action-cell`, `.path-cell`, `.target-tools`, `.browse-btn`, `.link-toggle` (+`.active`), `.crossdrive-badge`, `.suspect-badge`, `.corrected-badge`. Never duplicate row styles as inline `style={{...}}` in either page — the duplicated link-toggle style block was the concrete smell that motivated this rule. When extracting an inline style to a class, qualify the selector so it beats `button.small` (e.g. `button.small.link-toggle`, not bare `.link-toggle`) — otherwise `button.small`'s `padding: 5px 12px` wins on specificity and the button renders broken on both pages.
- **Intentional divergences (do not "sync" away):** History-only Trail/Status columns, Undo + Save & Move Again, conditional Delete (`source_exists`); Report-only search highlight, selection checkboxes, Confirm/Update Paths, skip rows.

### History undo appends the trail and hides the button

**Problem:** After Undo the item `status` showed `undone` but the trail popup missed the undo hop, and the Undo button stayed visible so a second undo could be attempted.

**Fix:**
- Backend: `mark_undone(history_id, confirm_ids, db_path)` (`app/services/history_store.py`) marks only the actually-restored items (skipped ones keep their status) and appends each restored item's `source_path` to its `path_history_json` trail (`source → target → source`), guarded against double-append. `api_history_undo` (`app/ui/server.py`) collects restored `confirm_id`s and passes them through.
- Frontend (`HistoryPage.jsx`): the Undo button renders only when NOT every item is `undone` (`allUndone`); the trail popup labels the last hop `undone` when `item.status === 'undone'` (muted badge like `source`) and the footer appends `• undone`.

**Verification:** `tests/test_history_store.py::TestHistoryUndo::test_undo_appends_trail_and_marks_only_restored`; `HistoryPage.test.jsx` "hides Undo and shows the undone hop once everything is undone". Full suites: backend `docker exec jellysort python3 -m pytest tests/`, frontend `npm test` in `app/ui/react`.

**Verification:** `npm test` in `app/ui/react`, then `npm run build` + `docker restart jellysort`.

## Plans

The `plans/` directory holds **active** project plans and roadmap documents.
Each plan is a markdown file, named with a leading number (e.g.
`07-...-md`). When working on a plan, reference the plan file path in
conversations and use it as a checklist. Plans can be created, implemented
incrementally, and marked complete within the same file.

**Completed plans are absorbed into `docs/` and deleted** — the plan files
03–06 (MCP auth + config pages, standalone UI + login, confirm queue +
background moving, smart correction) are all fully implemented and their
durable knowledge now lives in `docs/` (backend/auth.md, services/,
web-ui/). Do not recreate them; the `docs/` sections (plus the pattern blocks
above) are the single source of truth for those features.

## Execution Rules

### No shortcuts — implement exactly as specified

Do not shortcut, stub, or partially implement a requested feature to save time. If the spec says “show history as groups exactly like the Scan report, with full Source → Target, filters, and Move again,” implement the full grouping, filtering, and confirm flow — not a flat table. If unsure, ask and wait for a `go` before proceeding.

## Project Learnings

Keep this section for durable lessons that do not fit under commands, project rules, release workflow, or known patterns.

When learning new project knowledge:

1. Read the existing local AGENTS.md first.
2. Search for a matching section or related learning.
3. Update the closest existing section first.
4. Add a new block only if the learning is truly unrelated.
5. Do not create dated diary-style entries.
6. Do not duplicate information already stored in another section.
