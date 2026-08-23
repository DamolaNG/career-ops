# Understanding the Fasanara Digital Data Engineer Interview Prep

This guide explains `interview-prep/fasanara-digital-data-engineer.md` for someone who has little or no data engineering background.

The original file is an interview preparation document. It helps the candidate explain why their previous fintech data engineering work is relevant to Fasanara Digital, a crypto trading and research infrastructure team.

## 1. The Role In Plain English

Fasanara Digital needs a data engineer to build systems that collect, clean, store, and serve financial market data.

In simple terms, the job is about making sure trading and research teams can trust the data they use.

That means:

- Data must arrive quickly.
- Data must be correct.
- Data must be easy to query.
- Broken or suspicious data must be detected before it affects decisions.
- Systems must handle very large volumes of events.

This is not a generic reporting job. The data may feed trading research, back-testing, and potentially live trading decisions. Small delays or bad records can matter.

## 2. What Fasanara Digital Does

Fasanara Capital is an investment manager. Fasanara Digital is its crypto-focused arm.

The team works with digital asset markets, such as crypto exchanges. These markets produce a constant stream of data:

- Trades
- Bid prices
- Ask prices
- Order book updates
- Exchange status changes
- Price movements across venues

The role focuses on the infrastructure behind that data. The candidate does not need to be a trader, but they need to understand how trading data behaves and why accuracy matters.

## 3. The Main Interview Message

The interview prep file has one central argument:

The candidate may not have built market-data systems before, but they have built the same kind of engineering systems in fintech.

Their previous work involved:

- Low-latency pipelines
- Kafka streaming
- ClickHouse analytics storage
- Financial data quality checks
- High-volume data ingestion
- Systems where wrong data has real consequences

So the positioning is:

> "I need to ramp up on market-data vocabulary, but the engineering discipline transfers directly."

That is the thread the candidate should keep repeating throughout the interview.

## 4. Data Engineering Basics

Data engineering is the work of moving data from where it is created to where it is useful.

A simple data pipeline looks like this:

```text
Source system -> Ingestion -> Processing -> Storage -> Consumers
```

For Fasanara, that might look like:

```text
Crypto exchange -> Kafka -> Cleaning and validation -> ClickHouse -> Quant researchers
```

Each part has a job:

- Source system: where the data starts, such as Binance or Coinbase.
- Ingestion: the act of collecting the data.
- Processing: cleaning, transforming, deduplicating, and enriching the data.
- Storage: saving data in a database built for the expected query patterns.
- Consumers: people or systems that use the data, such as researchers, dashboards, or trading models.

The key data engineering question is not just "Can we store the data?" It is:

> "Can the right people trust the right data at the right time?"

## 5. Why Speed Matters

The prep file repeatedly mentions latency.

Latency means delay. In this context, it is the time between a market event happening and that event becoming usable by Fasanara's systems.

Example:

```text
Trade happens on Binance at 10:00:00.000
Fasanara receives it at 10:00:00.020
Fasanara cleans and stores it at 10:00:00.080
Research system can query it at 10:00:00.100
```

That would be 100 milliseconds of end-to-end latency.

In many business systems, a few minutes is fine. In trading infrastructure, even small delays can reduce data usefulness. That is why the candidate's previous sub-200ms fraud pipeline matters. It proves they have worked on systems where delay was a design constraint, not an afterthought.

## 6. Why Data Quality Matters

Data quality means making sure the data is valid, complete, consistent, and believable.

Market data can fail in many ways:

- A price is missing.
- A price is clearly impossible.
- A trade arrives twice.
- A feed goes silent.
- An exchange changes its API format.
- Timestamps arrive out of order.
- A symbol is named differently across exchanges.

If bad data reaches researchers or trading systems, it can cause bad decisions.

That is why the prep file highlights the candidate's 300+ data quality checks. It shows they have built systems that catch problems before downstream users are affected.

## 7. The Key Technologies

### ClickHouse

ClickHouse is a database designed for fast analytics on large datasets.

It is good when you need to scan and aggregate huge numbers of rows quickly.

In this role, ClickHouse is relevant because market data can be enormous. If Fasanara stores billions of tick records, researchers need to ask questions like:

- What was the average spread for BTC in the last hour?
- How did volume move across exchanges?
- What was the high and low price in each one-minute window?
- Did a strategy perform well on historical data?

ClickHouse is not chosen because it is trendy. It is chosen because its storage model fits analytical queries over very large datasets.

### Kafka

Kafka is a system for moving streams of data between services.

Think of Kafka as a durable message highway.

Instead of every application talking directly to every other application, producers write events into Kafka topics and consumers read from those topics.

For market data:

```text
Exchange feed -> Kafka topic -> Cleaning service -> Storage service -> ClickHouse
```

Kafka matters because market data arrives continuously. The system needs to handle bursts, maintain ordering where needed, and let multiple consumers read the same stream.

