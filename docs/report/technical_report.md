# Banking Complaints Data Platform: Money Transfers and Digital Payments

Technical report. Group 5, course 020IABDM2 Big Data Frameworks (Dr. Rafiqul Haque), ESIB, USJ. Marwa Zeineddine, Perla Boustany, Joseph Nasr, Christopher Al Hassrouty, Charbel Mazraani, Loutchiana Marie.

## 1. Executive summary

We built a batch data platform that turns the public CFPB Consumer Complaint Database into evidence for one financial domain, money transfers and digital payments (option 5). It loads the full history once; Apache NiFi then collects new complaints daily, with a tested Python collector as fallback. Raw files stay unchanged in MinIO; Apache Spark validates and deduplicates the records, quarantines bad ones and stops a run when a threshold fixed in advance is breached; MongoDB serves a Streamlit dashboard with a Redis cache, and two Spark MLlib analyses describe emerging issues and groups of states. On the reference full load of 24 November 2026 the chain read 19,397,176 records, kept 205,271 in the domain and quarantined 112, with an exact reconciliation.

**What we found.** The findings use the analysis snapshot of 25 November, 205,500 complaints: the reference load plus complaints collected later through the API. From 2021 to 2025, domestic (US) money transfer complaints grew from 3,069 to 57,853 and mobile or digital wallet complaints from 6,405 to 17,149. The "Fraud or scam" share is highest for virtual currency (34%), then mobile or digital wallet (28%), international (24%) and domestic money transfer (19%). No issue met the three thresholds fixed in advance for "emerging" (43 models). Web submissions rose from 92% of complaints in 2021 to 98% in 2025.

**What the findings do not show.** The database is not a statistical sample. A complaint is not confirmed fraud or harm, company figures are not a quality ranking, and a trend is not a forecast.

**Implication for the user.** A payments policy analyst or an operations manager can use these results to decide where to look first: the sub-products whose complaint volume is growing and those where more complaints report fraud or scam.

## 2. Problem and scope

**Problem.** A public-interest organisation that monitors consumer financial complaints needs a dependable way to collect the records the CFPB publishes, check their quality and show what they say to people who do not write code. The analysis is descriptive and diagnostic (Session 1); it does not predict.

**Intended users.** Policy analysts in payments oversight (growing issues and sub-products), service and operations managers (channels, responses, timely-response rates) and the platform maintainer (run logs, quality reports, freshness).

**Chosen option.** Option 5, money transfers and digital payments: emerging issues, shifts in submission channels and growth rates.

**Filters.** The domain is defined by `config/product_mapping.csv`; original source labels are kept next to our standard categories.

| Source product | Sub-products kept | Standard category |
|---|---|---|
| Money transfer, virtual currency, or money service | all | same label |
| Money transfers (label used before 2017) | all | Money transfer, virtual currency, or money service |
| Virtual currency (legacy label) | all | Virtual currency |
| Prepaid card | Mobile wallet only | Mobile or digital wallet |

Four core sub-products are compared throughout: domestic (US) money transfer, international money transfer, mobile or digital wallet and virtual currency; the rest are grouped as "Other money services". The full load of 24 November keeps 205,271 curated complaints: 199,561 under the current label and 5,710 under the legacy labels of the mapping.

**Reporting period.** The full history in the CFPB file, kept current by a 24-hour incremental collection. Each question's window is fixed in advance, and the current year is labelled partial.

**Analytical questions.**

| # | Question | Window |
|---|---|---|
| Q1 (demo) | Which sub-products and issues grew fastest, and how did the mobile or digital wallet share change? | 2021 to 2025 |
| Q2 (demo) | How did the "Fraud or scam" share change across the four core sub-products? | since 2018 |
| Q3 | Has the mix of submission channels changed over time? | full history |
| Q4 | How do response categories and timely-response rates differ by sub-product and among the largest companies by share? | full history |
| Q5 | Which states show different issue profiles (optionally per 100,000 residents)? | full history |

