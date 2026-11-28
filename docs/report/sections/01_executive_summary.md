<!--
Section 1. Executive summary
Owner: Loutchiana | Target: 300 words | First draft: Sat 21 Nov; FINAL on Fri 27 Nov after docs/findings.md (Perla, Tue 24 Nov)
Every number must match docs/findings.md and the dashboard. Replace each visible [TO COMPLETE ...] marker before submission;
"python docs/report/build_report.py --check" lists the markers that are left.
-->

## 1. Executive summary

We built a batch data platform that turns the public CFPB Consumer Complaint Database into evidence for one financial domain, money transfers and digital payments (option 5). It loads the full history once and collects new complaints every 24 hours with a tested Python collector; Apache NiFi is in the stack as the planned scheduler. Raw files stay unchanged in MinIO; Apache Spark validates and deduplicates the records, quarantines bad ones and stops a run when a threshold fixed in advance is breached; MongoDB serves a Streamlit dashboard with a Redis cache, and two Spark MLlib analyses describe emerging issues and groups of states. On the reference full load of 24 November 2026 the chain read 19,397,176 records, kept 205,271 in the domain and quarantined 112, with an exact reconciliation.

**What we found.** The findings use the analysis snapshot of 25 November, 205,500 complaints: the reference load plus complaints collected later through the API. From 2021 to 2025, domestic (US) money transfer complaints grew from 3,069 to 57,853 and mobile or digital wallet complaints from 6,405 to 17,149. The "Fraud or scam" share is highest for virtual currency (34%), then mobile or digital wallet (28%), international (24%) and domestic money transfer (19%). No issue met the three thresholds fixed in advance for "emerging" (43 models). Web submissions rose from 92% of complaints in 2021 to 98% in 2025. Denominators and periods are in section 6.

**What the findings do not show.** The database is not a statistical sample. A complaint is not confirmed fraud or harm, company figures are not a quality ranking, and a trend is not a forecast.

**Implication for the user.** A payments policy analyst or an operations manager can use these results to decide where to look first: the sub-products whose complaint volume is growing and those where more complaints report fraud or scam.
