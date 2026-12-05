# Demo script

Live demonstration on **Friday 4 December 2026**, about 14 minutes, then questions. There are no slides: the screen is the presentation. Joseph drives the laptop for everyone; each member presents their own component while the data passes through it.

Each segment has the same three parts, kept short: **what I did** (one sentence), **why this technology** (its advantage over the obvious alternative), and **the proof on screen**.

| # | Presenter | On screen | Component | Time |
|---|---|---|---|---|
| 1 | Loutchiana | Architecture diagram | Problem, seven layers, report | 1:30 |
| 2 | Marwa | MinIO console, NiFi Run Once | NiFi, MinIO | 2:30 |
| 3 | Joseph | Terminal: Spark, quality report, rerun | Spark, Parquet, quality gate | 3:00 |
| 4 | Christopher | mongosh | MongoDB, indexes | 2:00 |
| 5 | Perla | Dashboard | Streamlit, Redis, Spark MLlib, findings | 2:30 |
| 6 | Charbel | docker compose ps, test results | Docker Compose, tests, operations | 1:30 |

Total: 13:00 plus about 1:00 of hand-overs. Hard stop at 15:00: if over, shorten the speech, never the proof on screen.

## Before the session (Joseph, 20 minutes early)

1. Start the stack without rebuilding (a rebuild can take 40 minutes), then pause the scheduler so it does not process the NiFi run on its own:

~~~
docker compose up -d
docker compose stop pipeline
~~~

2. Open and leave ready:
   - Browser tab 1: `docs/images/architecture.png`.
   - Tab 2: MinIO console http://localhost:9001, logged in, inside the bucket `cfpb-lake`.
   - Tab 3: NiFi https://localhost:8443/nifi, logged in, inside `cfpb_flow`, zoomed so **GenerateFlowFile** is readable. Right-click it, **Stop** (Run Once is only offered on a stopped processor).
   - Tab 4: dashboard http://localhost:8501 on **Trends**, dates 2021/01/01 to 2025/12/31.
   - VS Code: `tests/processing/test_quality.py`, `docs/evidence/benchmark.md`, the latest `docs/evidence/test_results_*.txt`, `docs/defect_log.md`.
   - One PowerShell window in the repository root, maximised, large font.
3. Paste these helper functions once in that PowerShell window. They only read data.

~~~
function Show-Counts {
    docker compose exec mongo mongosh cfpb_money_transfers --quiet --eval "print('complaints in MongoDB:  ' + db.complaints.countDocuments()); print('agg_monthly total:      ' + db.agg_monthly.aggregate([{`$group:{_id:null,t:{`$sum:'`$complaint_count'}}}]).toArray()[0].t); print('duplicate complaint_id: ' + db.complaints.aggregate([{`$group:{_id:'`$complaint_id',n:{`$sum:1}}},{`$match:{n:{`$gt:1}}}]).toArray().length)"
}
function Show-Quality([string]$RunId) {
    $py = @(
        "import os",
        "from ingestion import minio_utils as m",
        "r = m.read_json('quality/run_id=' + os.environ['RUN_ID'] + '/quality_report.json')",
        "print('overall_status:', r['overall_status'], '| quality_gate:', r['quality_gate'])",
        "print('counts:', r['counts'])",
        "for c in r['checks']: print(c['status'].ljust(5), c['dimension'].ljust(15), c['rule'], '| measured:', c['metric'], '| threshold:', c['threshold'])"
    ) -join "`n"
    $py | docker compose run --rm -T -e RUN_ID=$RunId pipeline python -
}
function Last-Run {
    docker compose run --rm pipeline python -c "from ingestion import minio_utils as m; print(sorted(k for k in m.list_keys('logs/ingestion/') if k.endswith('_api.json'))[-1])" 2>$null
}
~~~

A fresh machine also needs, once: `make pipeline-full` (historical load and MongoDB indexes) and `make ml` (the two Spark MLlib collections).

## 1. Loutchiana: the problem and the architecture (1:30)

- **Screen:** `architecture.png`.
- **What I did:** the technical report, the architecture document, the data dictionary and the delivery plan.
- **Say:** the CFPB publishes millions of consumer complaints; our domain is money transfers and digital payments; our users are a payments policy analyst and an operations manager. The question: which issues and sub-products are growing, and what share are fraud or scams. The diagram has seven layers, one purpose each, and we now follow one real batch of data through them live.

## 2. Marwa: collection with NiFi and MinIO (2:30)

- **Screen:** MinIO tab at `raw/cfpb/full_load/`, then the manifest in the terminal:

~~~
docker compose run --rm pipeline python -c "from ingestion import minio_utils as m; import json; k=[x for x in m.list_keys('raw/cfpb/full_load/') if x.endswith('manifest.json')][-1]; print(k); print(json.dumps(m.read_json(k), indent=2))" 2>$null
~~~

- **What I did:** the historical download, the API collector, the NiFi flow, the high-water mark and the scheduler.
- **MinIO:** S3-compatible object storage. Raw files are stored exactly as received and never overwritten; the manifest records the source, time, SHA-256 checksum and record count (19.4 million). Why: anything can be reprocessed at any time, and the same API works on AWS S3.
- **Then NiFi tab:** Joseph right-clicks **GenerateFlowFile**, **Run Once**.
- **NiFi:** a visual flow with a daily schedule (02:00 UTC), retries on server errors and rate limits, and data provenance (an audit trail of every page fetched). Why over a cron script: retries and the audit trail come built in and the flow is visible. The Python collector is the tested fallback. The run reads the high-water mark, collects the last 21 days to catch late updates, and pages with `search_after`.
- **Joseph shows the run and keeps its run_id:**

