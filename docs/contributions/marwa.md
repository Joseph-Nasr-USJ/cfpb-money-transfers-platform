# Contribution log: Marwa Zeineddine

Role: Data Acquisition Lead (historical full load, development sample, API collection with Python and Apache NiFi, high-water mark, processing chain and 24-hour scheduler). Started on Tue 17 Nov 2026.

## Week of Mon 16 to Sun 22 Nov 2026

**Date:** Sun 22 Nov 2026

**What I did**
- Set up my machine (Windows, 16 GB): Docker Desktop, make, `.env` from `.env.example`, `make up`, `make test`.
- Wrote the MinIO helpers (`ingestion/minio_utils.py`) that refuse to overwrite any object under `raw/`.
- Wrote the historical load (`ingestion/historical.py`): streamed download with SHA-256, resume with HTTP Range, extraction, record count, manifest and run log.
- Wrote the stratified development sample (`ingestion/sample.py`): 5,000 in-domain complaints, at least 50 per year, fixed seed.
- Tested the real behaviour of the CFPB API and wrote it down in `docs/api_notes.md`: User-Agent blocked by the firewall, `frm` repeating page 1, `search_after` paging, end day of `date_received_max` included.
- Wrote the incremental API collector (`ingestion/incremental.py`) with a bounded window, `search_after` paging, retries with backoff, `--resume` and a run log for every outcome.
- Wrote the tests with mocked HTTP and a fake MinIO (`tests/ingestion/`).

**Pull Requests**
- [#29](https://github.com/Joseph-Nasr-USJ/cfpb-money-transfers-platform/pull/29): MinIO helpers, historical load, sample, API notes, incremental collector (merged 23 Nov).

**Problems**
- The first installation and image build took more than an hour.
- The CFPB API answered HTTP 403 to our custom User-Agent (D-007) and `frm` returned page 1 again without an error (D-008).
- The full load of 20 Nov stopped with `ChunkedEncodingError` and was not retried (D-009).

**Next step**
- High-water mark, processing chain and scheduler; run the real full load.

## Week of Mon 23 to Sun 29 Nov 2026

**Date:** Sat 28 Nov 2026

**What I did**
- Followed the team decision of 23 Nov to make Apache NiFi the primary collector, keeping the Python collector as the tested fallback with the same raw paths, run_id format and run log.
- Wrote the high-water mark (`ingestion/update_hwm.py`, forward only, with history and reset), the processing chain (`ingestion/pipeline.py`, stops at the first failure, lock, at most 3 attempts) and the scheduler (`ingestion/scheduler.py`, `COLLECTOR=nifi|python`, catch-up after a missed run).
- Added retries and resume for downloads cut off mid-transfer, then ran the real full load on 24 Nov: 371,218,594 bytes, 19,397,176 records.
- Rebuilt the sample from that load, fixed the partial same-day upload found in Joseph's review (D-010) and drafted report section 4.2.
- Built the NiFi flow (16 processors) on 26 and 27 Nov: high-water mark from MinIO, `search_after` page loop, raw pages saved unchanged, retries for server errors, rate limits and timeouts, success and failed run logs, daily at 02:00 UTC. Exported it without secrets, with a README.
- Ran it end to end on 27 Nov: run `20261127T152439Z_api` collected 1,931 complaints, Spark and the load passed, the high-water mark moved from 2026-11-23 to 2026-11-25. A failure test with a wrong URL (`20261127T204146Z_api`) wrote a failed run log and the mark did not move.
- Wrote my reflection, my defect rows and the runbook text for collection and NiFi.

**Pull Requests**
- [#33](https://github.com/Joseph-Nasr-USJ/cfpb-money-transfers-platform/pull/33): high-water mark, processing chain, scheduler, download retry and resume (merged 24 Nov).
- [#36](https://github.com/Joseph-Nasr-USJ/cfpb-money-transfers-platform/pull/36): sample from the real load, partial upload fix, report section 4.2 draft (merged 25 Nov).
- [#45](https://github.com/Joseph-Nasr-USJ/cfpb-money-transfers-platform/pull/45): NiFi flow, README, evidence, `COLLECTOR=nifi`, report 4.2 completed.
- [#46](https://github.com/Joseph-Nasr-USJ/cfpb-money-transfers-platform/pull/46): reflection, this log, defect rows, runbook, demo screenshots.

**Problems**
- Pushing gave `403` because Git used another GitHub account: fixed by setting my username in the remote URL.
- The Docker build cache was lost and the large file was downloaded again; a restart of my laptop on 25 Nov meant starting the stack again.
- After the curated path moved to `option=5`, the loader's integrity check failed (D-006).
- A container stopped during a run left a lock behind (D-011).
- A wrong URL answered HTTP 200 with HTML, which the flow first did not treat as a failure (D-012).

**Next step**
- Rehearse demo steps 2 and 3 on Sat 28 and Sun 29 Nov; demo on Mon 30 Nov.

I used Claude as an assistant to guide the steps, draft code, tests and documents, and review them. I ran every command, test and NiFi run myself and checked the results.