### Docker and Kubernetes

Docker packages an application with everything it needs to run.

Kubernetes runs and manages containers in production.

For this role, Docker and Kubernetes matter because data systems usually run as many services:

- Feed collectors
- Kafka consumers
- Data validators
- Storage writers
- Monitoring services

The candidate should be honest: they are stronger with Docker and application-level container work than with deep Kubernetes platform operations.

## 8. Market Data Concepts

The prep file says the candidate's main gap is domain vocabulary. This section explains that vocabulary.

### Tick Data

Tick data is the raw event-by-event record of market activity.

A tick might say:

```text
At 10:00:00.123, BTC traded at 64250.50 on Coinbase for 0.25 BTC.
```

Or:

```text
At 10:00:00.124, the best bid changed to 64249.90.
```

Trading systems can generate huge volumes of tick data.

### Order Book

An order book is the list of current buy and sell orders for an asset.

Simple example:

```text
Buyers want to buy BTC at:
64249.90
64249.50
64249.00

Sellers want to sell BTC at:
64250.20
64250.80
64251.10
```

The highest buy price is the best bid. The lowest sell price is the best ask.

Reconstructing an order book correctly can be difficult because updates arrive quickly and must be applied in the right order.

### Bid, Ask, and Spread

The bid is the highest price someone is willing to pay.

The ask is the lowest price someone is willing to sell for.

The spread is:

```text
ask - bid
```

If the bid is 64249.90 and the ask is 64250.20, the spread is 0.30.

Spread is important because it tells you something about liquidity. A smaller spread usually means a market is easier to trade.

### Mid-Price

Mid-price is the midpoint between the best bid and best ask.

```text
(best_bid + best_ask) / 2
```

It is often used as a reference price.

### OHLCV

OHLCV stands for:

- Open
- High
- Low
- Close
- Volume

It summarizes many trades into a time window.

For example, a one-minute OHLCV bar for BTC might say:

```text
Open: 64200
High: 64310
Low: 64180
Close: 64270
Volume: 125 BTC
```

Researchers use these summaries for charts, back-testing, and strategy analysis.

### Venue or Exchange

A venue is where trades happen.

In crypto, examples include:

- Binance
- Coinbase
- Kraken
- OKX
- Bybit

The same asset can trade on multiple venues at slightly different prices. A data engineer may need to normalize data across all of them.

### WebSocket Feed

A WebSocket is a live connection where an exchange pushes updates to you.

This is different from polling a REST API, where you repeatedly ask for new data.

For low-latency market data, WebSockets are usually preferred because updates arrive as they happen.

### Back-Testing

Back-testing means testing a trading strategy against historical data.

Example:

> "If we had used this strategy over the last 12 months, would it have made money?"

Back-testing depends heavily on clean, complete, correctly ordered historical data.

## 9. How To Understand The Candidate's Stories

The prep file contains five STAR stories. STAR means:

- Situation: what was happening
- Task: what needed to be done
- Action: what the candidate did
- Result: what changed

### Story 1: ClickHouse Migration

Plain-English version:

The candidate moved analytics workloads from BigQuery to ClickHouse because dashboards were too slow and too expensive.

Why Fasanara cares:

Fasanara likely needs fast queries over huge market-data tables. This story proves the candidate has already made database design decisions for performance and cost.

What the candidate should emphasize:

- They understood the query pattern before designing the table.
- They chose a database based on workload, not preference.
- They validated the migration with tests.
- They achieved measurable performance improvement.

### Story 2: Real-Time Feature Pipeline

Plain-English version:

The candidate built a pipeline where fraud-detection data had to be ready in less than 200 milliseconds.

Why Fasanara cares:

Trading infrastructure also cares about low delay. The domain is different, but the engineering problem is similar: data must become useful quickly.

What the candidate should emphasize:

- They measured latency at each step.
- They found the bottleneck.
- They improved the worst-case delay, not just the average.
- They built alerting before the system breached its target.

### Story 3: CDC Pipeline

CDC means Change Data Capture. It is a way to detect changes in a database and stream them elsewhere.

Plain-English version:

The candidate replaced a slow overnight data load with a near-real-time pipeline.

Why Fasanara cares:

Market-data systems are streaming systems. This story shows the candidate can handle continuous data movement, backpressure, schema drift, and freshness targets.

What the candidate should emphasize:

- They worked with millions of events per day.
- They monitored consumer lag.
- They caught schema changes early.
- They improved freshness from 24 hours to under 5 minutes.

### Story 4: Data Quality Framework

Plain-English version:

The candidate built hundreds of automated checks to detect bad financial data before it caused problems.

Why Fasanara cares:

Bad market data can corrupt research and trading decisions. Fasanara needs engineers who treat data quality as part of the system, not a manual cleanup task.

What the candidate should emphasize:

- Some checks stopped the pipeline.
- Other checks alerted but allowed processing.
- The team had runbooks for incidents.
- The system reduced real production risk.