Q1 and Q5 also use Spark MLlib descriptively (issue-share trends, K-means groups of states). Each answer shows raw counts and percentages within each group, with its caution. Section 6 gives headline figures; the dashboard adds Q2 over time and a Q4 company filter.

## 3. Data source and limitations

**Source and usage basis.** The platform uses the CFPB Consumer Complaint Database: the full CSV ZIP for the history and the official API for daily updates. The CFPB states that the complaint data it publishes is "freely available for anyone to use, analyze, and build on", and the API metadata declares the licence CC0, public domain.

**Fields and coverage.** The CFPB publishes 15 fields: Complaint ID, Date received, Date sent to company, Product, Sub-product, Issue, Sub-issue, Company, Company public response, Company response to consumer, Timely response?, State, ZIP code, Tags and Submitted via. No complaint in our domain has a sub-issue (0 of 205,383 checked records in the full load of 24 November 2026), so an empty sub-issue is reported as not applicable. The database generally updates daily. Only complaints sent to companies for response are eligible, and they are published after the company responds or after 15 days, whichever comes first, so recent weeks are provisional. Complaints referred to other regulators are not published.

**Current restrictions.** Complaint narratives were removed in September 2026 (release 24), which is why the project does no text analysis; the consumer-consent and consumer-disputed fields are also gone. Since July 2026 filtered exports are limited to 100,000 complaints, so we use the full ZIP for the history and narrow API windows for updates. ZIP codes are masked or suppressed for small areas. The data contains no transactions, balances, confirmed fraud labels or resolution durations.

**Representativeness.** The CFPB states that the database "is not a statistical sample of consumers' experiences". Following Session 1, inference needs a random sample and correlation does not imply causation, so we describe the published complaints and neither generalise nor claim causes. The CFPB advises considering company size and market share when comparing companies; the data cannot provide them, so company figures are shares of complaints, never a quality ranking.

**Category changes.** The CFPB updated its product and issue forms in August 2023 and 2026 but keeps the labels the consumer selected, so history is not re-coded. In our domain three legacy labels used before April 2017 (Money transfers, Virtual currency, and Prepaid card with the sub-product Mobile wallet) are mapped to the current domain by `config/product_mapping.csv`, and the original labels are kept next to the standard ones. The mapping is to be confirmed with the lecturer.

**Responsible use and ethics.** The data is public, but the platform still limits its use. It never displays individual records or free text, makes no attempt to re-identify anyone and does not use ZIP codes. Company results carry a caution and are never rankings. No statement claims causality or confirmed fraud, and small groups are grouped or flagged. Every contribution was reviewed and tested by the team, who can explain it.

## 4. Architecture and implementation

### 4.1 Architecture and technology choices

![Figure 1. Architecture of the platform](../images/architecture.png)

The platform is a batch system of seven layers, following the Conceptual Big Data Framework of Session 2. Each layer has one purpose and the whole stack starts with one Docker Compose command.

**Collection.** Apache NiFi starts the collection every day and keeps the provenance of every run; the tested Python collector is the fallback. NiFi was chosen from the course's ingestion tools for scheduling and provenance; Kafka and Flume serve streaming and log collection, which the brief rules out, and Sqoop moves relational data.

**Raw storage.** MinIO object storage keeps every file unchanged, by ingestion date and run, with manifests and run logs. HDFS and Ceph need a cluster that about 200,000 records do not justify.

**Processing.** Spark DataFrames in local mode validate, clean, deduplicate and aggregate. A quality gate stops a failing run.

**Curated storage.** Parquet is columnar, compressed and stores its schema, so the aggregates read only the columns they need. ORC would be an equivalent alternative; CSV is slower and compressed text cannot be split.

**Serving.** MongoDB's document model fits complaint-shaped records filtered on several fields; key-value, wide-column and graph stores do not. The single node has no network partition, so the CAP choice does not arise; a replica set is the first improvement.

**Analytics.** Spark MLlib describes the data with linear regression (emerging issues) and K-means (groups of states). It does not forecast, because the brief keeps predictive modelling out of scope.

