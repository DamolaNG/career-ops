# Interview Prep: Fasanara Digital — Data Engineer, Market Data & Research Infrastructure

**Date generated:** 2026-06-22
**Report:** [#012](../reports/012-fasanara-2026-06-11.md)
**Score:** 4.3/5 | **Level:** Early-mid DE, 3+ yrs | **Domain:** Real-time pipelines + columnar storage

---

## 1. Company & Culture Brief

| | |
|---|---|
| **Who they are** | Fasanara Capital: 15-year London quant asset manager. Fasanara Digital: crypto arm, 8 years old, building proprietary trading and research infrastructure |
| **What they care about** | Speed, precision, data integrity — every millisecond and every bad tick matters in trading |
| **Culture signals** | Small specialist team; engineering is a competitive advantage, not a cost centre; quant rigour expected in how you talk about numbers and trade-offs |
| **Your angle** | You're a fintech DE who already operates at the latency and reliability bar they need — you're ramping a domain (market microstructure), not an engineering discipline |

### Values to demonstrate in every answer
1. **Precision over estimation** — when you cite a number, you know why it's that number and can defend it
2. **Ownership of data quality** — you don't pass bad data downstream; you detect and stop it
3. **Low-latency instinct** — you think about latency as a design constraint from the start, not a tuning step at the end
4. **Rigor in trade-offs** — you can explain why you chose ClickHouse over Postgres, Kafka over SQS, in concrete terms

---

## 2. Technical Skills — Depth Map

### A. ClickHouse (your most differentiating skill for this role)

**What they need:** time-series storage, columnar query performance, real-time ingestion  
**Your evidence:** Migrated BigQuery to ClickHouse, 8s to under 1s dashboard latency (Hostless)

**Review these concepts before the interview:**

| Concept | Why it matters here |
|---|---|
| `MergeTree` family — `ReplacingMergeTree`, `AggregatingMergeTree`, `SummingMergeTree` | Tick data dedup and rollup; they'll ask about storage engine choice |
| Materialized views | Real-time pre-aggregation for OHLCV bars, spread windows |
| Partitioning by date + `ORDER BY (symbol, timestamp)` | How you sort market-data tables for fast symbol+time range scans |
| `INSERT` vs `Buffer` tables vs Kafka engine | Ingestion patterns for real-time tick feeds |
| `SAMPLE` clause + approximate functions | Used in quant research for fast exploration of billions of ticks |
| `TTL` for automatic data tiering | Hot/warm/cold storage for tick history |

**Likely question:** "Walk me through the ClickHouse migration you did. What table engine did you use and why? What trade-offs did you hit?"

**Your answer scaffold:**
- Situation: BigQuery analytics serving 30+ dashboard users; 8s queries on high-cardinality tables
- Engine choice: MergeTree with date partitioning and `ORDER BY (user_id, event_time)` — fast range scans on our most common query pattern
- Trade-off acknowledged: ClickHouse mutation/update model is awkward vs BQ; we designed append-only with snapshot logic to avoid it
- Result: sub-1s, ~40% cost reduction on scan volume

---

### B. Kafka / Streaming (strong, needs market-data framing)

**What they need:** real-time ingestion from crypto exchanges and data vendors, low latency, ordering guarantees  
**Your evidence:** ADF → Kafka → Databricks at IMGP (~2M holdings/day); CDC pipeline at Hostless (2M+ events/day, under 5-min freshness)

**Review these concepts:**

| Concept | Why it matters here |
|---|---|
| Partitioning strategy | Tick data: partition by symbol so per-symbol ordering is guaranteed |
| Consumer group lag monitoring | Latency SLO for live trading feeds — lag = stale prices |
| Exactly-once semantics (`enable.idempotence=true` + transactions) | No duplicate ticks in order-book reconstruction |
| Compacted topics | Symbol reference data / instrument master |
| Backpressure handling | Exchange feeds burst on market opens; what happens to your consumer? |
| Dead-letter queues | Malformed tick handling — fail fast vs skip with alert |
| Redpanda compatibility | Drop-in Kafka API replacement; if asked, it's fully API-compatible, faster on single-node, less JVM ops overhead |

**Likely question:** "How did you handle ordering and exactly-once delivery in your Kafka pipelines?"

**Your answer scaffold:**
- At IMGP: pipeline was a batch-replacement (ADF → Kafka → Databricks), so exactly-once was enforced by Databricks auto-loader idempotency on the consumer side; partitioned by fund+custodian for in-order processing per entity
- Trade-off to raise: for market-data tick feeds I'd move the idempotency guarantee upstream to the producer (`enable.idempotence=true`) since downstream dedup at scale is expensive and lossy
- Show you've thought about exchange feed bursts: consumer group lag alerting, pre-provisioned headroom, or Kafka's `max.poll.interval.ms` tuning for slow consumers

---

### C. Real-Time Pipelines & Latency (strong)

**What they need:** under Xms latency from exchange tick to research-ready or strategy-consumable data  
**Your evidence:** under-200ms feature pipeline at Cashtella for fraud-detection scoring

**Concepts to sharpen:**

| Concept | Why it matters here |
|---|---|
| End-to-end latency budgeting | Tick received → normalised → stored → available: where does each millisecond go? |
| Watermarks and late-arriving data | Order books: out-of-order ticks from websocket reconnects |
| Stateful vs stateless transformations | VWAP, rolling spread — need stateful windowing |
| Pull vs push architecture | REST polling vs WebSocket for exchange feeds; latency implications |
| Monitoring P99, not P50 | Quant strategies care about worst-case lag, not average |

**Likely question:** "Tell me about a time you had to hit a strict latency SLA. How did you measure it and what did you change?"

**Your answer scaffold:**
- Cashtella: fraud scoring pipeline required data ready for model inference in under 200ms from transaction event
- Measurement: end-to-end tracing with timestamp injection at each stage (event receipt, transform, feature write, scoring read)
- Bottleneck found: synchronous DB call in the enrichment step — replaced with async lookup + local cache for hot account features
- Outcome: p99 dropped from ~320ms to ~140ms; SLA met with headroom
- Learning: P99 matters more than P50 for real-time risk systems — same principle applies to trading

---

### D. Data Quality & Observability (strong)

**What they need:** pipeline health monitoring, alerting, rapid incident response  
**Your evidence:** 300+ check framework (GE + PySpark), zero reconciliation-breaking incidents in 12 months; Agentic-Data-Incident-Benchmark project

**Concepts to review:**

| Concept | Market-data angle |
|---|---|
| Schema validation on ingest | Exchange APIs change without notice — you catch it before corrupt ticks hit storage |
| Anomaly detection on tick values | Price spikes, zero-bid, negative volume — stale or spoofed data |
| Data gap detection | Missing time windows (exchange downtime, feed dropout) |
| Reconciliation | Sum of ticks vs vendor-published totals, cross-vendor price comparison |
| MTTR (Mean Time To Restore) | They'll care about this — how fast can you detect and isolate a bad feed? |

---

### E. Domain Knowledge to Ramp (your gap — address it directly)

You have the engineering. You need to learn the vocabulary. Study these before the interview so you can discuss them fluently even without production experience.

**Core market-data concepts:**

| Term | What it is | Why it matters to this team |
|---|---|---|
| **Tick data** | Every individual trade or quote event from an exchange | Their raw input — you'll be ingesting and storing billions of these |
| **Order book** | Bid/ask ladder at each price level, updated per event | L2/L3 data; reconstructing it correctly is a key infra challenge |
| **OHLCV** | Open/High/Low/Close/Volume bars (1m, 5m, 1h, 1d) | Derived from ticks; quant researchers consume these for back-testing |
| **Mid-price** | `(best_bid + best_ask) / 2` | Common reference price; used in spread calculations |
| **Spread** | `best_ask - best_bid` | Market liquidity signal; you'll likely compute and store rolling spreads |
| **Market microstructure** | How order flow, latency, and execution affect prices | The academic/trading context for the data you're building infra for |
| **NBBO** | National Best Bid/Offer (US equities equivalent) | For crypto: best bid/ask across venues = implied "NBBO" |
| **Venue / Exchange** | Binance, Coinbase, Kraken, OKX, Bybit (crypto) | They'll likely aggregate feeds from multiple; normalisation is key |
| **WebSocket feeds** | Real-time push from exchange vs REST polling | Primary ingestion method for low-latency tick capture |
| **Back-testing** | Running a strategy on historical data to evaluate performance | Research consumers of your data infrastructure |

**What to say when they probe the domain gap:**
> "You're right that I haven't built tick-data infra specifically — I've been on the payments and risk side of fintech. But the engineering is the same: low-latency ingestion, columnar storage, integrity guarantees, fast serving. The domain I'd ramp on is market microstructure — order-book semantics and tick normalisation across venues. I'd expect to be useful on the infrastructure from day one and fully operational on the domain within a few weeks."

---

## 3. STAR Stories — Ready to Tell

### Story 1: ClickHouse Migration (Storage Trade-offs)
**Best for:** "Tell me about a time you improved query performance" / "How do you choose a database?"

**S:** Hostless had dashboard queries taking 8 seconds on BigQuery due to high-cardinality event tables; analysts were working around it with pre-aggregated reports instead of exploring data

**T:** Migrate analytics to ClickHouse as part of a broader platform rebuild; I owned the storage design

**A:** Evaluated ClickHouse vs BigQuery vs TimescaleDB on three axes — query latency for our access patterns, cost per TB scanned, and operational complexity. Chose ClickHouse (MergeTree, partitioned by date, ordered by user+event). Rebuilt 15 dbt marts on top, 100+ tests to validate equivalence before cutover

**R:** Dashboard latency 8s → sub-1s. BigQuery scan volume 12TB → 7TB/day (40% cost drop). Zero regressions detected in automated test suite during cutover

**Reflection:** The key lesson was to design the `ORDER BY` key around actual query patterns before ingesting data — it's near-impossible to re-sort cheaply after the fact at scale. I'd do a query pattern audit earlier next time.

---

### Story 2: Real-Time Feature Pipeline Under 200ms (Low-Latency Design)
**Best for:** "Tell me about a latency-sensitive system you built" / "How do you approach SLAs?"

**S:** Cashtella's fraud-detection models needed feature data available for scoring within 200ms of a transaction event; the prior batch pipeline meant fraud models were working on yesterday's features

**T:** Build a real-time feature pipeline that kept scoring data under the latency SLA end-to-end

**A:** Instrumented end-to-end with timestamp injection to find the bottleneck; identified a synchronous DB enrichment call. Replaced with async lookup + LRU cache for high-frequency account features. Added P99 latency monitoring and alerting at 150ms threshold (headroom before SLA breach)

**R:** P99 dropped from ~320ms to ~140ms. Risk team could deploy updated fraud models faster; incident detection improved

**Reflection:** Monitoring P99, not P50, matters for real-time risk systems. The tail latency is where you catch edge cases that look like noise in averages.

---

### Story 3: CDC Pipeline — 2M+ Events/Day Under 5-Min Freshness (Streaming Ingestion)
**Best for:** "How do you handle high-volume streaming ingestion?" / "Walk me through a CDC pipeline you built"

**S:** Hostless had a nightly batch load from MongoDB into BigQuery; analysts had 24h data lag for a product with real-time user activity

**T:** Replace batch with CDC to get freshness under 5 minutes

**A:** Built a MongoDB Change Streams → Kafka → BigQuery pipeline. Handled backpressure with Kafka consumer lag monitoring and auto-scaling on the consumer. Designed schema-on-read with schema validation at ingest to catch upstream MongoDB schema drift before corrupt records reached the warehouse

**R:** Freshness improved from 24h to under 5 minutes. 2M+ events/day at stable volume. Zero data loss incidents after first 30 days; one schema drift caught and quarantined before warehouse impact

**Reflection:** Schema validation at the ingestion boundary saved us twice — exchange schemas and application schemas both change without warning. Fail fast at entry, not at query time.

---

### Story 4: 300+ Check Framework — Zero Production Incidents (Data Quality at Scale)
**Best for:** "How do you ensure data quality?" / "Tell me about a data incident you prevented"

**S:** Cashtella's financial data feeds regulatory filings and fraud models; a data quality failure is a compliance event, not just a support ticket

**T:** Build a data quality framework robust enough to catch issues before they reach production consumers

**A:** Implemented 300+ automated checks using Great Expectations + PySpark statistical models (anomaly detection on value distributions, not just schema). Tiered alerts: blocking checks halt the pipeline; soft checks alert but allow through. Built an incident runbook for each check type so on-call response is pre-scripted

**R:** Zero reconciliation-breaking production incidents in 12 months. False-positive alert rate reduced 35% after statistical model tuning; on-call alert fatigue dropped significantly

**Reflection:** The hardest part wasn't writing checks — it was maintaining them. We built a check catalogue so checks could be inherited across similar table patterns rather than copy-pasted.

---

### Story 5: IMGP Holdings Pipeline (Multi-Source Ingestion + Financial Data at Scale)
**Best for:** "Have you worked with financial data at scale?" / "How do you handle complex stakeholder requirements?"

**S:** IM Global Partner had 5 custodians sending holdings in different formats; risk, compliance, and BI teams each had their own extract processes, causing version conflicts

**T:** Specify and coordinate a single unified holdings pipeline serving all downstream consumers

**A:** Ran requirements workshops with risk, compliance, and BI to agree on a canonical schema. Coordinated ADF → Kafka → Databricks → Microsoft Fabric design. Introduced a shared metrics catalogue to align definitions before any code was written

**R:** ~2M holdings/day across 500 funds unified into a single source of truth. Per-team extracts retired. Cross-team data request turnaround from 5 days to same-day

**Reflection:** Agreeing on definitions before building the pipeline is 10x cheaper than fixing disagreements after data is in prod. A metrics catalogue is infrastructure, not documentation.

---

## 4. Likely Interview Questions & Responses

### Technical

**"Why ClickHouse over TimescaleDB for time-series?"**
ClickHouse is columnar-first and built for analytical fan-out queries (aggregating millions of rows); TimescaleDB is row-oriented Postgres with time partitioning, better for point lookups and transactional writes. For OHLCV queries scanning billions of ticks, ClickHouse wins on throughput. TimescaleDB wins on write concurrency and if you need transactional semantics. I'd use ClickHouse for research/analytics serving and TimescaleDB (or kdb+) only if I needed sub-millisecond write latency for live order-book reconstruction.

**"How would you design a pipeline to ingest tick data from 5 crypto exchanges?"**
- Normalise at ingest: exchange-specific → canonical schema (symbol, timestamp_ns, bid, ask, size, venue)
- One Kafka topic per venue, partitioned by symbol — guarantees per-symbol ordering
- Deduplicate on `(venue, symbol, sequence_id)` before writing to ClickHouse
- Store raw ticks in append-only ClickHouse table; materialise OHLCV bars with a ClickHouse materialized view (no re-processing)
- Monitor: consumer lag per topic, anomaly checks (price spike, zero-bid, timestamp skew vs NTP)

**"How do you handle late-arriving or out-of-order ticks?"**
Watermark-based approach: define a maximum lateness window (e.g. 500ms), buffer within that window, then close and emit. For ticks arriving outside the window: quarantine to a late-arrival topic for backfill reconciliation. For order-book reconstruction specifically, sequence numbers from the exchange are more reliable than arrival timestamps for ordering.

**"What's your experience with Docker/Kubernetes?"**
Docker: yes, I containerised payment pipelines at Cashtella (reduced environment-related deployment issues 90%). Kubernetes: I've worked in K8s environments and understand deployments, services, and config maps, but I haven't owned cluster ops or written Helm charts from scratch. I'd ramp on the ops side quickly — the application layer is already familiar.

### Behavioural

**"Tell me about yourself."**
I'm a data engineer with a background in fintech — payments, risk, and compliance data. The thread across all of it is building infrastructure that has to be correct under pressure: a wrong number in a fraud model or a regulatory filing has real consequences. I've been drawn to the problems where data quality and latency both matter, which is how I ended up doing the ClickHouse migration and the real-time feature pipeline work. Fasanara is interesting to me because the engineering bar for trading infrastructure is the highest version of that problem — I'd be applying everything I know and learning the market-data domain on top.

**"Why Fasanara specifically?"**
The combination of the engineering challenge and the domain. Most DE roles are either high-scale and analytically shallow, or domain-rich but the data infrastructure is CRUD. Fasanara is asking for both: real-time, low-latency pipelines with time-series storage trade-offs, in a domain where the data directly drives live trading decisions. That's not a common combination, and it's the direction I want to go.

**"What's your biggest weakness?"**
I haven't operated in the market-data domain. I know payments, risk, and compliance data well. The tick-data and order-book side is new to me. I've started ramping (reading on microstructure, order-book reconstruction, OHLCV semantics) and I'm confident the engineering transfers — but I'd want to be honest that there's domain vocabulary I'm learning, not just engineering I'm applying.

---

## 5. Red-Flag Response (pre-scripted)

**Q: "You don't have market-data or tick-data experience. That's a core requirement."**

> "That's fair, and I want to be direct about it. The market-data domain is new to me — I've been on the payments, risk, and compliance side of fintech. What I do have is the exact engineering: low-latency pipelines, ClickHouse for columnar time-series, Kafka at volume with ordering guarantees, and data-quality frameworks in high-stakes environments. The latency and reliability bar for real-time trading infrastructure is the same bar I've been working to in fraud detection — the semantics are tick data and order books rather than transactions and ledgers, which is the ramp I'd take. I'd expect to be productive on the infrastructure from day one and fluent on the domain within weeks, not months."

---

## 6. Questions to Ask Them

1. "What does the current tick-data ingestion pipeline look like — are you on Kafka, Redpanda, or something proprietary?"
2. "What's the latency SLO from exchange feed to research-consumable data today, and where's the bottleneck?"
3. "How do you handle schema changes from exchanges — do they happen often, and how do you detect them?"
4. "Is the team closer to a pure infrastructure role or do DEs work directly with quant researchers on data modelling?"
5. "What would success look like in the first 90 days for this role?"
6. "Is Fasanara Digital hiring under Fasanara Capital Ltd for visa sponsorship purposes, or under a separate entity?"

---

## 7. Pre-Interview Checklist

- [ ] Re-read the ClickHouse migration story — know the table engine, the ORDER BY key, and the query pattern it was optimised for
- [ ] Be able to explain Kafka partitioning strategy for tick data (by symbol, not round-robin)
- [ ] Memorise the domain vocabulary table above — drop terms naturally in technical answers
- [ ] Review your latency story: what was P50 vs P99, what was the bottleneck, what was the fix
- [ ] Prepare the domain-gap response (Story 5 framing + red-flag script)
- [ ] Confirm Fasanara Digital sponsor entity (Fasanara Capital Ltd vs subsidiary)
- [ ] Practise the 90-second "tell me about yourself" out loud