### Story 5: IMGP Holdings Pipeline

Plain-English version:

The candidate helped unify financial holdings data from multiple custodians into one reliable data source.

Why Fasanara cares:

Fasanara may need to normalize different exchange feeds into one consistent format. The same asset may have different symbols, schemas, and data quirks across venues.

What the candidate should emphasize:

- They aligned stakeholders before building.
- They created a canonical schema.
- They understood that definitions matter.
- They worked with financial data at meaningful scale.

## 10. The Technical Questions Explained

### "Why ClickHouse over TimescaleDB?"

This is really asking:

> "Do you understand database trade-offs?"

ClickHouse is strong for analytical scans over huge datasets. TimescaleDB is built on Postgres and is often better when you need Postgres-style transactional behavior.

For research queries over billions of ticks, ClickHouse is likely the stronger answer. But the candidate should avoid saying one database is always better. The mature answer is:

> "It depends on the workload."

### "How would you ingest tick data from five crypto exchanges?"

This is really asking:

> "Can you design a realistic streaming pipeline?"

A good answer includes:

- Ingest each exchange feed.
- Convert exchange-specific fields into a canonical schema.
- Use Kafka to buffer and distribute events.
- Partition data by symbol so ordering is preserved per asset.
- Deduplicate records.
- Store raw data in ClickHouse.
- Build summary tables such as OHLCV bars.
- Monitor latency, lag, missing data, and abnormal prices.

The key idea is that multiple messy external feeds become one clean internal data product.

### "How do you handle late or out-of-order ticks?"

This is really asking:

> "Do you understand that real-world streams are messy?"

Data does not always arrive in the same order it happened. Network delays, reconnects, and exchange behavior can cause events to arrive late.

The candidate's answer should mention:

- Buffering events briefly.
- Using watermarks to decide when a time window is complete.
- Using exchange sequence numbers when available.
- Sending very late events to a separate path for reconciliation.

### "What is your Docker and Kubernetes experience?"

This is partly a technical question and partly an honesty test.

The candidate should say:

- Docker experience is solid.
- Kubernetes exposure exists.
- They have not owned deep cluster operations.
- They can ramp on that part because the application layer is familiar.

The goal is to sound honest, not inflated.

## 11. The Behavioral Answers Explained

### "Tell me about yourself"

The answer should not be a full life story.

It should connect three things:

- Fintech data engineering background
- Systems where correctness and latency matter
- Interest in trading infrastructure

The point is to make the move to Fasanara feel logical.

### "Why Fasanara?"

The answer should avoid generic praise.

The strong version is:

> "Fasanara combines high-performance data infrastructure with a domain where data quality directly affects trading decisions."

That is more specific than:

> "I like the company and crypto is interesting."

### "What is your biggest weakness?"

The prep file suggests naming the real gap: market-data domain experience.

This is a good weakness because it is honest and manageable. The candidate should frame it as a vocabulary and domain ramp, not a lack of engineering ability.

## 12. The Red-Flag Response

The biggest risk is that an interviewer says:

> "You do not have market-data experience."

The response should do three things:

1. Agree honestly.
2. Show the transferable engineering experience.
3. Explain the ramp plan.

The candidate should not deny the gap. They should separate the domain from the engineering:

- Domain gap: market microstructure, tick semantics, order-book behavior.
- Engineering match: streaming, latency, ClickHouse, Kafka, data quality.

That is the strongest defense.

## 13. Questions To Ask Fasanara

The questions in the prep file are designed to make the candidate sound practical and senior.

They ask about:

- Current ingestion architecture
- Latency targets
- Bottlenecks
- Schema changes
- Relationship between data engineers and quant researchers
- First 90-day expectations
- Visa sponsorship entity

These questions are useful because they reveal how the team actually works. They also show that the candidate is thinking about production systems, not just interview theory.

## 14. How To Study This File

If you are new to data engineering, do not try to memorize every technical term at once.

Use this order:

1. Understand the story: Fasanara needs fast, correct market data.
2. Understand the candidate's pitch: the domain is new, the engineering transfers.
3. Learn the market-data terms: tick, order book, bid, ask, spread, OHLCV.
4. Learn the technology roles: Kafka moves data, ClickHouse stores and queries it, Docker packages services.
5. Practice the five STAR stories in plain English.
6. Practice the red-flag response until it sounds natural.
7. Review the questions to ask them.

## 15. One-Page Mental Model

The entire interview can be reduced to this:

```text
Crypto exchanges create huge streams of messy, fast-moving data.

Fasanara needs that data collected, cleaned, ordered, stored, checked, and served quickly.

The candidate has done similar engineering in fintech:
- fast pipelines
- Kafka streaming
- ClickHouse analytics
- financial data quality
- production reliability

The candidate's gap is market-data vocabulary, not core data engineering.
```

That is the main idea to carry into the interview.
