# Runbook

Owner: Charbel Mazraani. How to operate the Banking Complaints Data Platform (option 5, Money Transfers and Digital Payments): start, stop, reset, run the pipeline, find logs, check data quality, recover from failures and fix common problems.

**Updated Fri 27 Nov 2026.** Items still open are listed in section 14. Every command is run from the repository root. Windows commands are for PowerShell; macOS commands are in the same code block when they differ.

Prerequisites and first-time setup are in the [README](../README.md). Environment variables are described in `.env.example`.

## 1. Start

```
make up
```

This builds the pipeline image (first time only: 10 to 25 minutes) and starts the services in the background. Expected result: `docker compose ps` shows `minio` and `mongo` as `healthy`, and `minio-init` as `Exited (0)` (it creates the bucket and stops, which is correct).

Check:
```
docker compose ps
```
Open the MinIO console at http://localhost:9001 and log in with `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD` from `.env`. The bucket `cfpb-lake` must exist.

The `pipeline` container runs the scheduler (section 6); check it with `docker compose logs pipeline`. If your `.env` was created before 24 Nov, compare it with `.env.example` and add the missing lines (`COLLECTOR`, `PENDING_CHECK_MINUTES`, the NiFi and Redis variables).

All ports are bound to `127.0.0.1`: only your own computer can reach them.

## 2. Stop

```
make down
```

Stops and removes the containers. **Data is kept** in the Docker volumes `minio_data` and `mongo_data`, so `make up` brings the platform back with its data.

## 3. Reset (deletes all data)

> **Warning:** this deletes the Docker volumes: every raw file, curated file, quality report and the whole MongoDB database. Use it only for a clean start.

```
make reset
make up
```

After a reset you must run the historical load again (section 4). Reset is also the fix when MinIO credentials were changed after the first start (section 13).

## 4. Run the historical load

The full CFPB CSV is downloaded once, stored unchanged in MinIO, processed by Spark and loaded into MongoDB.

```
make pipeline-full
```

This runs, in order: collection (writes the raw ZIP, the CSV and `manifest.json` under `raw/cfpb/full_load/ingest_date=YYYY-MM-DD/`), the Spark job, the MongoDB load, and the high-water mark update. The measured run of 24 Nov took 9.9 minutes for 19,397,176 CSV records and 205,271 curated complaints, with `nifi` and `dashboard` stopped (see [full_load.md](evidence/full_load.md)). It prints a `run_id` such as `20261121T100000Z_full`. Keep it: the run log, quality report and quarantine are named after it.

To run the steps one at a time (useful when one of them failed):
```
make ingest-full
make process SOURCE=full_load RUN_ID=<run_id>
make load RUN_ID=<run_id>
```

For a quick test on the small development sample instead of the full file:
```
make sample
```
This writes `data/sample/complaints_sample.csv` (about 5,000 in-domain rows). The full dataset is never committed to Git.

## 5. Run an incremental load manually

The incremental load asks the CFPB API for complaints in a bounded date window that starts at the saved high-water mark minus `OVERLAP_DAYS` (21 days), so late changes are picked up. It uses `date_received` as the date field.

```
make pipeline-incremental
```

To run the steps one at a time:
```
make ingest-incremental
make process SOURCE=api RUN_ID=<run_id>
make load RUN_ID=<run_id>
```

Running the same window twice does **not** create duplicates: records are deduplicated by Complaint ID in Spark and loaded to MongoDB with upserts. This is the controlled rerun shown in the demo. Check it by comparing the curated count and `db.complaints.countDocuments({})` before and after the second run.

## 6. How the 24-hour schedule works

The `pipeline` container runs `python -m ingestion.scheduler`. `COLLECTOR` in `.env` selects who collects:

