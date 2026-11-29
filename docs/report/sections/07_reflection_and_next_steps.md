<!--
Section 7. Reflection and next steps
Owner: Loutchiana (with Charbel) | Target: 250 words | First draft: Sat 21 Nov (status as of 21 Nov); update on Wed 25 Nov
from the contribution logs (docs/contributions/) and the checkpoint notes (docs/checkpoints/).
-->

## 7. Reflection and next steps

**Team process.** Each of the six members owns a folder, limiting conflicts. Changes to the protected `main` branch need a Pull Request and a teammate's review. Weekly contribution logs and checkpoint notes record progress. Brief version 2 and the lecturer's request for course tools added NiFi, Redis and Spark MLlib late, forcing a one-day revision of plan, contracts and tasks.

**Design trade-offs.** A daily batch rather than streaming, because the CFPB publishes daily; MongoDB for serving with Parquet in MinIO as the trusted source; the tested Python collector kept next to NiFi so the demonstration does not depend on one tool.

**Unresolved issues.** The lecturer has not yet approved the legacy product labels, which account for 5,710 of the 205,271 curated complaints. The Spark merge and the MongoDB loader insert and update by `complaint_id` but never delete, so a complaint that the CFPB drops from its file stays in the curated data and in MongoDB.

**Next improvement.** A MongoDB replica set with automatic primary election and majority writes, so that losing one node no longer means rebuilding the database. Sharding is not needed at about 200,000 documents.

**What we would do differently.** Agree on one version of the plan early, because task files with different tools and demo steps circulated. Connect the real components early and merge small pieces: some problems appeared only against the live API, such as a paging parameter silently repeating page 1, or on a machine that already held data. Plan the end-to-end test and the clean-machine check from the start: passing tests were not enough without real-data runs, count checks between layers and a defect log.
