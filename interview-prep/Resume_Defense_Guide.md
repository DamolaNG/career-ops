# Resume Defense Guide

## 1. Real-Time Fraud Feature Pipeline (<200ms Latency)

**Business Problem:** Fraud models required transaction velocity, device activity, customer risk scores, and historical transaction metrics in real time.

**Architecture:**
```
Transaction Event → Kafka → Feature Pipeline → Redis Feature Store → Fraud Model API
```

**Implementation:**
- Built streaming jobs using PySpark Structured Streaming.
- Consumed transaction events from Kafka.
- Maintained rolling aggregates (1-hour and 24-hour transaction counts, average spend, device count).
- Stored precomputed features in Redis.
- Fraud scoring API fetched features directly from Redis instead of performing expensive database joins.

**Result:** Kept end-to-end scoring latency under 200ms and enabled faster deployment of updated fraud models.

---

## 2. Data Quality Framework (300+ Checks)

**Business Problem:** Financial datasets required strict validation to prevent downstream reporting and reconciliation issues.

**Implementation:**
- Built checks using Great Expectations and custom Python validators.
- Categories included:
  - Schema validation
  - Completeness checks
  - Duplicate detection
  - Referential integrity
  - Business rule validation

**Examples:**
- Required columns exist
- Null percentages below thresholds
- Transaction IDs unique
- Customer IDs exist in master records
- Approved currencies only

**Result:** Quality checks executed automatically during pipeline runs and results were stored in audit tables and dashboards.

---

## 3. Zero Reconciliation-Breaking Incidents

**Definition:** Any production issue causing financial mismatches between transaction systems and the ledger.

**Implementation:**
- Quality gates blocked invalid loads.
- Reconciliation checks executed before publishing data.
- Downstream jobs halted automatically on validation failures.
- Incident tracking performed through operational monitoring and Jira.

**Result:** No reconciliation-breaking incidents reached finance teams during the 12-month period.

---

## 4. Anomaly Detection Pipeline

**Business Problem:** Too many false-positive alerts from simple threshold-based monitoring.

**Implementation:**
- Used Great Expectations and PySpark.
- Built rolling baselines using:
  - 7-day averages
  - 30-day averages
  - Standard deviation bands
  - Z-scores

**Alert Logic:** Generated alerts only when metrics exceeded statistical expectations.

**Result:** Reduced false-positive data quality alerts by approximately 35%.

---

## 5. Automated Ledger Reconciliation

**Business Problem:** Finance teams manually reconciled partner settlements against internal ledgers.

**Architecture:**
```
Partner Files → Validation → Matching Engine → Exception Reporting
```

**Implementation:**
- Compared transaction references, amounts, currencies, and posting dates.
- Automated matching logic.
- Generated exception reports for unmatched records.

**Result:** Reduced reconciliation effort from approximately 6 hours per day to 20 minutes.

---

## 6. BigQuery to ClickHouse Migration

**Business Problem:** Analytics dashboards suffered from slow query performance.

**Implementation:**
- Migrated high-volume analytical workloads to ClickHouse.
- Leveraged columnar storage, compression, and vectorized execution.
- Partitioned tables by event date.

**Result:** Dashboard latency reduced from approximately 8 seconds to under 1 second.

---

## 7. CDC Pipeline (2M MongoDB Events/Day)

**Architecture:**
```
MongoDB Change Streams → Kafka → Consumer → BigQuery
```

**Implementation:**
- Captured inserts, updates, and deletes.
- Processed approximately 2 million events daily.
- Implemented merge logic using document IDs.

**Result:** Improved freshness from nightly loads to under 5 minutes.

---

## 8. BigQuery Cost Optimization

**Problem:** Large queries scanned excessive amounts of data.

**Implementation:**
- Partitioned tables by event_date.
- Clustered on high-cardinality fields.
- Refactored dbt models for partition pruning.

**Result:** Reduced scan volume from 12 TB/day to 7 TB/day and lowered query costs by approximately 40%.

---

## 9. dbt Marts and Automated Testing

**Implementation:**
- Built approximately 15 dbt marts.
- Implemented generic tests: `unique`, `not_null`, `accepted_values`, `relationships`.
- Implemented custom financial tests:
  - Ledger balancing
  - Reconciliation validation
  - FX coverage checks

**Result:** Reduced data freshness from 24 hours to 15 minutes across 30+ models.

---

## 10. Azure Streaming Pipeline (2M Holdings/Day)

**Architecture:**
```
ADF → Kafka → Databricks → Microsoft Fabric
```

**Implementation:**
- Ingested holdings files from multiple custodians.
- Standardized schemas in Databricks.
- Applied validations and transformations.
- Published curated datasets into Fabric.

**Result:** Supported approximately 2 million holdings per day across 500 funds.

---

## 11. SQL Reporting and Power BI Dashboards

**Business Problem:** Business users relied on five separate spreadsheets.

**Implementation:**
- Consolidated data into SQL models.
- Built Power BI dashboards.
- Enabled slicing by fund, region, customer, and risk category.

**Result:** Created a single source of truth and eliminated manual spreadsheet consolidation.

---

## 12. Shared Metrics Catalogue

**Problem:** Different teams defined business metrics differently.

**Implementation:**
- Documented metric definitions.
- Defined SQL logic.
- Assigned metric ownership.
- Established refresh schedules.

**Example:** "Active Customer" could have different meanings for Operations, Finance, and Compliance.

**Result:** Enabled self-service reporting and reduced data request turnaround from days to same-day.