- **`COLLECTOR=nifi`** (the default in `.env.example` and in the code): NiFi collects every day at 02:00 UTC (section 9), and the scheduler only processes the runs NiFi collected, checking every `PENDING_CHECK_MINUTES` (15) for new successful run logs. The NiFi flow must be imported and started, otherwise nothing is collected.
- **`COLLECTOR=python`** (fallback, for example when NiFi is not available): the scheduler runs the Python collector every `SCHEDULE_HOURS` (24), then processes the run. Use only one collector at a time: with `COLLECTOR=python`, stop the NiFi flow. After changing `COLLECTOR` in `.env`, run `docker compose up -d pipeline` so the container reads it.
- **Computer off at the scheduled time:** at start-up the scheduler collects at once if the last successful collection is older than `SCHEDULE_HOURS`. Missed runs are merged into one, two runs never overlap, and the window starts from the high-water mark minus `OVERLAP_DAYS`, so nothing is lost.
- A failed run is retried by later passes, at most 3 times, then left for a person to investigate.
- **Manual trigger** (`make pipeline-incremental`) uses the same collector and processing chain as the schedule, as the brief allows for the demo.
- **Safety rules of every incremental run:** bounded date window, pagination, timeouts (`API_TIMEOUT_SECONDS`), bounded retries (`API_MAX_RETRIES`, never retried forever), and the high-water mark (`state/high_water_mark.json`) moves forward only after the run finished successfully. A successful empty response is recorded as such and is different from a failed request.

## 7. Where to see logs

| What | Where |
|---|---|
| Live container logs | `make logs` (stop with Ctrl+C); one service: `docker compose logs nifi` |
| Ingestion run log (run id, times, endpoint, window, pagination state, HTTP status, retries, outcome, raw path, record count, checksum, next high-water mark) | MinIO bucket `cfpb-lake`, path `logs/ingestion/run_id=<run_id>.json` |
| Quality report of a run | `quality/run_id=<run_id>/quality_report.json` |
| Rejected records and the reason for each | `quarantine/run_id=<run_id>/` (Parquet) |
| Run history and loaded counts | MongoDB collection `pipeline_runs` (section 10) |
| Redis cache | section 11 |
| NiFi history of every collection run | NiFi data provenance (section 9) |

Browse MinIO at http://localhost:9001.

## 8. How to check data quality

Each Spark run writes `quality/run_id=<run_id>/quality_report.json`. It covers six dimensions with thresholds fixed in advance:

| Dimension | Rule | On breach |
|---|---|---|
| Uniqueness | `complaint_id` not null and unique | **FAIL** |
| Completeness | required fields at least 99.5% filled | **FAIL** (optional fields: WARN) |
| Validity | invalid values at most 0.5% | WARN above 0.5%, **FAIL** above 2% |
| Consistency | product, sub-product and issue combinations exist in the mapping | WARN, listed |
| Freshness | latest `date_received` at most 3 days old | WARN |
| Reconciliation | raw = curated + quarantined + out of domain + duplicates removed; curated = MongoDB count | **FAIL** |

A FAIL makes the Spark job exit with code 1 and publish nothing: the curated data stays as it was, and the report and quarantine are still written as evidence. A WARN does not stop the run. `overall_status` in the report is `PASS`, `WARN` or `FAIL`.

The report uses the names `freshness` and `reconciliation` since Joseph's PR #32 (24 Nov); reports of earlier runs still say `timeliness` and `integrity`. `sub_issue` is reported in a separate `sub_issue_applicability` section (filled, missing, not applicable).

## 9. Apache NiFi

The collection flow is exported in `ingestion/nifi/cfpb_flow.json` (process group **CFPB API collection**, 16 processors); `ingestion/nifi/README.md` explains each step. Verified on 27 Nov 2026 with one successful and one failed run.

