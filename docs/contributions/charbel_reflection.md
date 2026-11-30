# Individual reflection: Charbel Mazraani

Role: Delivery Lead. Group 5, option 5, Money Transfers and Digital Payments.

## What I was responsible for

I was responsible for the parts that let someone else run, check and understand the platform: the README and setup guide, the runbook, the test plan, the defect log, the testing evidence, report section 5.3, the demo script, step 8 of the demo and its coordination. I did not build the pipeline components myself. My work was to describe what the others built, accurately enough that a person starting from a fresh machine could follow it.

## What went well

The defect log became more useful than I expected. It started with a few Docker and MinIO problems and grew to twelve entries, including problems that only appeared with real data or the live CFPB API. It gives us something concrete to show when someone asks what went wrong and how we know it is fixed.

Keeping dated test results also helped. We could see the test suite grow from 26 passing tests on 12 November to 162 passing and 1 skipped on 27 November. The test plan was clearer once I rewrote its inventory with the real test names, so a claim in the document could be traced to a test in the repository.

## What was difficult

The setup was harder than I thought. My first `make up` took 64 minutes on my connection, and `make` was not recognised until I restarted VS Code. Docker Desktop was also not always running when I expected it to be.

Late in the project I imported the NiFi flow on my own laptop. The downloads were very slow, and a full load that I started failed during Spark processing after the download had finished, most likely because the laptop went to sleep. It showed me that a command written in a runbook can still fail for reasons outside the code.

The other difficulty was keeping documents up to date. Each time a teammate merged something, such as the NiFi flow or Redis, parts of the README, the runbook or the demo script became wrong. Writing about components I had not built also meant I had to depend on my teammates and on the code, not on what the plan had said.

## What I would do differently

I would run the whole platform on my own laptop with the full data much earlier, instead of discovering setup and network problems in the last days. I would do the clean-machine check on the planned date, 15 November, because it was not done then, and it is the best test of a setup guide. I would also open smaller Pull Requests sooner: my first branch was only pushed on 21 November. Finally, I would write the end-to-end test early with Joseph instead of leaving it open.

## Use of AI

I used Claude heavily. It helped me write and update my documents, including the runbook, the test plan, report section 5.3 and the review of the rerun evidence, and it helped me troubleshoot Docker, NiFi and Git. It also drafted this reflection from the project records, which I then reviewed. I am responsible for what I submitted.

## What I take away

I understand now that delivery is not writing documents after the work is finished. A setup guide, a test result or a defect entry is only useful if it matches what the system really does today. I also learned why reconciliation counts, quality gates and idempotent reruns matter: they let us show that a result can be trusted, instead of only saying that the code ran.
