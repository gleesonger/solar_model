# Operations

For maintenance call chains, temporary schedules, replay buffers, research features, and output artifacts, see [maintenance and research implementation](../implementation/maintenance-research.md).

## Launch and restart

```powershell
python docker_start.py
```

- Run from the directory containing the intended `config.yaml`. Relative database paths use that directory; register maps/assets resolve relative to source.
- The supervisor migrates or initialises the database, starts the collector, planner and dashboard, and restarts failed services individually with backoff.
- Control restart touches `SOLAR_MODEL_RESTART_FILE`; supervisor stops children and reloads configuration. Standalone dashboard lacks this full-restart facility.
- Control saves each valid holiday edit and removal automatically as inclusive local date ranges in `holiday_period`. Entering just one date creates a one-day period; an end before its start is rejected. The next Plan run reads saved edits immediately; already saved daily load profiles remain as they were until Control's month-range Backfill replaces each selected day's profile. Backfill uses only readings before each target day's local midnight and records its actual generation time. It does not alter measured load history or solar forecasts.
- For development only: `python main_dashboard.py` or `python main_data_collection.py`. These still use configured hardware/database.
- Shutdown stops the supervised service trees. See [runtime ownership](../implementation/runtime.md#1-managed-process-hierarchy).

## Android installation

After deploying/restarting the dashboard, open its normal HTTPS root URL in Chrome and use **Install app**. The dashboard serves an explicit standalone manifest and app icons so Chrome can launch it without the title/address toolbar. Android's system status and navigation bars remain visible. Existing installations may retain their old launch mode; remove/uninstall the existing Solar shortcut/app, revisit the HTTPS URL and install again if the toolbar remains.

The reverse proxy must pass `/manifest.webmanifest`, `/solar-app-192.png` and `/solar-app-512.png` through to the dashboard alongside `/` and NiceGUI's existing routes. The manifest must return JSON with MIME type `application/manifest+json`, rather than a proxy login/error page. Start URL and scope cover the root of that same origin; redirects to another origin can cause Chrome to show browser controls. Installation does not enable offline readings or cache the live dashboard.

The manifest link explicitly uses `crossorigin="use-credentials"` so cookie-protected deployments such as Cloudflare Access receive the existing login cookie when Chrome fetches the manifest. Without this attribute, Chrome can receive the proxy's login HTML instead of manifest JSON even while the dashboard itself is logged in. Keep the manifest and dashboard on the same origin and sign in normally before installing; the fix does not require removing access protection.

`tests/browser/test_web_app.py` uses full Chrome/Chromium with temporary profiles to check manifest discovery, installability diagnostics and icon delivery at desktop/mobile viewport sizes, then actually installs from the loaded manifest, launches the app and uninstalls it. Both public and cookie-protected synthetic deployments are covered. Run with `python -m pytest -q tests/browser/test_web_app.py`; full Playwright Chromium or installed Chrome is required (the smaller headless shell lacks PWA installation commands). Actual Android installation and toolbar removal still need checking on the phone after deployment; these headless desktop checks do not verify Android's installed-app shell or WebAPK service.

## Docker

```powershell
docker build --build-arg GIT_COMMIT=$(git rev-parse HEAD) -t solar-model .
docker run -p 8090:8090 -v solar-config:/config solar-model
```

- [Dockerfile](../../Dockerfile) installs dependencies, places source in `/app`, and runs the managed launcher from `/config`.
- [docker-entrypoint.sh](../../docker-entrypoint.sh) copies the shipped YAML only if `/config/config.yaml` does not exist. Image upgrades do not overwrite existing configuration.
- `/config` holds persistent configuration/database; publish the actual configured dashboard port (shipped and exposed port: 8090).
- The dashboard has no application authentication layer in the reviewed source; Control actions are available to clients that can reach it. Restrict access using deployment/network controls where needed.

### Dashboard port

The dashboard listens on `dashboard.port` in the mounted `config.yaml`, set to `8090` in the shipped example. The shipped [Compose file](../../compose.yaml) publishes `8090:8090`. To change only the host port, edit the left side of the mapping. To change the listening port inside the container, edit `dashboard.port` and the right side of the mapping. Apply changes to the port mapping with `docker compose up -d`.

### Docker Compose file ownership

Use the [Compose install](../../README.md#docker-compose) on a Linux Docker host. Create the bind-mount directory as your regular user before starting Compose. Numba creates `.numba-cache` within it on first use. Set `user` in [compose.yaml](../../compose.yaml) to the numeric UID and GID of that user. The example uses `1000:1000`. Check your IDs with `id -u` and `id -g` and update the example if they differ.

The shipped Compose file mounts `./config` at `/config`. When the service runs with the IDs of the host user who created the directory, that user can edit `./config/config.yaml` and the service can write its SQLite database and Numba cache. Set ownership on the dedicated data directory and its contents before starting if you select a different identity or migrate an existing root-owned install. Stop the service and any other writers before adjusting ownership on an existing database directory.

Existing installs that use `./solar-model` for data can keep that bind mount in their Compose file. To adopt the new `./config` path, stop all database writers and move the existing data directory to that path before starting with the updated Compose file.

### Build identity and media-server deployment

The image accepts `GIT_COMMIT` as a build argument and stores it in both the environment variable and image label named `SOLAR_MODEL_GIT_COMMIT`. `solar_model.build_info.GIT_COMMIT` reads the environment once per process. The navigation banner shows its first 7 characters with the full value in a tooltip; the managed supervisor logs the full value at startup. Local runs and unstamped images show `unknown`. This is build metadata, outside YAML and the Plan settings editor; it needs no Git executable or repository inside the image. A local working tree with uncommitted edits is not fully described by its HEAD hash.

On `ger@media-server`, `~/media-server/docker-compose.yml` uses this build block within `solar-model`:

```yaml
build:
  context: "https://github.com/gleesonger/solar_model.git#${SOLAR_MODEL_COMMIT:-master}"
  dockerfile: Dockerfile
  args:
    GIT_COMMIT: "${SOLAR_MODEL_COMMIT:-unknown}"
```

`~/media-server/rebuild_solar_model.sh` resolves and exports the full commit before invoking Compose. Compose substitutes the inherited variable into both the Git context URL and the build argument, so a branch update between resolution and build cannot mislabel the image. The script runs from its own directory:

```bash
#!/usr/bin/env bash
set -euo pipefail

cd -- "$(dirname -- "${BASH_SOURCE[0]}")"

export SOLAR_MODEL_COMMIT
SOLAR_MODEL_COMMIT="$(git ls-remote --exit-code \
    https://github.com/gleesonger/solar_model.git refs/heads/master |
    awk '{print $1}')"

if [[ ! "$SOLAR_MODEL_COMMIT" =~ ^[0-9a-f]{40}$ ]]; then
    echo "Unable to resolve master to a full Git commit" >&2
    exit 1
fi

echo "Building solar-model from master#HEAD ($SOLAR_MODEL_COMMIT)"
docker compose build solar-model
docker compose up solar-model
```

Build happens while the previous container continues running. After a successful build, Compose starts the service in the foreground and retains its `/config` bind mount. Push the intended application and Dockerfile changes to `master` before rebuilding since this deployment builds from GitHub.

Manual lifecycle commands such as `docker compose down solar-model` work without `SOLAR_MODEL_COMMIT`. A manual build without it uses `master` and stamps the image as `unknown`. Use the rebuild script for a pinned build with an exact commit stamp. Inspect the running image's baked identity with this command.

```bash
docker exec solar-model printenv SOLAR_MODEL_GIT_COMMIT
```

The variable will be absent in older images until they are rebuilt with the updated Dockerfile.

For the full development-to-production sequence, follow [AGENTS.md](../../AGENTS.md#development-and-production-cycle). Review changes in the [isolated dev preview](isolated-development.md#live-data-development-preview) first and publish only when the user approves promotion. After pushing and rebuilding, compare the running `SOLAR_MODEL_GIT_COMMIT` with the intended pushed revision, inspect `docker logs --tail 30 solar-model` for startup failures, and check the dashboard's production HTTP response. A successful image build alone does not verify deployment. The rebuild script attaches Compose in the foreground; keep it running independently of a short-lived command session so ending that session does not stop the attached service. Production keeps its existing `/config` mount; do not replace it with dev data or settings.

## Maintenance commands and effects

Use a verified backup and preferably stop persisted collection before bulk rewrites. `open_database()` itself may migrate/backfill, even in a forecast-rebuild dry run.

```powershell
# Read stored forecast performance; optional --date and --csv
python -m solar_model.tools.evaluate_forecasts --database solar.db

# Report-only production-load-model evaluation; choose dates with existing history
python -m solar_model.tools.evaluate_load --config config.yaml --database solar.db --start 2026-09-01 --end 2026-09-30

# Forecast rebuild preview; add --apply to clear/replace adjusted fields
python -m solar_model.tools.rebuild_forecasts --config config.yaml --database solar.db --start 2026-09-01 --end 2026-09-30

# Immediately overwrites rates/costs, then rebuilds affected hourly rows
python recalculate_economics.py --config config.yaml --from 2026-09-01 --to 2026-09-30

# Reads existing schema and writes/replaces the specified workbook
python -m solar_model.tools.plan_as_of --database solar.db --as-of "2026-09-15T00:00:00+01:00" --output review-plan.xlsx
```

- Recalculation date bounds are inclusive; omitted `--to` updates all later matching raw rows. CLI alone does not restart the application; Control does.
- Raw tariff updates and rollup rebuild share one transaction; either both commit or both roll back. Without `--to`, rebuilding extends through the latest available raw date. Neighboring samples in overlapping UTC hours are retained.
- The load-profile CLI reads `forecast.load.model_calibration_parameters`. The operational rebuild uses `forecast.solar.model_calibration_parameters`. Both load `--config` (default `config.yaml`) and support database and timezone overrides. Live solar correction and the fixed daily load forecast receive their settings from the collector startup configuration. The first scheduled forecast run each local day saves that day’s load profile, which later runs and restarts retain.
- Forecast rebuild infers missing date bounds from earliest forecast/latest hourly actual. It commits clearing first and results by day, so interruption can leave a partial rebuild. It preserves raw fields.

## Backup, restore and recovery

Stop the managed application/container before restoring or running bulk maintenance. Retain the matching configuration, register maps and source revision with the backup. Choose paths explicitly; examples below use the repository's standard `solar.db` path, which may differ from `config.database.path`.

### Create and verify a backup

From the repository root, this command opens the source **read-only**, uses SQLite's backup API, refuses an existing destination, and checks the result. It does not call the application's migrating opener. The backup API also works with a live database; stop writers when you need a fixed maintenance baseline and matching configuration snapshot.

```powershell
@'
import sqlite3
from contextlib import closing
from pathlib import Path

source = Path("solar.db").resolve(strict=True)
destination = Path("solar-before-maintenance.db").resolve()
if destination.exists():
    raise SystemExit("Choose a new backup filename; destination already exists")
with closing(sqlite3.connect(source.as_uri() + "?mode=ro", uri=True)) as original:
    with closing(sqlite3.connect(destination)) as backup:
        original.backup(backup)
        result = backup.execute("PRAGMA integrity_check").fetchall()
        if result != [("ok",)]:
            raise SystemExit(f"Backup failed integrity check: {result}")
print(f"Verified backup: {destination}")
'@ | .\.venv\Scripts\python.exe -
```

Save the configuration/maps separately; a database backup does not include them. Do not copy only the main database file while writers are active: journal/WAL state can matter even though this application does not explicitly enable WAL.

### Restore and validate

1. Stop **all** processes using the destination database, including standalone dashboard/collector and maintenance scripts. For Docker, stop the container first and work on its persistent `/config` data.
2. Preserve the failed/current database and any `-wal`, `-shm`, or `-journal` siblings together in a separate recovery directory. Do not overwrite the only copy or mix old sidecars with the replacement.
3. Copy the verified backup to a new `restore-check.db`. Inspect it through read-only SQLite first: `PRAGMA integrity_check`, raw/forecast counts and time ranges. Compare with values recorded before maintenance; missing history is not repaired by a successful integrity check.
4. Test the intended source revision's `open_database("restore-check.db")` on this expendable copy, then close it and repeat the checks. Opening can migrate/rebuild; the original backup must remain untouched. Reopening should preserve raw values and complete hourly readiness.
5. With writers still stopped and the destination clear of the prior file/sidecars, copy the verified backup into the configured database path. Restore the matching configuration/maps, check file ownership for Docker, and launch through `solar_model/runtime/supervisor.py`.
6. Confirm persisted timestamps advance, recent known energy/cost totals are plausible, and hourly initialization succeeds without repeated rebuilds. A synthetic live reading or healthy browser connection alone does not prove persisted collection is working.

Useful **read-only SQL** for before/after comparison (timestamps here are UTC epoch seconds):

```sql
PRAGMA integrity_check;
SELECT COUNT(*), MIN(collected_at_utc), MAX(collected_at_utc) FROM sigenstor;
SELECT COUNT(*), MIN(collected_at_utc), MAX(collected_at_utc),
       MIN(forecast_time), MAX(forecast_time) FROM forecast_solar;
SELECT COUNT(*), SUM(sample_count), MIN(hour_start_utc), MAX(hour_start_utc)
FROM sigenstor_hourly;
SELECT key, value FROM database_metadata;
```

Run only queries for tables present in the backup; a legacy schema may lack hourly/metadata tables. After current initialization, hourly sample counts should account for raw rows, including rows with missing measurements. Raw/forecast counts and ranges should not change just because hourly history was rebuilt. SQL checks require a read-only SQLite connection; do not use `open_database()` merely to inspect an unknown backup.

### Interrupted maintenance

| Operation | Recovery boundary and next step |
| --- | --- |
| Initial hourly rebuild/statistics upgrade | Readiness and replacement commit together. Restart with the same intended revision and let initialization retry; do not fabricate a completion marker. Raw history is retained. |
| Other schema changes in `open_database()` | The entire opener is not one migration transaction. Preserve the failed database, inspect the exception, and test repeat opening on a copy. Some renames/additions may already have committed; conflicting legacy/raw forecast values require reconciliation, not forced column removal. |
| Tariff recalculation | Raw rates/costs and hourly replacement share one transaction. After fixing the failure, rerun the same dates/configuration; inspect both raw and hourly values. Initialization performed before recalculation is a separate transaction. |
| Operational forecast rebuild | Clearing commits before per-day writes. For the same model/configuration, rerun the original explicit range to recompute it; this is not checkpoint resume. To restore the exact prior adjusted history, use the backup. Replay still has its documented future-day parity limitation. |
| Source rollback | Do not assume older source understands a migrated schema. Test the old revision against a copy, or restore its matching pre-upgrade backup/configuration. No reverse-migration command exists. |

## Troubleshooting

The first startup after the valid-count upgrade rebuilds hourly history once for databases lacking `hourly_rollup_initialized_v3` (including v1/v2 databases), inside a write transaction. This populates per-field valid counts and split grid statistics without changing raw data. Large histories may take longer and temporarily block other writers. Use the managed launcher so this completes before its children start; later opens only check readiness. Failed/interrupted initialization rolls back and retries.

- Invalid config: inspect startup `ValueError`, field spelling, complete rule coverage, effective dates, and YAML types.
- Missing readings: check device/network/map IDs, server logs, and warning timestamp age. Failed reads retain old live values.
- Stale summaries after tariff changes: confirm raw update and hourly rebuild both completed.
- Blank forecasts: check pre-midnight history, configured-panel availability, partial requests and adjustment failure.
- Planning failure: check required metadata/history, interval alignment, Markov transition/grid settings, and infeasible battery/power limits.

## Independent planning service

The managed supervisor now starts collector, planner and dashboard separately and restarts an unexpectedly exited service with bounded backoff. To run them separately for development, launch `python -m solar_model.runtime.collector`, `python -m solar_model.runtime.planner` and `python -m solar_model.dashboard.app` from the configuration directory with the package installed. `solar-planner` is the installed planner command. Running only the dashboard displays saved plans and supports private demonstrations; it does not generate scheduled plans. The Plan tab reports an unavailable/stale planner while retaining the last saved report. Whole-application Control restarts still use the supervisor marker.

For diagnosis inspect `database_metadata.planning_service_status`: service/worker PIDs, state, UTC heartbeat, last error, last publication ID and last successful completion. A five-second heartbeat is considered stale by the dashboard after 20 seconds. All planning remains report-only.

Configuration files must contain every declared setting, including new retention/time-limit fields and explicit `name: null` on unnamed rules. Compare deployed YAML with the shipped complete example before upgrading. Startup rejects missing fields before opening/migrating storage.

After migrating a deployed configuration to the Markov-only flat optimiser schema, restart the supervisor so all services/workers load the matching code and dataclasses. Missing values and retired selectors fail validation; do not copy archived snapshot YAML into the active config without explicit migration.