- **Open the UI:** https://localhost:8443/nifi. NiFi needs 1 to 2 minutes to start: check `docker compose logs nifi` for the started message. The browser warns about a self-signed certificate on localhost: continue to the page.
- **Log in** with `NIFI_USERNAME` and `NIFI_PASSWORD` from `.env` (password 12 characters or more).
- **Import the flow (once per machine):** drag the Process Group icon onto the canvas, click the upload icon and choose `ingestion/nifi/cfpb_flow.json` (also mounted read-only in the container at `/opt/nifi/nifi-current/project-flows/`).
- **Enter the MinIO keys again:** NiFi never exports sensitive values. Inside the group: right-click the canvas > Controller Services > **MinIO credentials** > Edit: Access Key ID `${MINIO_ROOT_USER}`, Secret Access Key `${MINIO_ROOT_PASSWORD}`. Apply, then Enable.
- **Start or stop the flow:** right-click inside the group > Start (or Stop). Started, it runs every day at 02:00 UTC. A high-water mark must exist first (`state/high_water_mark.json`, created when the historical load is processed).
- **Trigger a manual run:** right-click **GenerateFlowFile** > **Run Once**. A few seconds later the raw pages are in `raw/cfpb/api/ingest_date=.../run_id=.../` and the run log in `logs/ingestion/`. The scheduler processes it within 15 minutes, or at once with `docker compose run --rm pipeline python -m ingestion.pipeline --mode pending`.
- **Find a run in provenance:** right-click a processor (for example **Save raw page**) > View data provenance, or menu (top right) > Data Provenance; search by time or by the `run_id` attribute and open an event to see the content and attributes.
- **If NiFi is not available:** set `COLLECTOR=python` (section 6) or run the Python fallback by hand (`make pipeline-incremental`).

## 10. MongoDB: inspect and rebuild indexes

Open a shell in the database container:
```
docker compose exec mongo mongosh
```
Then, in `mongosh`:
```
use cfpb_money_transfers
show collections
db.complaints.countDocuments({})
db.complaints.getIndexes()
db.pipeline_runs.find().sort({ _id: -1 }).limit(3)
db.quality_reports.find().sort({ _id: -1 }).limit(1)
```
Collections: `complaints`, `agg_monthly`, `agg_company_year`, `pipeline_runs`, `quality_reports`, `ml_emerging_issues`, `ml_state_clusters`. MongoDB Compass can connect to `mongodb://localhost:27017`.

**Rebuild the indexes** (safe to rerun; existing indexes are not duplicated):
```
docker compose run --rm pipeline python -m database.indexes
```

**Reload MongoDB** from the curated data of a successful run (upserts, safe to repeat):
```
make load RUN_ID=<run_id>
```

## 11. Redis cache

Redis (service `redis`, port 6379) caches the dashboard queries (cache-aside: key = query name + filters, time-to-live `CACHE_TTL_SECONDS`, 600 seconds). If Redis is unavailable the dashboard reads MongoDB directly. Cached results can be up to 10 minutes old. To clear the cache:
```
docker compose exec redis redis-cli FLUSHDB
```
After a new load, clear the cache so the dashboard shows the new data immediately.

## 12. Recovery steps

Our collector, unlike a tool such as Sqoop that must clean and restart a failed import, saves its progress: pagination state is stored, retries are bounded, every raw response is stored before it is processed, and reruns are idempotent. So recovery means running the failed step again.

