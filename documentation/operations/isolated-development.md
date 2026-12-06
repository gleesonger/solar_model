# Isolated development walkthrough

Run from the repository root with dependencies installed as in [development and testing](development-and-testing.md). Ordinary launchers use the configured database/hardware; there is no built-in `--demo` mode.

## Live-data development preview

Develop and review in the checkout before publishing to `master`. Keep a private working set in ignored `config/dev/`: copy the live `config.yaml` and create `solar.db` using SQLite's backup API against a read-only source connection. Do not copy a live SQLite file directly while writers are active. Never open production with the application's migrating `open_database()` during development.

Check the copied `database.path` before launch: it must resolve to the development copy. A relative `solar.db` resolves under the preview's `/config` working directory; an absolute production path must be changed in the ignored dev config. Verify the separate data mount and preview port before starting the process.

Refresh when the development working set is absent or stale. Record when it was copied and assess whether newer history is needed for the task; do not refresh on every restart. Preserve recently copied data and local config/database edits. Before replacing an existing working set, stop its preview and get the user's direction if replacement would discard local work. Keep live settings, databases, and refresh notes out of commits.

Verified preview setup on 2026-12-06:

- Checkout: `/workspace/solar_model/solar_model` inside CloudCLI, backed by `/home/ger/media-server/config/cloudcli/workspace/solar_model/solar_model` on `ger@media-server`.
- Live source: `/home/ger/media-server/config/solar-model/{config.yaml,solar.db}`. The first development copy was made on 2026-12-06; SQLite `quick_check` returned `ok`.
- Separate container: `solar-model-dev`, with the checkout mounted read-only at `/app`, `config/dev` mounted writable at `/config`, and `PYTHONPATH=/app`. Use the existing production image's Python 3.12/dependencies, with its entrypoint overridden to `python -m solar_model.dashboard.app`. Pin the resolved image ID; disable Watchtower for this preview. Dependency changes require a separate development image build.
- Bind host LAN address `192.168.2.150:8091` to container port `8090`, matching the copied YAML. Preview URL: `http://192.168.2.150:8091/`. Production stays on port `8090`.
- Set `NUMBA_CACHE_DIR=/config/.numba-cache` and `SOLAR_MODEL_GIT_COMMIT=dev`. The source mount supplies current edits; restart only `solar-model-dev` after Python changes because automatic reload is disabled.

This dashboard-only preview reads copied history and saved plans and performs live Modbus display polling. It does not start the persisted collector or scheduled planner, so copied history and saved-plan freshness will age. Private plan demonstrations and configuration saves operate on development storage. Do not use Control actions to test live service restarts. Stop the preview with `ssh ger@media-server 'docker stop solar-model-dev'`; restart it with `ssh ger@media-server 'docker start solar-model-dev'`. Never restart production to refresh a preview.

Run relevant targeted checks, verify an HTTP response and inspect preview logs, then give the user the URL for visual review. HTTP readiness alone does not establish browser rendering. Iterate locally until the user approves promotion to production; a request to change or review dev alone does not authorize publishing. Confirm checks pass, review the intended diff, commit and push source/documentation to GitHub `master`, then run `~/media-server/rebuild_solar_model.sh` on the host as described in the [deployment runbook](runbook.md#build-identity-and-media-server-deployment). Verify the running revision, startup logs and production HTTP response. Production retains its own database/configuration; do not promote the development working set.

## Server/data checks without hardware

```powershell
.\.venv\Scripts\python.exe -m pytest -q tests/regressions/test_review_recovery.py tests/storage/test_grid_power_rollup.py tests/regressions/test_remaining_review_fixes.py tests/forecasting/test_forecast_schedule.py
```

These tests create temporary databases and fake readings/requests. For new fixtures, use pytest `tmp_path`, `open_database(tmp_path / "fixture.db")`, and fake the provider/Modbus boundary. Never substitute the configured production path. For migration tests, create the legacy fixture first, then call the opener and check repeated opening.

## Full dashboard with synthetic data

The existing [dashboard fixture launcher](../../tests/browser/dashboard_fixture.py) seeds sample telemetry/forecasts/device metadata, replaces `LivePowerCollector`, and mocks Control recalculation/restart. It starts only the dashboard; no external forecast collector runs. Reuse it from a **fresh temporary copy**, keeping generated data outside the repository:

```powershell
$projectRoot = (Get-Location).Path
$projectPython = Join-Path $projectRoot '.venv\Scripts\python.exe'
$fixtureDirectory = Join-Path ([IO.Path]::GetTempPath()) ('solar-dev-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $fixtureDirectory | Out-Null
Copy-Item -LiteralPath (Join-Path $projectRoot 'tests\browser\dashboard_fixture.py') -Destination (Join-Path $fixtureDirectory 'server.py')
& $projectPython -X utf8 (Join-Path $fixtureDirectory 'server.py')
```

Keep the working directory at the repository root: the launcher imports current source and reads `config.yaml`, then replaces the database path with its adjacent temporary `fixture.db` and binds `127.0.0.1:18091`. It supplies synthetic panels 1/2 and PV strings 1/2; adapt **the temporary copy** if the local configuration uses a different mapping. Nothing is seeded into `solar.db`.

Open `http://127.0.0.1:18091`. Check Recent, System Info, Analysis Apply, chart/table toggles, custom variables/legends and CSV/XLSX downloads. Use 1440×1000, 390×844 and 360×800 viewports. Persisted fixture records are dated today at 08:00–09:30; the freshness banner may legitimately be visible. Fake live values differ deliberately from persisted samples. Mocked Control records actions in temporary `control-actions.txt`; it proves UI behavior, not actual recalculation/restart recovery.

Stop with Ctrl+C, or from another terminal:

```powershell
Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:18091/__review_shutdown'
```

The shutdown endpoint belongs only to this loopback fixture. Generated database/action files stay under `$fixtureDirectory`; downloads use the browser's destination. After the process exits, the temporary fixture directory can be removed. Use a fresh directory to regenerate date-relative data on another day.

## Browser automation and boundaries

Install Playwright/browser separately if needed; the [warning browser tests](../../tests/browser/test_dashboard_freshness_browser.py) exercise synthetic DOM/socket state. Maintain repeatable browser checks under `tests/browser/`; use the copied fixture for manual full-app checks.

This workflow verifies presentation against synthetic inputs. It does not exercise real register compatibility, provider limits, Docker deployment, persisted collector scheduling under real load, or actual administrative subprocesses. Use targeted temporary-database tests for those server contracts before controlled integration checks.

Use a dedicated preview port (for example 18091 or 8091), separate from the normal dashboard port 8090. On Windows, check both wildcard and loopback listeners: `Get-NetTCPConnection -State Listen -LocalPort 8090,8091`. Concurrent wildcard and loopback bindings can coexist; a successful bind does not prove the port is exclusive. Do not restart or terminate another dashboard instance while testing a preview.