**Presentation.** Streamlit reads MongoDB only, with Redis as a cache-aside layer with a ten-minute time-to-live.

**Trade-offs.** We accept data that is up to a day old, a single node and no horizontal scale, in return for a platform that is simple to test, replay and reproduce.

### 4.2 Collection, scheduling and raw storage

**Two collection paths, one contract.** The historical load downloads the official CFPB CSV ZIP once with a script (`make ingest-full`). On 24 November 2026 it fetched 371,218,594 bytes, computed their SHA-256 while streaming, extracted 19,397,176 records and wrote a manifest with the source URL, download times, size, checksum and record count. New and changed complaints come from the CFPB API every 24 hours through Apache NiFi; a Python collector (`ingestion/incremental.py`, 17 tests) is the tested fallback, selected with `COLLECTOR=python`. Both write the same raw paths, run_id and run log, so Spark and the loader are independent of the collector. The NiFi flow (`ingestion/nifi/cfpb_flow.json`, 16 processors) reads the high-water mark from MinIO, prepares the run_id and the window, calls the API page by page with `search_after`, saves each page unchanged, retries server errors, rate limits and timeouts with RetryFlowFile, and writes a success or failed run log; it runs daily at 02:00 UTC.

**Window, overlap and high-water mark.** Each incremental window runs from the high-water mark minus 21 days to the current day, on `date_received`. The overlap is needed because the CFPB publishes a complaint only after the company responds or after 15 days, and responses change later: our first API run found 190 complaints for 10 to 17 November, about 24 per day against about 125 per day in October. Repeats are removed by `complaint_id`. The high-water mark (`state/high_water_mark.json`) moves only forward and only after Spark and the MongoDB load succeed; every change is kept in `state/hwm_history/`, and a manual reset requires a reason.

**Tested API behaviour.** Probing the live API on 20 November showed three differences from its specification (`docs/api_notes.md`). The CDN answered HTTP 403 to a custom User-Agent and to a browser imitation, but 200 to the default `python-requests` agent. Offset paging (`frm=100`) returned the same 100 complaints as page 1 without any error, while `search_after` returned the next page. The end date was included although documented as exclusive. The collector therefore uses `search_after`, stops if a page brings nothing new, and requests one extra day.