| Situation | What to do |
|---|---|
| A run failed in collection | Read the run log (section 7), fix the cause (for example network), then continue from the last saved page with `docker compose run --rm pipeline python -m ingestion.incremental --resume <run_id>` and process it with `docker compose run --rm pipeline python -m ingestion.pipeline --mode process --run-id <run_id>`. Or run `make pipeline-incremental` again: the high-water mark did not move. |
| Spark stopped with exit code 1 (quality gate) | Open `quality/run_id=<run_id>/quality_report.json` and `quarantine/run_id=<run_id>/` to see which rule failed and which records. Nothing was published. Fix the cause, then run `make process SOURCE=<full_load or api> RUN_ID=<run_id>` again. |
| A NiFi run failed | Its run log has `outcome: failed` and the reason in `http.errors` (for example `HTTP 200 but the response is not valid JSON`, `pagination is not advancing`, or an HTTP status after the retries). The high-water mark did not move. Fix the cause (network, URL in `.env`), then **Run Once** on GenerateFlowFile (section 9): the new run covers the same window. |
| The chain does not start because the lock is held (a container was stopped during a run) | Make sure no chain is running, then: `docker compose stop pipeline`, `docker compose run --rm pipeline python -c "from ingestion import pipeline; pipeline.release_lock(); print('lock released')"`, run the step again, `docker compose start pipeline`. A lock older than 6 hours is ignored automatically. |
| The load into MongoDB failed | Run `make load RUN_ID=<run_id>` again. Upserts make the rerun safe. |
| The high-water mark must be reset | Show it: `docker compose run --rm pipeline python -m ingestion.update_hwm --show`. Reset it: `docker compose run --rm pipeline python -m ingestion.update_hwm --reset YYYY-MM-DD --reason "why"`. Every change is kept in `state/hwm_history/`. |
| Indexes are missing or slow | Rebuild them (section 10). |
| MongoDB data was lost | Run `make load RUN_ID=<run_id>` from the curated Parquet in MinIO; if MinIO is also empty, run the historical load again (section 4). |
| Everything is broken | `make reset`, then `make up` and the historical load. |

MongoDB runs as a single node: a failure of that container means recovery by rerunning the idempotent pipeline. A replica set with automatic primary election would give availability; it is listed as the next improvement and is not built.

## 13. Troubleshooting

| Problem | Fix |
|---|---|
| `docker` cannot connect to the engine, or `npipe ... docker_engine` is not found | Start Docker Desktop (or Rancher Desktop) and wait until it is running. With Docker Desktop also run `docker context use desktop-linux`. |
| `make` is not recognised | Open a **new** terminal after installing make (`winget install ezwinports.make` on Windows). |
| `env file ... .env not found` | Copy `.env.example` to `.env` (Windows: `Copy-Item .env.example .env`; macOS: `cp .env.example .env`) and set the MinIO values. |
| Port already in use (`port is already allocated`: 9000, 9001, 27017, 8501) | Another program uses the port, for example a local MongoDB service. Stop it, then `make up` again. |
| Docker runs out of memory (containers killed, Spark `OutOfMemoryError`, `Killed`) | In Docker Desktop > Settings > Resources, give Docker at least 8 GB (NiFi needs about 2 GB on top of Spark). Lower `SPARK_DRIVER_MEMORY` in `.env` (for example `2g`) for the sample. |
| MinIO keeps restarting, or MinIO password too short | `MINIO_ROOT_PASSWORD` must be 8 or more characters, letters and digits only (`$`, `#`, quotes and `=` break the file). |
| `InvalidAccessKeyId` or `SignatureDoesNotMatch` after changing the MinIO password | MinIO keeps the first credentials in its volume. Put the old values back in `.env`, or run `make reset` (deletes data) and `make up`. |
| Slow or interrupted image build (`Read timed out`, hash mismatch) | Run `make up` again: downloads resume automatically. Use a stable connection; the first build takes 10 to 25 minutes. |
| `pull access denied for cfpb-pipeline` during `make up` | Only a warning: Compose builds this image locally right after. |
| NiFi page does not open right after `make up` | NiFi needs 1 to 2 minutes to start. Check `docker compose logs nifi`. |
| NiFi processors show `invalid` after importing the flow, or S3 errors (`Access Denied`) | The MinIO keys are not exported: enter them again and enable **MinIO credentials** (section 9). |
| The CFPB API answers HTTP 403 | The firewall blocks some User-Agents. Do not set a custom agent: the Python collector sends the default one, and NiFi sends `python-requests/2.34.2` (see `docs/api_notes.md`). |
| Pushing to GitHub gives `403 ... denied to <another account>` | Run `git remote set-url origin https://<your-username>@github.com/Joseph-Nasr-USJ/cfpb-money-transfers-platform.git` and push again. |

## 14. Open items for this runbook

| Item | From |
|---|---|
| Confirm the MongoDB steps of section 10 | Christopher |
| Verify every command on a clean machine and record it | Charbel |
