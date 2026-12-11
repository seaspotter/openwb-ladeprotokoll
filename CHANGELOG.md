# Changelog

Format loosely follows [Keep a Changelog](https://keepachangelog.com/).
Versions follow [semver](https://semver.org/); see `DEVELOPMENT.md` for
what that means in practice for this project.

## [Unreleased]

### Changed
- `fastapi` 0.165.1 → 0.167.0 (further than Dependabot's own PR
  proposed, which only reached 0.165.2) -- 0.165.2 through 0.167.0 are
  all purely additive feature/fix releases (lifespan dependencies,
  `Annotated` deps in `dependencies=` lists, an OTel logging fix), no
  `starlette` floor change (stays at the already-installed 1.9.0).
- `cryptography` 50.0.2 → 51.0.1 -- a major version bump, checked against
  its changelog for anything affecting `pdf_signing.py`'s X.509 usage
  (plain RSA cert generation, `BasicConstraints`/`KeyUsage` only -- no
  DSA, no SAN/`ExtendedKeyUsage`/`CertificatePolicies`, nothing the
  version's stricter-parsing or PKCS#7-certificate-ordering changes
  touch). Verified with the full test suite, including the real
  end-to-end generate-cert/sign/validate round trip in
  `test_pdf_signing.py` (the one `CryptographyDeprecationWarning` seen is
  pyhanko's own DSA import path, not anything this app exercises).
- `fastapi` 0.165.0 → 0.165.1 -- patch release, Swagger UI multi-file
  upload fix plus translation updates only. `starlette` stays at the
  already-installed 1.9.0.

## [0.5.7] - 2026-11-20

### Changed
- UI restyled to align with Quartz (openWB's own dashboard look, see
  `.claude/skills/quartz-design`): cards/panels/modal/inputs now 14px/10px
  radius instead of 6-8px, buttons and icon buttons fully round (header
  icon buttons 26px, 22px on narrow screens) instead of 32px square,
  icons `stroke-width` 1.8 instead of 2. Palette tokens now match
  Quartz's exact values (dark-mode accent is now the same `#2563eb` as
  light mode, not a separately lightened `#4da3ff`). `statistik.html`'s
  Chart.js bars (Netz/PV/Speicher/Ladepunkt) now read their colors from
  the new entity tokens instead of a hardcoded hex list -- "Netz" stays
  slate (`--consumption`), not Quartz's own red `--grid` token, since
  grid energy usage is a normal data series here, not a fault. Tokens and
  base component CSS move out of three separately-duplicated inline
  `<style>` blocks (`index.html`/`statistik.html`/`report_review.html`)
  into one new `app/static/theme.css`. Header nav links (`a.nav-btn`)
  now share the same 13px font-size as every other control instead of
  falling back to the browser default -- the one rule the stylesheet
  consolidation above had missed. The dark/light switch is now an
  actual slide toggle (Quartz's own toggle recipe) instead of a sun/moon
  icon button.
- `index.html`'s session list and `report_review.html`'s filter form now
  default their "von" date to 30 days ago on first load, instead of
  rendering every session ever fetched (hundreds to thousands of rows)
  before any filter is applied.

## [0.5.6] - 2026-11-20

### Changed
- `pyhanko` 0.38.1 → 0.38.2 -- no dependency or breaking changes, just
  bug fixes (notably "enforce hex encoding on signature /Contents").
  Not yet proposed by Dependabot; found while checking the rest of the
  dependency surface after the `fastapi` bump below. Verified with the
  full test suite, including the real end-to-end
  generate-cert/sign/validate round trip in `test_pdf_signing.py`.
- `fastapi` 0.162.3 → 0.165.0 (further than Dependabot's own PR proposed,
  which only reached 0.163.1) -- verified it doesn't force a `starlette`
  upgrade (stays at the already-installed 1.9.0, well above 0.165.0's new
  `>=1.6.0` floor, up from `>=0.46.0`), so the `TemplateResponse`-signature
  risk from a past incident doesn't apply here. Checked specifically
  against 0.163.2's query/header/form parameter extraction refactor via a
  real `TestClient` request through `/api/sessions` (mixed int/str/date
  query params) reaching the handler body cleanly, plus real
  `TemplateResponse` renders of `index.html`/`statistik.html`.
- Docker base image `python:3.12-slim` → `python:3.15-slim` (Dependabot
  PR #23) -- the `fastapi`/`mcp`/`starlette` conflict that used to block
  this (see the `[0.4.0]` entry below) was already resolved by the `mcp`
  2.3.0 upgrade; confirmed by this exact bump actually building and
  passing CI. Also fixed the Dockerfile comment above `FROM`, which still
  warned of that now-resolved conflict.

## [0.5.5] - 2026-11-14

### Changed
- Full code-review cleanup pass: removed three genuinely dead functions
  kept alive only by their own unit tests (`price_entries.corrected_cost`
  -- `decide_price` already calls `corrected_cost_breakdown` directly;
  `sources.Source`, a dataclass never instantiated anywhere;
  `chargelog_parse.natural_key`, superseded by Postgres's own `ON
  CONFLICT` natural-key enforcement) -- their valuable test coverage was
  migrated to call the real functions directly, not just deleted.
  Extracted a tiny `_sources_changed()` helper in `web.py` for the
  `HX-Trigger: sources-changed` response-header pattern that was
  repeated verbatim across five route handlers. Trimmed several module
  docstrings that had grown into multi-paragraph historical narrative
  over a few rounds of changes, keeping only the load-bearing "why"
  facts (units, invariants, security notes) -- the history itself
  belongs in git/this CHANGELOG, not a standing code comment. Fixed
  several now-stale documentation references to the removed functions
  (`CLAUDE.md`, `DEVELOPMENT.md`, `ROADMAP.md`), a missing "digital PDF
  signing" entry in `README.md`'s feature list, and `ROADMAP.md`'s
  "Done" section header, which had been pinned to the very first release
  despite the list having grown to cover dozens of releases since.
- Retired the `dev`+`main` branch split -- `main` is the only branch
  now, fits better now that this project is in maintenance rather than
  active feature development. Day-to-day work and fixes go straight to
  `main` via a PR (or a direct commit/push for the repo owner). If a
  deployment's self-update is still checked out on `dev`, switch it to
  `main` -- `dev` no longer receives new commits.

### Added
- Dependabot PRs now auto-merge when they're low-risk by this project's
  own track record: GitHub Actions bumps, and pip patch-level bumps
  except `fastapi`/`mcp`/`starlette` and the Docker base image, which
  have each broken something before even with CI green. Requires the
  new `pytest`/`build` checks below, now required via branch protection
  on `main` (merging into it only -- the repo owner's own direct push
  for releases is unaffected).
- Two GitHub Actions workflows run on every pull request now (including
  Dependabot's), not just pushes to `main`/tags: `tests.yml` (the
  pure-logic `pytest` suite) and `pr-build-check.yml` (builds the Docker
  image, amd64 only, never pushed). Added after a Dependabot PR bumping
  the Dockerfile's Python base image merged cleanly -- `pytest` never
  touches the Dockerfile -- but broke `pip install` inside the image
  outright, only caught after merging to `main`.

### Fixed
- Bare `pytest` (no `python -m`) couldn't find the `app` package at all
  (`ModuleNotFoundError`) -- it only adds `tests/` itself to `sys.path`,
  not the repo root. This went unnoticed because every local run used
  `python -m pytest`, which masks it by prepending `cwd` itself; the new
  `tests.yml` workflow runs the bare `pytest` this project's own
  `CLAUDE.md` documents as the command, surfacing it immediately. Fixed
  via `pythonpath = ["."]` in `pyproject.toml`'s new
  `[tool.pytest.ini_options]` section.

## [0.5.4] - 2026-11-06

### Changed
- `python-multipart` 0.0.32 -> 0.0.33, `pytest`/`pytest-asyncio` (dev-only)
  9.1.1 -> 9.2.0 and 1.4.0 -> 1.4.1.post1. The `pytest` bump needed a
  manual commit rather than merging its Dependabot PR directly -- the
  PR conflicted after `pytest-asyncio`'s own adjacent-line bump landed
  first; resolved by bumping `pytest` on top of that, verified together
  (`pip check`, full `pytest`) before pushing.

## [0.5.3] - 2026-10-31

### Changed
- `fastapi` 0.156.8 -> 0.162.0 (pulls `starlette` 1.10.0, a minor bump
  within the already-migrated 1.x line -- no further `TemplateResponse`
  signature change, verified with the same route-check script as the
  previous bump before merging). `pytest-asyncio` 1.4.0 -> 1.4.1
  (dev-only test dependency, patch bump).

## [0.5.2] - 2026-10-24

### Changed
- `fastapi` 0.115.0 -> 0.153.0 (plus the mechanical `pyhanko`/GitHub
  Actions Dependabot bumps alongside it). This pulls in `starlette`
  1.9.0, a real major version jump (`fastapi`'s own constraint has no
  upper bound, so there was no avoiding it this time) -- the exact same
  breaking change that forced `openwb-logger`'s `v0.8.2` hotfix:
  `Jinja2Templates.TemplateResponse()`'s signature is now strictly
  `(request, name, context=None, ...)`, `request` first. Migrated all
  20 call sites in `app/web.py` from the old `(name, {"request":
  request, ...})` form (three times as many as `openwb-logger` had,
  given this project's much larger htmx surface) -- verified this time
  with real `TestClient` HTTP requests through every one of them (GET
  and the POST/PUT panel-mutation paths), not just `pytest`/import
  success, plus a live MCP client session and a full Playwright pass,
  exactly the verification depth that should have caught the sibling
  project's bug before it shipped.
- `fastapi` 0.153.0 -> 0.156.8 (Dependabot rebased its own open PR to
  this newer target once 0.153.0 landed above) -- resolves to the same
  `starlette` 1.9.0 already in place, so no further migration needed;
  verified with the same route-check script before merging.

## [0.5.1] - 2026-10-16

### Changed
- Resolved the remaining pip-ecosystem Dependabot PRs: `weasyprint`
  63.1 -> 70.0 (fixes the four WeasyPrint CVEs Dependabot flagged,
  including a high-severity EPS/Ghostscript RCE and an SSRF-protection
  bypass), `uvicorn` 0.32.0 -> 0.54.0, `httpx` 0.27.2 -> 0.28.1,
  `asyncpg` 0.30.0 -> 0.32.0, `cryptography` 50.0.1 -> 50.0.2, and
  `mcp` 1.29.0 -> 2.3.0 (fixes the medium-severity unbounded-session-
  accumulation advisory; mcp 2.x's `streamable_http_app()` also now
  bounds sessions by default, `max_sessions=10000`/
  `session_idle_timeout=1800s`). `fastapi` deliberately left at
  0.115.0 -- confirmed via a dry-run dependency resolve that mcp 2.3.0
  doesn't actually require a newer `starlette` on Python 3.12 (the old
  "mcp 2.x needs starlette>=0.48" pin comment only applied under Python
  3.14+), so there was no need to touch it, avoiding the exact
  `fastapi`/`starlette`-major-version `TemplateResponse` breakage the
  sibling `openwb-logger` project hit (and had to ship a hotfix release
  for) after voluntarily bumping `fastapi` alongside its own mcp 2.x
  upgrade.
  mcp 2.x renamed `mcp.server.fastmcp.FastMCP` -> `mcp.server.mcpserver
  .MCPServer` and moved `streamable_http_path`/`transport_security` from
  the constructor onto `streamable_http_app()` -- migrated
  `app/mcp_server.py`/`app/main.py` accordingly (`@tool()`/`@resource()`
  and the `session_manager.run()` lifespan pattern are unchanged).
  Merging Dependabot's raw PR diff for this one specifically would have
  broken the app outright at import time (confirmed: `from
  mcp.server.fastmcp import FastMCP` raises `ImportError` under mcp
  2.x, since `requirements.txt` is the only file a Dependabot PR
  touches) -- verified the actual fix with a real MCP client session
  over streamable HTTP (initialize, list_tools, list_resources,
  call_tool, read_resource) against a live server, not just `pytest`/
  import success, plus a real `TestClient` HTTP request through every
  page/htmx-fragment route -- exactly the level of verification
  `openwb-logger`'s own postmortem said should have caught its bug.

### Fixed
- Merged a handful of mechanical Dependabot PRs (GitHub Actions versions,
  the Dockerfile's Python base image) straight to `main` the same way the
  sibling `openwb-logger` project does. Unlike there, the `python:3.14-slim`
  bump broke the image build outright -- `mcp==1.29.0` only requires
  `starlette>=0.48.0` under Python 3.14+, conflicting with
  `fastapi==0.115.0`'s `starlette<0.39.0` pin (a conflict that's been
  latent all along, just invisible under 3.12/3.13, unlike `openwb-logger`
  which is already on much newer `fastapi`/`mcp` pins that don't hit it).
  Reverted to `python:3.12-slim`; a real mcp/fastapi upgrade would need to
  land first before trying that bump again.

## [0.5.0] - 2026-10-16

### Added
- Dependabot, mirroring the sibling `openwb-logger` project's
  `.github/dependabot.yml`: weekly update PRs for `requirements.txt`
  (pip), the GitHub Actions workflows, and the Dockerfile's base image.
  Also enabled GitHub's vulnerability alerts + Dependabot security
  updates at the repo level, both previously off.

## [0.4.0] - 2026-10-01

### Added
- Einstellungen dialog converted to htmx (vendored, same pattern as the
  sibling `openwb-logger`/`knxpilot` projects): Quellen, Preise,
  Fahrzeuge, Verlauf abrufen, and Berichts-Einstellungen are now
  server-rendered fragments instead of client JSON+JS -- every form
  posts/puts/deletes directly via `hx-*` attributes, no more manual
  `fetch()`/DOM-rebuilding JS per panel. Update stays plain JS by design
  (its restart-poll-then-reload behavior doesn't fit the swap model
  cleanly). No user-visible behavior change; price entries now show
  their source name without a client-side lookup table, since it's
  resolved server-side.
- Übersicht's session table/filter also converted to htmx: the filter
  form fetches via `hx-get`, "Jetzt abrufen" is now one server-side loop
  over every enabled source (`POST /hx/fetch-now`) instead of one client
  request per source. Source names and energy/cost figures are formatted
  server-side now, reusing the same German-locale helpers the PDF report
  already used.
- Bericht-erstellen (session selection, price overrides, running totals,
  Bisherige Berichte) converted to htmx too -- the review table's live
  per-row price-override and totals recompute now happen server-side via
  `POST /hx/report-review/totals`, reusing the exact same price-decision
  logic report generation itself uses, so the review table and a
  generated report can never disagree. Report generation itself now
  posts the same session-selection shape to a new form-encoded
  `POST /hx/reports`, sharing `_generate_report` with the existing JSON
  route and the MCP tool. "Vorschau" (renders straight into an iframe,
  persists nothing) deliberately stays plain JS/JSON -- there's no
  fragment to swap into an iframe srcdoc.
- Statistik converted to htmx too, completing the migration across all
  four pages. The two Chart.js charts can't be a plain DOM-swap fragment
  (canvas draws, not HTML), so `GET /hx/statistik` returns the stat
  cards/table as server-rendered HTML plus the same numbers as embedded
  JSON, with a trailing inline `<script>` calling a slimmed-down
  `renderCharts()` that's now purely Chart.js draw calls -- no more
  fetching or building table/stat-card HTML in JS, and no more tracked
  chart instances to `.destroy()` between renders, since the whole
  fragment (canvases included) replaces as one unit each time.
- The three pages' own filter dropdowns (source/vehicle/chargepoint)
  are now htmx-driven too, completing full htmx conversion with no
  remaining JS-populated `<select>`s -- `GET /hx/filters/sources`
  (shared by all three pages), `GET /hx/filters/vehicles` (Statistik's
  unfiltered vehicle list), and `GET /hx/filters/vehicle-chargepoint`
  (Übersicht's/Bericht-erstellen's source-narrowed vehicle+chargepoint
  pair, one request updating both selects via `hx-swap-oob`) replace
  `loadSourceFilter()`/`loadVehicleFilter()`/
  `loadVehicleAndChargepointFilters()`/`onSourcesChanged()`/
  `updateLastFetchDisplay()`/`populateSelect()` everywhere.
- Optional self-signed digital PDF signing (PAdES, via pyhanko): a new
  "PDFs digital signieren (selbstsigniert)" toggle in Berichts-
  Einstellungen embeds a cryptographic signature in every newly
  generated report, confirming the file hasn't been altered since
  generation. The certificate is self-signed and auto-generated on
  first enable -- it carries no identity trust chain, so recipients
  must manually import the downloadable public certificate to see the
  signature as trusted rather than merely intact in a PDF viewer. A
  "Neues Zertifikat erzeugen" action lets the certificate be rotated on
  demand. Unrelated to the existing "Unterschriftzeile im PDF" option,
  which is just a cosmetic blank line for a handwritten signature.

### Fixed
- A `<select>` nested inside a form with its own `hx-target` inherits
  that target instead of defaulting to itself -- the new filter
  dropdowns above initially (silently, no console error) swapped their
  own responses into the surrounding form's target element instead of
  their own `<option>`s. Fixed by adding an explicit `hx-target="this"`
  to each one; caught via Playwright before this ever shipped.
- pyhanko's synchronous `sign_pdf()` runs its own internal
  `asyncio.run()`, which raises when called from inside an already-
  running event loop -- signing always failed when called directly from
  `_generate_report` (an async route handler). Fixed by running it via
  `asyncio.to_thread(...)` instead; caught during integration testing
  before this ever shipped.
- `price_entries.decide_price` recomputed its own cost breakdown a
  second time in `web.py` just to get the per-source components --
  `PriceDecision` now carries the `CostBreakdown` it already computed
  internally. Also trimmed several narrated-history comments down to
  their load-bearing "why" (that detail belongs in git history, not a
  standing code comment).

## [0.3.1] - 2026-09-16

### Fixed
- The `/mcp` endpoint rejected every request from a real LAN address with
  a raw 421 "Invalid Host header". Cause: `FastMCP()` auto-enables
  DNS-rebinding Host-header protection whenever `transport_security`
  isn't explicitly passed and its own (otherwise unused) `host`
  constructor param defaults to `"127.0.0.1"`, allowlisting only
  `localhost`/`127.0.0.1`/`::1` -- a default that assumes FastMCP is
  running its own standalone server bound to loopback, not mounted inside
  another app and reached over the LAN like every other route here.
  Explicitly disabled to match this project's existing no-auth-by-default,
  LAN-trust model. Caught and fixed first in the sibling `openwb-logger`
  project (identical setup, `mcp==1.29.0`), applied here before it ever
  shipped in a release.

## [0.3.0] - 2026-09-04

### Added
- CI: `.github/workflows/release.yml` publishes an actual GitHub Release
  on every `vX.Y.Z` tag push, with the matching `## [X.Y.Z]` CHANGELOG.md
  section as the release notes -- previously `git tag && git push --tags`
  only created the tag itself, so the repo's Releases page kept showing
  an older version as "Latest" until someone ran `gh release create` by
  hand (caught right after tagging v0.2.0, which needed exactly that).
- Self-update finally has a UI: a new "Update" panel in Einstellungen
  (`app/updater.py`'s `GET /api/update/version`/`check`/`POST /api/update`
  routes existed already but were never wired to anything) shows the
  current version and lets you check for and pull an update, restarting
  the app automatically -- same pattern as the sibling `openwb-logger`
  project. On a plain image-only deployment with no bind-mounted git
  checkout (Synology Container Manager, for example), the check/update
  buttons don't appear at all, since there'd be nothing for `git pull` to
  update in place.

## [0.2.0] - 2026-09-04

### Added
- Statistik's corrected cost now prices each session's actual energy mix
  instead of one flat rate over its total kWh: the grid-sourced share
  still uses the matched `price_entries` rate, and two new global
  settings, "PV-Preis" and "Batterie-Preis" (EUR/kWh, default 0, top of
  the "Preise" panel), price the PV- and battery-sourced shares
  (`price_entries.corrected_cost`, `report_settings.pv_price_per_kwh`/
  `bat_price_per_kwh`, `web.py`'s `_query_sessions(..., split_pv_bat=
  True)`). Deliberately scoped to `/statistik` only -- Übersicht, Bericht
  erstellen, and generated reports/PDFs keep the plain flat-rate
  "korrigiert" figure they've always shown, unaffected by these two
  settings. A session with no recorded energy-source split (predating
  this feature) still defaults to 100% grid within the split, matching
  the flat-rate result exactly.
- Statistik's Kosten chart, when showing the corrected basis, is now
  stacked by source (Netz/PV/Speicher, same colors as the Energiequellen
  chart above it) instead of one flat bar, with a totals line underneath
  summing each source across the shown period -- fixes a color collision
  where the flat bar reused the same blue the Energiequellen chart's
  legend uses for "Ladepunkt". Falls back to the previous single-bar
  chart when showing openWB's own cost, which isn't priced per source.
- Every `<label>` in the Einstellungen dialog (not just checkbox labels)
  now renders at a consistent size -- several plain labels ("Kosten-
  Spalte zeigt:", "PV-Preis (€/kWh):") previously fell back to a larger
  default font next to 13px inputs/buttons/table text. Checkboxes get a
  consistent accent-colored size, and the auto-fetch time input gets the
  same border/background styling as every other input in the dialog
  (previously unstyled).
- MCP server at `/mcp` (`app/mcp_server.py`, `FastMCP`, Streamable HTTP
  transport, same pattern as the sibling `openwb-logger` project):
  `search_sessions` (source/vehicle/chargepoint/date filters, same price-
  decision enrichment as `/api/sessions`) and `generate_report` (session
  ids -> a real, immutable, persisted PDF report) tools, plus
  `openwb://sources`/`openwb://report-columns` resources for discovering
  valid parameter values. No new authentication -- same no-auth, LAN-trust
  model as the web UI.
- Monthly/yearly statistics at `/statistik` (`app/statistics.py`): total
  energy and cost per period, plus the grid/PV/battery/chargepoint split
  as absolute kWh (not an averaged percentage, which would misrepresent
  the mix once session sizes vary a lot), a PV-self-consumption KPI, and a
  per-vehicle breakdown table for comparing vehicles against each other
  rather than only against time. Two Chart.js bar charts (vendored locally
  as `app/static/chart.umd.min.js`, not CDN-loaded -- this app otherwise
  has zero external network dependencies and should keep working on a
  fully offline LAN).
- The app's own page headers (`index.html`/`report_review.html`/
  `statistik.html`) now show the lightning-bolt brand icon next to
  "openWB Ladeprotokoll", matching the favicon and the PDF header -- it
  was missing from the actual web UI this whole time.
- Report generation gets a "Kostenbasis" choice (openWB-Wert/Korrigiert)
  right next to the title field in "Bericht erstellen" -- a conscious,
  per-report override of the existing Berichts-Einstellungen default, not
  a change to what that default means. "Bisherige Berichte" shows which
  basis each report actually used; the PDF itself deliberately does not
  (a "Kostenbasis" meta line was tried and removed per user feedback --
  it's a review-time detail, not something the document needs to state).
- The Übersicht and Bericht-erstellen session tables' cost columns
  renamed: "Kosten (openWB)" -> "Kosten (real)", "Kosten (verwendet)" ->
  "Kosten (korrigiert)" -- clearer than "verwendet" for what the second
  column actually shows (the price-corrected/used cost), matching the
  first column's plain "real"-cost framing. Display-only; the underlying
  `cost_openwb`/`cost_used` field names are unchanged.
- `/statistik`'s "Kosten" stat card, chart heading, and "Nach Fahrzeug"
  column now all say which cost basis they're summing (e.g. "Kosten
  (Korrigiert)") -- previously the page never said whether it was showing
  openWB's own cost or the corrected one. "Nach Fahrzeug"'s single
  combined "PV-Anteil" column split into separate Netz/PV/Speicher
  percentage columns, so the grid/PV/battery mix is visible per vehicle,
  not just self-consumption as one number.

### Changed
- Dropped the standalone CSV-export roadmap item -- openWB's own UI
  already offers a CSV export directly, no need to duplicate it here.
- `web.py`'s session-query and report-generation logic extracted into
  `_query_sessions`/`_generate_report` module functions, shared by the
  HTTP routes and the new MCP tools rather than duplicated.
- `_query_sessions` now converts `energy_kwh`/`cost_openwb`/every
  `power_source_*_pct` field to plain `float` before returning, not just
  the price-matching-derived fields -- needed once `statistics.py` started
  doing real arithmetic on them (a bare `Decimal`, which is what asyncpg
  returns for `NUMERIC` columns, doesn't arithmetic against a `float`).

## [0.1.0] - 2026-09-04

First release. Everything below shipped before this project had a
version number, so it's all bundled into this one entry rather than
retroactively split across nonexistent prior releases.

### Added
- Automatic daily fetch is now configurable instead of a hardcoded fixed
  interval: a new "Automatischer Abruf aktiv" checkbox + time picker in
  Einstellungen -> Quellen (`app_settings` table, `GET/PUT
  /api/app-settings`) lets it be turned off entirely, or scheduled at any
  wall-clock time (default `00:05`, shortly after midnight) instead of
  always running 24h after whenever the process last started.
- The overview page (`/`) now shows "Letzter Abruf: ..." — the most
  recent successful fetch across all sources — instead of a one-off
  "N Quelle(n) erfolgreich abgerufen" message that only appeared right
  after clicking "Jetzt abrufen" and said nothing once the page had been
  open a while.
- Vehicle Kennzeichen (license plate) documentation: a new "Fahrzeuge"
  settings panel lists every vehicle name ever seen with an editable
  Kennzeichen field (`vehicles` table, `GET /api/vehicles`, `PUT
  /api/vehicles/{name}`) — openWB itself has no such field, this is purely
  user-entered. A vehicle with a Kennzeichen set has it appended to the
  PDF's "Fahrzeug(e)" line (e.g. "VW ID3 (AB-CD 123)").
- The downloaded PDF's filename is now `"<YYYYMMDD> Ladeprotokoll
  <title>.pdf"` (date-prefixed so files sort chronologically) instead of
  the old `"ladeprotokoll-<id>.pdf"`.

### Changed
- PDF: the "Kosten" cell no longer gets the red highlight for a session
  whose corrected cost diverges from openWB's own value — that stays on
  the overview/review pages (still useful there for deciding what to
  include), but doesn't belong on the final immutable document. Header
  logo-to-title gap widened again, `22px` -> `36px` — still looked too
  close in a follow-up screenshot even after confirming the PDF really was
  using the already-widened template.

### Fixed
- Settings modal couldn't be closed: the double-scrollbar fix below added
  an unqualified `dialog#settings-modal { display: flex }` rule, which
  (ID selector) outranks the browser's own `dialog:not([open]) { display:
  none }` UA rule on specificity — so clicking "×" still called
  `.close()` correctly, but the panel stayed visibly stuck on the page
  instead of disappearing. Scoped the rule to `dialog#settings-modal[open]`
  so it only applies while actually open.
- Settings modal showed two nested scrollbars once its content overflowed
  (`dialog#settings-modal` had a `max-height` but no `overflow: hidden`,
  and `.modal-body`'s own scroll area was a hardcoded `calc(88vh - 56px)`
  guess at the header's height, which could fall short and leave both the
  dialog and the body scrollable at once). Restructured as a flex column
  (header `flex-shrink: 0`, body `flex: 1; min-height: 0`) so only
  `.modal-body` ever scrolls, regardless of the header's actual height.

### Changed
- Third real-usage feedback round (2026-09-04, same day, after a PDF
  header screenshot and a side-by-side comparison with openwb-logger):
  - PDF disclaimer trimmed to one sentence — cut the redundant "changes to
    the source data afterward don't affect this document" follow-up, which
    just restated what "the document is immutable" already implies.
  - More visual space between the PDF header's logo and "Ladeprotokoll"
    title (`gap: 12px` -> `22px` on `header.doc-header`).
  - Every button across `index.html`/`report_review.html`/
    `_settings_modal.html` unified to the same flat, unfilled style — the
    accent-colored `.primary` variant (used on "Jetzt abrufen", "Bericht
    erstellen", "Bericht erzeugen", the report-settings "Speichern") is
    gone; openwb-logger's header has no filled buttons at all, and this
    project's own icon buttons (⚙️/🌙) were also color emoji next to
    otherwise-flat controls, which read as visually inconsistent in a
    side-by-side comparison. Header padding, `h1` font-size/letter-
    spacing, and button/input padding now match openwb-logger's exact
    pixel values.
  - Settings/theme header icons switched from color emoji (⚙️/🌙/☀️, which
    render as an inconsistently-shaped colored pill depending on the OS's
    emoji font) to the same plain `currentColor` SVG/glyph markup as
    openwb-logger and knxpilot (`&#9881;` gear entity, inline sun/moon
    SVGs) — this incidentally fixed a latent bug where the theme icon
    never actually updated on toggle, because the button was missing the
    `id="theme-toggle"` the shared script looked up by.
- Second real-usage feedback round (2026-09-04, same day, after reviewing
  an actual generated PDF and dashboard screenshots):
  - Einstellungen is now a `<dialog>` popup (new `app/templates/
    _settings_modal.html`, a Jinja partial with no route of its own,
    included by both `/` and `/report-review`) opened via a `⚙️` button in
    the header, replacing the standalone `/settings` page from the first
    feedback round -- matches this author's other projects' pattern.
  - Added an explicit 🌙/☀️ theme toggle button, `localStorage`-persisted,
    layered on top of the existing `prefers-color-scheme` default.
  - "Jetzt abrufen" moved into the header on `/`, next to the theme/
    settings buttons, so the page's own filter panel is just filters.
  - Removed `/report-review`'s own PDF-column checklist -- Berichts-
    Einstellungen is now the *only* place columns are chosen. The
    duplication was the likely cause of an earlier "the report settings
    aren't remembered" report: a per-request override there could easily
    look like a forgotten setting.
  - Settings panel order changed to Quellen, Preise, Verlauf abrufen (was
    Quellen, Verlauf abrufen, Preise).
  - New `orientation` setting (portrait/landscape, `report_settings.py`,
    additive `report_settings.orientation` column) -- resolves the
    portrait-vs-landscape back-and-forth from the first feedback round
    with an actual choice instead of a hardcoded default.
  - Fixed a real bug: the source/price "+"-toggled add-forms never
    actually stayed hidden, because `.inline { display: flex }` (a class
    on those forms) beat the browser's own `[hidden]` rule on CSS
    specificity. Fixed with an explicit `[hidden] { display: none
    !important; }` rule.
- First real-usage feedback round (2026-09-04, after testing against a
  real openWB and a real Proxmox deployment):
  - Removed "Dienstwagenabrechnung" everywhere (code, docs, the PDF
    itself) per explicit request — the tool is now framed generically as
    a charging-cost report, not tied to German company-car tax reporting.
  - The PDF's `@page` size flipped back to **portrait** (was landscape).
    With the cost column collapsed to one (see below) and a lean default
    column selection, portrait fits — but selecting most/all columns at
    once can still overflow it, same tradeoff as before landscape was
    tried.
  - The PDF no longer shows its own `report_id` ("Bericht 3" was
    meaningless to a reader) — the user-given title is shown instead; the
    id still drives the file's URL/filename behind the scenes.
  - The PDF's two cost columns/totals ("Kosten (openWB)" and "Kosten
    (korrigiert)") collapsed into a single "Kosten", driven by a new
    `cost_basis` setting (openWB's own value, or the corrected one with
    its existing per-row fallback) — new `app/report_settings.py` and a
    "Berichts-Einstellungen" panel in `/settings`, alongside a
    `default_columns` setting (was: always all columns) and a
    `show_signature_line` toggle (was: always shown; now off by default).
  - PDF rows now sort chronologically ascending (oldest first, latest at
    the bottom, like a ledger) regardless of selection order; the totals'
    "Energie" row is now labelled "Geladene Energie", and "Entladene
    Energie" is omitted entirely when it's zero (true for every session
    seen so far, no V2H/V2G vehicle in the sample data).
  - Vehicle and chargepoint became filterable dropdowns (populated from
    real data, optionally scoped to the selected source) instead of free
    text, on both `/` and `/report-review`; `/report-review` gained a
    chargepoint filter it didn't have before.
  - Price entries gained a `notes` field (already existed in the schema
    and API, never exposed in the UI) — now a form field and a table
    column in `/settings`, since an unlabeled provider+date-range row is
    meaningless months later.
  - Source and price entry "add" forms collapsed behind a "+" icon next
    to their panel headings instead of always being visible.
  - Header navigation across all three pages (`/`, `/settings`,
    `/report-review`) now uses consistent button-styled links instead of
    plain text, with the primary forward action right-aligned.
- Split the single sources+prices dashboard into two pages: `/` is now a
  read-only charge-log overview (filter by source/vehicle/date, a "Jetzt
  abrufen" button that fetches every enabled source's current month) with
  no configuration on it; source and price entry management moved to a
  new `/settings` page.
- Surfaced the backfill endpoint (`POST /api/sources/{id}/backfill`,
  which already existed but had no UI) in `/settings` as "Verlauf
  abrufen": pick a source and a from/to month to pull in history older
  than the current month, which neither the daily scheduler nor "Jetzt
  abrufen" ever touch.

### Fixed
- CI's Docker image build failed outright (`docker-publish.yml`, caught on
  the first push to GitHub): `Dockerfile` installed `libcairo2` and
  `libgdk-pixbuf2.0-0` for WeasyPrint per older install guides, but
  WeasyPrint 53+ (we're on 63.1) dropped that dependency entirely -- PDF
  output goes through its own `pydyf` backend now, images through Pillow,
  both plain pip packages already in `requirements.txt`. Debian trixie
  (the current `python:3.12-slim` base) renamed/dropped
  `libgdk-pixbuf2.0-0` with no direct replacement in its default repos,
  which is what actually broke the build; the real fix is removing both
  now-unnecessary packages (confirmed via WeasyPrint's own FFI bindings
  module, which only references `pango`/`pangoft2`/`fontconfig`/
  `harfbuzz`), not chasing the renamed package.
- `chargelog_parse.py` had the openWB UI's "Energie" and "Energie seit
  Anstecken" columns swapped (`imported_since_mode_switch` is the per-row
  figure to sum for a report total; `imported_since_plugged` is
  cumulative since plug-in and would have double-counted energy across a
  multi-segment charging session), and parsed `time.time_charged`
  ("Dauer") as "H:MM:SS" when the real format is "H:MM" — both caught by
  cross-checking against a real CSV export of the Ladeprotokoll UI.
  `sessions.power_source_grid/cp/bat/pv_kwh` renamed to `..._pct`: these
  are percentage shares (0-100), not kWh amounts.
- A follow-up cross-check against an actual `chargelog-*.json` file (as
  opposed to its CSV export, which already has these converted) found two
  more: `time.begin`/`time.end` are `"MM/DD/YYYY, HH:MM:SS"` strings, not
  epoch numbers as previously assumed; and every energy figure
  (`imported_since_*`, the chargepoint meter readings) is in Wh rather
  than kWh, and `power_source.{grid,cp,bat,pv}` are fractions (0.0-1.0)
  rather than already being 0-100 percentages. `chargelog_parse.py` now
  converts both on the way in.

### Added
- Report generation: `app/report_build.py` (pure -- sessions + selected
  columns + price decisions -> formatted rows/totals/price-basis block)
  and `app/pdf_render.py` (one Jinja2 template rendered as either an HTML
  preview or, via WeasyPrint, the final PDF). New routes:
  `POST /api/reports/preview` (nothing
  persisted), `POST /api/reports` (inserts an immutable `reports` row plus
  one frozen `report_sessions` snapshot per included session, stores the
  rendered PDF bytes), `GET /reports`, `GET /reports/{id}`,
  `GET /reports/{id}/pdf`, `DELETE /reports/{id}`. New review UI at
  `/report-review`: filter sessions, toggle PDF columns, override the
  auto-matched price per row, live client-side totals, preview, generate,
  browse past reports. Verified end to end against a real (embedded,
  disposable, no-root) Postgres, not just unit tests -- see
  `DEVELOPMENT.md`.
- Electricity price correction: `price_entries` CRUD routes, a "Preise"
  panel in the dashboard, and pure match/precedence + corrected-cost logic
  (`app/price_entries.py`) — an entry is scoped per source and/or vehicle
  (both nullable as wildcards), ranked by specificity when several match,
  and priced against `energy_kwh` (never the cumulative
  `energy_since_plugged_kwh`). `/api/sessions` now includes each session's
  matched price decision (provider, corrected cost, delta, and whether the
  delta exceeds the 0.01 flag threshold).
- Daily background fetch scheduler: refetches every enabled source's
  current month once at startup and then every 24h, reusing
  `fetch_service`'s per-source lock so it can't race a manual fetch-now or
  backfill (`app/scheduler.py`, started as an `asyncio` task in
  `app/main.py`'s lifespan).
- Initial project scaffolding: Docker + Postgres setup, schema bootstrap
  for `sources`, `sessions`, `price_entries`, `reports`, `report_sessions`
  (`app/db.py`).
- Source configuration with `base_url` validation/normalization
  (`app/sources.py`).
- Charge-log JSON parsing into normalized session rows, with a natural
  key of `(source_id, chargepoint_serial_number, time_begin)`
  (`app/chargelog_parse.py`).
- openWB HTTP client for `data/charge_log/<yyyymm>.json`
  (`app/openwb_client.py`).
- Fetch orchestration with idempotent upsert and a per-source lock, so
  manual, scheduled, and backfill fetches can't race
  (`app/fetch_service.py`).
- Sources dashboard web UI (add/list/delete sources, manual "Jetzt
  abrufen" trigger) and optional in-app self-update, mirroring
  `openwb-logger`'s pattern.