**Failures and reruns.** Timeouts, connection errors, HTTP 429 and 5xx are retried after 2, 4 and 8 seconds (or the server's `Retry-After`), at most three times; other 4xx answers fail at once. On 20 November the ZIP transfer broke after 104 MB and was not retried; downloads now resume with an HTTP Range request while each attempt makes progress. A same-day rerun with an identical file uploads nothing (`skipped_identical`), and one that finds a partial upload verifies the stored copy by SHA-256 before completing it.

**Run logs and raw layout.** Every run, successful or not, writes `logs/ingestion/run_id=<id>.json`: run type, window, parameters, pagination state, HTTP status, retries, errors, outcome, raw paths, record count, checksums and the CFPB's own `last_indexed` time. Raw files sit in MinIO under `raw/cfpb/full_load/ingest_date=…/` and `raw/cfpb/api/ingest_date=…/run_id=…/`, stored exactly as received; the helper module refuses to overwrite any object under `raw/`. NiFi data provenance also records every page fetched and saved.

**Reconciling older revisions.** The 21-day overlap only refreshes recent complaints. Older records that the CFPB revises are reconciled by running the full CSV load again, which Spark merges with the existing curated data by `complaint_id`.

### 4.3 Spark processing

The Spark job (`processing/spark_job.py`) turns one collected run into curated data, quarantine records, two aggregate tables and a quality report. It runs in local mode inside the pipeline container; on the full file of 19,397,176 records it took 2 minutes 38 seconds with a 4 GB driver.

**Explicit schema.** Both sources are read with declared schemas in which every input field is text, so a change in the source cannot silently change a type. CSV headers and API keys are renamed to one set of standard names, and a test checks that both sources produce the same curated schema.

**Transformations.** Dates are parsed from the first ten characters in three formats (yyyy-MM-dd, MM/dd/yyyy, MM/dd/yy), because API dates also carry a time; impossible dates such as 30 February become null. The timely-response field is normalised to Yes or No and any other value is flagged. Each record gains year, month, year_month and the processing lag in days between the date received and the date sent to the company.

**Domain filter.** A broadcast join with `config/product_mapping.csv` keeps the product labels of option 5, the current label and three legacy labels, and adds a standard sub-product next to the original one. Records of other products are counted as out of domain rather than dropped silently: 19,191,793 in the full load.

**De-duplication.** A complaint can arrive twice, for example in the full file and again in an API window. A window function keeps one record per complaint_id: the most recent ingestion wins, then an API record over a full-load record, then a record whose response is not "In progress", then the latest date sent to the company, and finally a hash of the whole record, so the choice is always the same.

**Quarantine.** Records without a complaint_id, with an invalid date, with a state outside the reference list or with a negative processing lag go to a quarantine folder with a reject_reason that lists every problem found. An empty state is kept and reported as a completeness gap, because removing it would remove about 5% of real complaints. The full load quarantined 112 records.

**Partitioned Parquet.** Curated data is written to `curated/complaints/option=5/year=YYYY/month=MM/`. An API run is merged with the existing curated data by complaint_id, and only the months it touches are rewritten, through a staging folder and dynamic partition overwrite, so running the same input again leaves the totals unchanged.

**Aggregates.** `agg_monthly` (year_month, standard sub-product, issue, state, channel and response category, with complaint counts, timely counts and lag sums) and `agg_company_year` (year, company and standard sub-product, with complaint counts) are always recomputed from the whole curated data set, never from the increment alone.

**Lineage.** Every curated record keeps its source_type (full_load or api), ingest_run_id and ingested_at, and every raw file stays unchanged in MinIO, so any curated value can be traced back to the run and the file it came from.

### 4.4 MongoDB serving layer

MongoDB 7.0 serves as the database layer between Apache Spark and the Streamlit dashboard. Spark processes the raw CFPB complaint data and stores curated Parquet files in MinIO, while MongoDB makes the cleaned data and precomputed aggregates available for efficient querying. This separation allows the dashboard to retrieve analytical results without repeatedly processing the original dataset.

The main `complaints` collection stores one document per complaint, using the unique `complaint_id` as its `_id`. Each document contains standardized product classifications, issues, company information, geographic details, submission channels, company responses, processing lag, and ingestion metadata. MongoDB's flexible document model accommodates optional fields without requiring a rigid relational schema. Dates are stored as native BSON dates rather than strings, allowing accurate chronological comparisons, date-range filtering, and indexing. Processing lag refers to the interval between receiving a complaint and forwarding it to the company, not the time needed to resolve the complaint.

The loader implemented in `database/load.py` reads curated Parquet files from `curated/complaints/option=5/` and performs bulk upserts in batches of up to 5,000 documents. This approach ensures idempotency: rerunning the pipeline updates existing complaints instead of creating duplicates. Loading is controlled by the Spark quality gate, preventing invalid processing results from being published.

Two additional collections, `agg_monthly` and `agg_company_year`, store precomputed analytical summaries. These aggregates are built in staging collections and published through collection renaming, reducing the risk of exposing partially loaded results. However, their replacements are performed separately rather than as one atomic transaction.

Five compound indexes support commonly used filters on standardized sub-product, issue, state, company, and submission channel, each combined with `date_received`. These indexes improve access to selected records, particularly for equality filters followed by date ranges.

The query module provides eight aggregation functions (A1–A8), supporting complaint volume trends, issue distributions, fraud-related classifications, company responses, processing lag, and geographic analysis. Additional functions provide KPI summaries, data freshness indicators, and access to machine-learning results.

Two data limitations affect interpretation. Sub-issues are not applicable within this domain, so A2 primarily supports issue shares within sub-products. Additionally, approximately 5% of complaints lack state information, meaning geographic findings represent only complaints with available locations. The analysis remains descriptive and diagnostic, without making causal claims or ranking companies by service quality.

### 4.5 Dashboard

The Streamlit dashboard provides six views for the Money Transfers and Digital Payments domain: Overview, Trends, Issues, Responses and Channels, Geography and Companies, and Data Quality and Limitations. The Overview page presents the selected scope, last update information, and KPI cards for total complaints, year-on-year change, timely-response rate, and median processing lag. The analytical pages answer Q1 to Q5 with time-series, issue, response, channel, company, and geographic views, while the final page presents freshness, data-quality, and limitation information.

A shared sidebar applies consistent filters across the dashboard. Users can restrict results by date range, sub-product, issue, state, submission channel, and company. Centralising these controls ensures that comparisons between pages use the same selected scope. Invalid date ranges are blocked, missing categorical values are displayed as “Unknown”, and selections with no matching complaints return a clear message instead of an error.

The dashboard reads analytical data only from MongoDB through the project query helpers; it does not query raw MinIO files or curated Parquet directly. Query results use a Redis cache-aside layer. The cache key combines the query name with the selected filters in sorted JSON, and cached entries use a 600-second time-to-live. On a cache miss, the query is executed against MongoDB and the result is stored in Redis. If Redis is unavailable, the dashboard falls back to MongoDB directly. If MongoDB is unavailable, the interface displays a warning rather than crashing.

Freshness and quality information help users understand whether the displayed data reflects the latest successful processing run. Limitation notes are displayed with the analytical results so that complaint counts and shares are interpreted correctly. Complaint shares are descriptive evidence rather than company-quality rankings, processing lag is not resolution time, and the dashboard avoids causal or predictive claims.

## 5. Testing and operations

### 5.1 Quality thresholds, reconciliation and rerun evidence

Every run writes a quality report (`quality/run_id=<id>/quality_report.json`, also stored in MongoDB) that checks six dimensions against thresholds fixed before any result was seen.

| Dimension | Rule | On breach |
|---|---|---|
| Uniqueness | complaint_id not null and unique in curated data | FAIL |
| Completeness | required fields (complaint_id, date_received, product, issue, company) at least 99.5% filled; optional fields reported; an empty sub_issue is "not applicable" when the issue has no sub-issues | FAIL for required fields |
| Validity | dates parse, timely response is Yes or No, state in the reference list, processing lag not negative | WARN above 0.5%, FAIL above 2% |
| Consistency | every product and sub-product combination maps to a standard sub-product | WARN |
| Freshness | latest date received at most 3 days before the run | WARN |
| Reconciliation | raw = curated + quarantined + out of domain + duplicates removed; curated = MongoDB count | FAIL |

A failure stops the run: Spark exits with code 1, no curated data is published and the load does not start. A warning is recorded and shown on the dashboard. A development-only option can override the gate, and the report then records `quality_gate: overridden`.

**Known bad records.** The test fixtures contain deliberate problems: a missing complaint_id, an impossible date, an invalid state, a negative processing lag and a duplicate. The gate fails on them as intended while the counts still reconcile (defect log D-005).

**Full load.** 19,397,176 raw records = 205,271 curated + 112 quarantined + 19,191,793 out of domain + 0 duplicates removed, and MongoDB holds 205,271 complaints. The status was PASS, with the newest complaint one day old (`docs/evidence/full_load.md`). The same file processed independently on two more machines gave identical counts. The same reconciliation caught an integration defect: on a machine whose full load predated the move to the `option=5` folder, the load stopped instead of publishing a partial snapshot (D-006).

**Reruns.** A real API window (20 to 22 October 2026, 468 complaints) was processed and loaded twice. The curated total and the MongoDB count stayed at 468, no complaint_id appeared twice and `agg_monthly` summed to 468; a second machine gave the same result (`docs/evidence/idempotency.md`). Reruns are safe because curated data is merged by complaint_id, MongoDB documents are upserted on the same key, and aggregates are rebuilt in staging collections before they replace the published ones.

### 5.2 Index measurements

To evaluate MongoDB query performance, we benchmarked three representative query patterns against 205,782 curated complaints loaded on November 26, 2026. For each query, we selected frequently occurring filter values from the actual dataset and executed ten repetitions using MongoDB's `explain("executionStats")`. The same queries and dataset were tested with the five planned secondary indexes removed and subsequently restored.

| Query | Before indexing | After indexing | Documents examined (before → after) | Execution plan |
|---|---:|---:|---:|---|
| A1: Monthly volume by sub-product | 105.5 ms | 5.0 ms | 205,782 → 0 | COLLSCAN → IXSCAN |
| A8: State issue profile | 98.0 ms | 36.0 ms | 205,782 → 24,660 | COLLSCAN → IXSCAN |
| Company and date-range filter | 72.0 ms | 13.0 ms | 205,782 → 9,982 | COLLSCAN → IXSCAN |

Without the indexes, all three queries performed full collection scans, examining 205,782 documents each. After indexing, MongoDB selected index scans and reduced the number of documents examined.

The observed median execution times improved by approximately 21.1 times for A1, 2.7 times for A8, and 5.5 times for the company and date-range query. A1 examined no documents after indexing, consistent with an index-supported execution that avoided fetching complaint documents.

These measurements demonstrate improved query access for the selected filters, not guaranteed performance across every workload. They represent server-reported execution times rather than end-to-end dashboard latency and may vary with hardware, caching, data distribution, and query selectivity.

The complete measurements and selected filter values are documented in `docs/evidence/benchmark.md`. All five compound indexes were verified after benchmarking.

### 5.3 Tests, deployment and recovery

**Test levels and results.** All automated tests run with one command, `make test`, which starts pytest inside the pipeline container so that every machine uses the same Python, Java and Spark versions. The tests cover the collector (pagination, timeouts, bounded retries, date window and high-water mark), the Spark transformations, the six data-quality dimensions, the database loader and queries, the dashboard data functions and the machine-learning calculations. On the merged code of 27 November, 162 tests passed and one module was skipped, because it needs Streamlit, which is not installed in the pipeline image. The dated output is kept in `docs/evidence/`. An automated end-to-end test and the manual dashboard checklist are not yet recorded. A real-data rerun is described in section 5.1.

**Known bad records and defects.** A Spark job test confirms that a quality gate failed by the bad records of section 5.1 publishes no curated data. The defect log lists twelve entries, all marked fixed. Four concern the Docker setup: the official MinIO image could no longer be pulled, MinIO could not write to its volume, and two image builds failed on interrupted downloads. All four were corrected with pinned images, longer timeouts and resumable downloads. One records the intended detection of the bad records. The others came from real runs: API behaviour, interrupted uploads, the curated folder change, a leftover lock and a non-JSON NiFi page.

**Deployment.** Docker Compose defines MinIO, MongoDB, the pipeline container, Apache NiFi, Redis and the Streamlit dashboard, with ports bound to the local machine and secrets kept in an untracked `.env` file. `make up` starts the stack, `make down` stops it and keeps the data, and `make reset` also deletes the data volumes. The NiFi flow in `ingestion/nifi/` was verified on 27 November with a successful run and a deliberate failure; Python remains the fallback.

**Recovery.** The runbook describes recovery. A failed collection can resume from its last saved page. The processing chain stops at the first failed step, and the high-water mark moves only after both Spark and the MongoDB load succeed. Because curated records are merged by Complaint ID and loaded with upserts, running a step again does not create duplicates. MongoDB runs as a single node, so recovery relies on rerunning the pipeline rather than on replication.

## 6. Findings

The reference full load processed on 24 Nov 2026 contained 205,271 curated complaints. The analysis presented here used a later fixed MongoDB snapshot from 25 Nov 2026 containing 205,500 complaints, after the scheduler had added subsequent API complaints. All counts and percentages reported in this section were calculated from that same 205,500-complaint analytical snapshot.

Q1 examined growth in sub-products and issues from 2021 to 2025. Domestic (US) money transfer increased from 3,069 complaints to 57,853, while mobile or digital wallet increased from 6,405 to 17,149. The average mobile-wallet share of monthly domain complaints fell from 43.48% in 2021 to 35.26% in 2024, then rose to 38.71% in 2025. These are complaint trends, not measures of product usage, market share or consumer harm.

Q2 compared the “Fraud or scam” share within the four core sub-products. Virtual currency had the highest share at 34.08%, followed by mobile or digital wallet at 28.35%, international money transfer at 24.32%, and domestic money transfer at 18.94%. Mobile or digital wallet recorded 18,426 fraud-or-scam complaints and domestic money transfer 16,985. The Q2 charts compare fraud-or-scam share within each core sub-product and its rolling trend. Because the issue is consumer-selected, these figures do not represent independently verified fraud.

Q3 showed a strong shift toward Web submissions. Web represented 91.58% of complaints in 2021 and 98.36% in 2025, while Phone declined from 5.66% to 1.20%. Across the analytical snapshot, Web represented 93.30% of submissions. The Q3 channel chart uses all complaints in each year as the denominator. This change may reflect CFPB collection or routing procedures rather than consumer preference.

Q4 found an overall timely-response rate of 98.29% and a median processing lag of 0 days. Domestic money transfer had a 99.28% timely-response rate, mobile or digital wallet 98.51%, virtual currency 96.67%, and international money transfer 95.59%. Same-day referral accounted for 87.42% of complaints. Timeliness does not measure customer satisfaction, and processing lag is the interval from CFPB receipt to referral, not company resolution time.

Q5 showed the largest raw complaint shares in California at 11.98%, Texas at 9.07%, and Florida at 8.07%. A further 4.99% of records had no state and were labelled “Unknown”. The Q5 state views compare raw complaint shares and issue profiles. These geographic comparisons are not normalised by population, number of customers or product usage.

Two Spark MLlib analyses added descriptive and diagnostic structure. Emerging issues used LinearRegression on monthly issue share within each sub-product over the last 24 complete months. The pre-declared rule required a slope of at least +0.2 percentage points per month, R² of at least 0.5, and at least 50 complaints. Forty-three models were evaluated and none met all three conditions. State segmentation used KMeans on issue-mix and submission-channel shares for states with at least 100 complaints. Testing k=2 through k=6 selected k=2 with a silhouette score of 0.695668.

For a policy or service analyst, these results identify where complaint patterns differ and where further investigation may be useful. They do not forecast future complaints, establish causation, measure geographic risk, or rank company service quality.

## 7. Reflection and next steps

**Team process.** Each of the six members owns a folder, limiting conflicts. Changes to the protected `main` branch need a Pull Request and a teammate's review. Weekly contribution logs and checkpoint notes record progress. Brief version 2 and the lecturer's request for course tools added NiFi, Redis and Spark MLlib late, forcing a one-day revision of plan, contracts and tasks.

**Design trade-offs.** A daily batch rather than streaming, because the CFPB publishes daily; MongoDB for serving with Parquet in MinIO as the trusted source; the tested Python collector kept next to NiFi so the demonstration does not depend on one tool.

**Unresolved issues.** The lecturer has not yet approved the legacy product labels, which account for 5,710 of the 205,271 curated complaints. The Spark merge and the MongoDB loader insert and update by `complaint_id` but never delete, so a complaint that the CFPB drops from its file stays in the curated data and in MongoDB.

**Next improvement.** A MongoDB replica set with automatic primary election and majority writes, so that losing one node no longer means rebuilding the database. Sharding is not needed at about 200,000 documents.

**What we would do differently.** Agree on one version of the plan early, because task files with different tools and demo steps circulated. Connect the real components early and merge small pieces: some problems appeared only against the live API, such as a paging parameter silently repeating page 1, or on a machine that already held data. Plan the end-to-end test and the clean-machine check from the start: passing tests were not enough without real-data runs, count checks between layers and a defect log.

## 8. References and appendices

### References

**Official CFPB sources** (accessed 21 November 2026)

1. Consumer Financial Protection Bureau. *Consumer Complaint Database.* https://www.consumerfinance.gov/data-research/consumer-complaints/ (page last modified 29 October 2026).
2. Consumer Financial Protection Bureau. *Consumer Complaint Database API.* https://cfpb.github.io/api/ccdb/api.html
3. Consumer Financial Protection Bureau. *Consumer Complaint Database field reference.* https://cfpb.github.io/api/ccdb/fields.html
4. Consumer Financial Protection Bureau. *Consumer Complaint Database release notes* (releases 20 to 24, 2023 to 2026). https://cfpb.github.io/api/ccdb/release-notes.html
5. Consumer Financial Protection Bureau. *Full complaint data, CSV ZIP.* https://files.consumerfinance.gov/ccdb/complaints.csv.zip

**Other sources**

6. United States Postal Service. *Publication 28, Postal Addressing Standards*, Appendix B, Two-Letter State and Possession Abbreviations. https://pe.usps.com/text/pub28/28apb.htm

**Course and brief**

7. Haque, R. *Session 1: Enterprise Data Science, methodologies, principles and practices.* 020IABDM2, ESIB, USJ. Value of big data; descriptive, diagnostic, predictive and prescriptive analytics; exploratory and inferential analytics.
8. Haque, R. *Session 2: Building an end-to-end big data solution.* Conceptual Big Data Framework; data collection tools (Apache NiFi, Kafka, Flume, Sqoop).
9. Haque, R. *Session 3.1: Data storage tools and storage formats.* Storage systems; compression; ORC and Parquet.
10. Haque, R. *Session 4.1: NoSQL and MongoDB, Redis, Apache Spark.* Document model, CAP, indexes and aggregation, replication and sharding; Redis as a cache; Spark and its libraries.
11. Haque, R. *Class project: Public Banking Complaints Data Platform*, version 2. 020IABDM2 Big Data Frameworks.

### Appendices

| ID | Appendix | Where | Owner |
|---|---|---|---|
| A | Architecture document and diagram | `docs/architecture.md`, `docs/images/architecture.png` | Loutchiana |
| B | Data dictionary, product mapping and state list | `docs/data_dictionary.md`, `config/product_mapping.csv`, `config/state_codes.csv` | Loutchiana, Joseph |
| C | Raw manifest of the historical load and a sample run log | `docs/images/minio_raw_full_load.png` (manifest in MinIO, run of 24 Nov); `docs/evidence/run_20261124T135857Z_full/manifest.json` and `run_log.json` | Marwa |
| D | Sample quality report and the reconciliation of one run | `docs/images/minio_quality_report.png`; `docs/evidence/run_20261124T135857Z_full/quality_report.json` (run of 24 Nov) | Joseph |
| E | Sample curated output | `docs/images/minio_curated_parquet.png`; `docs/evidence/curated_sample_2025-10.csv` (20 curated complaints received in October 2025, every curated field including the lineage columns) | Joseph |
| F | MongoDB model, indexes and the aggregation queries A1 to A8 | `docs/mongodb_model.md`, `database/queries.py`, `docs/images/mongodb_collections_indexes.png` | Christopher |
| G | Index benchmark before and after | `docs/evidence/benchmark.md` (before and after indexing on three queries, 205,782 complaints loaded on 26 Nov) | Christopher |
| H | Metric definitions and findings | `docs/metrics.md`, `docs/findings.md` | Perla |
| I | Test plan, test results and defect log | `docs/test_plan.md`, `docs/evidence/test_results_*.txt`, `docs/defect_log.md` | Charbel |
| J | Rerun (idempotency) evidence | `docs/evidence/idempotency.md` | Joseph |
| K | Demonstration script and runbook | `docs/demo_script.md`, `docs/runbook.md` | Charbel |
| L | Checkpoint notes and contribution logs | `docs/checkpoints/`, `docs/contributions/` | Loutchiana, everyone |