~~~
Last-Run
$r = "<run_id after run_id=, without .json>"
~~~

- **If time allows:** right-click **Save raw page**, **View data provenance**.

## 3. Joseph: Spark, the quality gate and the rerun (3:00)

~~~
make process SOURCE=api RUN_ID=$r
~~~

- **While Spark runs (about 15 seconds):**
  - What I did: the Docker platform, the Spark job and the quality gate, and the integration and review of everyone's work.
  - Spark: a distributed DataFrame engine; the full 19.4-million-record file was processed in under 3 minutes on one laptop, and the same code runs on a cluster. Why over pandas: the full file does not fit comfortably in memory.
  - The job: explicit schema, cleaning, our domain only, duplicates removed by Complaint ID, bad records quarantined with a reason.
  - Parquet: columnar and compressed, partitioned by year and month, so a monthly query reads only the folders it needs.
- **Summary line:** raw = curated + quarantined + out of domain + duplicates removed.

~~~
Show-Quality $r
~~~

- **Say:** six dimensions with thresholds fixed in advance; a failure stops the run and nothing is published.
- **The rerun:**

~~~
Show-Counts
make process SOURCE=api RUN_ID=$r 2>$null | Select-Object -Last 1; make load RUN_ID=$r 2>$null | Select-Object -Last 5
Show-Counts
~~~

- **Say:** Spark merges by Complaint ID, MongoDB upserts, the aggregates are rebuilt then swapped in. The two counts are identical, so a failed day can always be retried safely.

## 4. Christopher: MongoDB (2:00)

~~~
docker compose exec mongo mongosh cfpb_money_transfers
~~~

Inside mongosh, **one line at a time** (pasting several lines runs only the first):

~~~
show collections
~~~

~~~
db.complaints.getIndexes().map(i => i.name)
~~~

~~~
db.complaints.aggregate([{$match:{state:"CA"}},{$group:{_id:"$issue",complaint_count:{$sum:1}}},{$sort:{complaint_count:-1}},{$limit:5}]).toArray()
~~~

~~~
exit
~~~

- **What I did:** the MongoDB layer: the loader, the indexes, the queries A1 to A8 and the benchmark.
- **MongoDB:** one document per complaint with the Complaint ID as key, so a reload updates rather than duplicates. Why a document database: complaint records are naturally documents, and the dashboard filters on many fields at once.
- **Indexes:** five compound indexes match the dashboard filters; `docs/evidence/benchmark.md` measured 105.5 ms down to 5.0 ms on one query.

## 5. Perla: the dashboard and the findings (2:30)

- **Screen:** dashboard on **Trends** (2021 to 2025), the wallet share chart for Q1; then Joseph sets 2018/01/01 to the latest date and opens **Issues**, the fraud-or-scam share for Q2. Never select a single month.
- **What I did:** the analytics, the Spark MLlib analyses and the dashboard.
- **Streamlit:** dashboards written in Python; it reads MongoDB only, never the raw data.
- **Redis:** caches each query for 10 minutes, so repeated views do not hit the database.
- **Spark MLlib:** linear regression found 0 emerging issues among 43 modelled; K-means grouped the states into 2 clusters. Descriptive, not predictions.
- **Findings:** Q1 and Q2 in one or two sentences each, with the caution: published complaints, not all consumers.

## 6. Charbel: reproducibility, tests and limitations (1:30)

~~~
docker compose ps
~~~

- **Screen:** then the latest `docs/evidence/test_results_*.txt` and `docs/defect_log.md`.
- **What I did:** the README, the runbook, the test plan and the defect log, and the coordination of testing.
- **Docker Compose:** the whole platform starts with one command on any laptop; every port is bound to the laptop only.
- **Tests:** 162 automated tests, including deliberately bad records; 12 defects logged and fixed.
- **Two limitations:** complaints are not a random sample; one node with a daily batch. **Next improvement:** a MongoDB replica set.

## After the session

~~~
docker compose start pipeline
~~~

Then in NiFi, right-click **GenerateFlowFile**, **Start**.

## Fallbacks

If a live step fails, show its recorded evidence and move on:

| Segment | Evidence |
|---|---|
| 2 | `docs/evidence/full_load.md`, `docs/evidence/nifi_end_to_end_2026-11-27.txt` |
| 3 | `docs/evidence/demo/step4_quality_report.png`, `docs/evidence/demo/step5_counts.png`, `docs/evidence/idempotency.md` |
| 4 | `docs/evidence/demo/step6_*.png`, `docs/evidence/benchmark.md` |
| 5 | `docs/evidence/demo/step7_q1.png`, `docs/evidence/demo/step7_q2.png`, `docs/findings.md` |
| 6 | `docs/evidence/test_results_*.txt` |

## Likely questions

- **The January 2025 spike** (about 50,000 complaints in one month, also visible as dips in the wallet and fraud shares): it is in the published data; we report it and do not attribute a cause.
- **"Access control is not enabled" in mongosh:** MongoDB is bound to the laptop only; in production we would enable authentication and give the dashboard a read-only user.
- **Why the totals differ (205,271 in the report, more live):** the report uses the fixed snapshot of the full load of 24 November; the live database keeps growing every day.
- Architecture questions (why NiFi, why not Kafka, why Parquet, CAP position, why Redis): see `docs/architecture.md` and section 4.1 of the technical report.

## Rehearsals

1. Joseph alone, every command in order, with a timer (checks the laptop).
2. Full team with a timer and a hard stop at 15:00.
3. Questions round: each member answers on their own component.

Nothing needs resetting between rehearsals: each Run Once creates a new run, and the rerun is safe by design.
