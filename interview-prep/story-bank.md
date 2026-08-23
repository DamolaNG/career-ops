# Story Bank — Master STAR+R Stories

This file accumulates your best interview stories over time. Each evaluation (Block F) adds new stories here. Instead of memorizing 100 answers, maintain 5-10 deep stories that you can bend to answer almost any behavioral question.

## How it works

1. Every time `/career-ops oferta` generates Block F (Interview Plan), new STAR+R stories get appended here
2. Before your next interview, review this file — your stories are already organized by theme
3. The "Big Three" questions can be answered with stories from this bank:
   - "Tell me about yourself" → combine 2-3 stories into a narrative
   - "Tell me about your most impactful project" → pick your highest-impact story
   - "Tell me about a conflict you resolved" → find a story with a Reflection

## Stories

<!-- Stories will be added here as you evaluate offers -->
<!-- Format:
### [Theme] Story Title
**Source:** Report #NNN — Company — Role
**S (Situation):** ...
**T (Task):** ...
**A (Action):** ...
**R (Result):** ...
**Reflection:** What I learned / what I'd do differently
**Best for questions about:** [list of question types this story answers]
-->

---

### [Migration] Nightly Batch → CDC: Hostless's First Analytics Platform
**Source:** Report #019 — Alto Software Group — Data Platform Engineer
**S (Situation):** Hostless had no analytics platform. Everything ran off a nightly MongoDB dump, so every product question was answered with day-old data.
**T (Task):** Get event-level freshness without breaking the consumers already depending on the nightly load.
**A (Action):** Built a CDC pipeline streaming 2M+ MongoDB change events/day into BigQuery, then ran the old nightly path and the new streaming path in parallel through cutover before retiring the batch job.
**R (Result):** Under 5-minute data freshness, nightly load retired, and the platform became the base for ~15 dbt marts with 100+ tests.
**Reflection:** Running old and new side by side cost about a fortnight of duplicated storage and was still the cheapest insurance we bought. I would parallel-run any monolith extraction the same way.
**Best for questions about:** legacy migration, streaming vs batch, building from zero, risk management during cutover, "most impactful project"

### [Platform] The dbt Governance Layer That Cut Onboarding in Half
**Source:** Report #019 — Alto Software Group — Data Platform Engineer
**S (Situation):** At Cashtella, analysts each hand-rolled their own metric SQL. The same metric came back different depending on who asked.
**T (Task):** Make "correct" the default path rather than the careful path.
**A (Action):** Stood up dbt on BigQuery with automated tests, CI validation, canonical metric definitions and generated documentation.
**R (Result):** Analyst onboarding time cut 50%; the recurring reporting inconsistencies stopped.
**Reflection:** The tests mattered less than the docs. Adoption came from people being able to read the model, not from the pipeline being guarded.
**Best for questions about:** platform mindset, enabling other teams, data governance, influence without authority, "paved roads"

### [Reliability] 300+ Checks and the Alerts Nobody Read
**Source:** Report #019 — Alto Software Group — Data Platform Engineer
**S (Situation):** Cashtella's financial datasets fed ledger reconciliation and regulatory filing. A bad row was a real-world problem, not a dashboard problem. Early on, the quality alerts fired so often that the team had stopped reading them.
**T (Task):** Catch breakage before it reached the ledger, without burning the team's attention.
**A (Action):** Built a data-quality framework with 300+ automated checks across critical datasets wired to alerting and triage, then replaced fixed thresholds with Great Expectations plus PySpark-based statistical models to cut noise.
**R (Result):** Zero reconciliation-breaking incidents in production over 12 months; false-positive alerts down 35% and faster triage.
**Reflection:** A quality system nobody trusts is worse than none — it costs attention and buys nothing. Alert precision is a product decision, not a tuning detail.
**Best for questions about:** data quality, reliability, alert fatigue, iterating on your own system, "tell me about something you had to fix twice"

### [Judgement] The PoC I Built and Lost
**Source:** Report #019 — Alto Software Group — Data Platform Engineer
**S (Situation):** At IM Global Partner the team was choosing a cloud environment for the daily holdings pipeline and the debate was going in circles on opinion.
**T (Task):** Give them evidence instead of preferences.
**A (Action):** Built a working proof-of-concept on Kubernetes/AWS with Prefect, Kafka, dbt and Postgres, and compared it directly against the Azure option.
**R (Result):** The team chose Azure on the evidence. The production pipeline shipped on Azure Data Factory → Kafka → Databricks → Microsoft Fabric, ~2M holdings/day across 500 funds and 5 custodians.
**Reflection:** I built the thing I preferred and it lost. That was the right outcome — the PoC's job was to kill an assumption, including mine.
**Best for questions about:** being wrong, technical decision-making, disagreement, evaluating trade-offs, humility, AWS/cloud experience

### [Ownership] The Cost Cut Nobody Asked For
**Source:** Report #019 — Alto Software Group — Data Platform Engineer
**S (Situation):** BigQuery spend at Hostless was climbing in step with usage and nobody owned it.
**T (Task):** Cut cost without degrading the analyst experience.
**A (Action):** Partitioned and clustered the high-traffic tables.
**R (Result):** Daily scan volume down from 12 TB to 7 TB, query costs down roughly 40%.
**Reflection:** Nobody asked me to do this. Platform work that nobody requests is often the highest-leverage kind, and it earns you the room to propose bigger changes later.
**Best for questions about:** ownership, initiative, cost/efficiency, performance optimisation, "tell me about going beyond your remit"

### [Stakeholders] Getting Three Teams Off My Queue
**Source:** Report #019 — Alto Software Group — Data Platform Engineer
**S (Situation):** At IM Global Partner, Ops, Finance and Tech all queued behind one person for numbers. Turnaround was about five days.
**T (Task):** Get them off the queue entirely.
**A (Action):** Built self-service reporting tools, standardised the data definitions, published a shared metrics catalogue, and trained stakeholders across all three functions to read their own metrics.
**R (Result):** Ad-hoc requests down 40%; request turnaround went from five days to same-day.
**Reflection:** Training was the part I nearly skipped and the part that actually moved the number. Tools don't create self-service; confidence does.
**Best for questions about:** stakeholder management, communication, self-service analytics, knowing your internal customers, scaling yourself

### [Ambiguity] Turning Regulation into Code
**Source:** Report #019 — Alto Software Group — Data Platform Engineer
**S (Situation):** Cashtella's FinTRAC filings (LCTR/STR) were assembled by hand over roughly three days, with transcription errors creeping in each cycle.
**T (Task):** Automate a process where the specification was prose written by a regulator, not a schema.
**A (Action):** Built an automated regulatory reporting pipeline, encoding the filing rules as testable transformations rather than one-off scripts.
**R (Result):** Report preparation dropped from ~3 days to ~2 hours and manual transcription errors were eliminated.
**Reflection:** Turning regulation into code means reading the regulation, not somebody's summary of it. I now start these by going to the primary source.
**Best for questions about:** ambiguity, compliance/regulated environments, automation, attention to detail, working without a spec
