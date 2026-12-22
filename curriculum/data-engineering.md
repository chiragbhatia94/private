# Staff-Level Data Engineering Curriculum

Focused breadth-first revision + depth gap-fillers for Staff-level data platform and pipeline design interviews (building on existing production experience with Kafka, Spark, Airflow, BigQuery, Cassandra, and Elasticsearch).

**Study Notes:** [`../notes/data-engineering/REAME.md`](../notes/data-engineering/REAME.md) *(Darshil Parmar — Data Engineering 101 / Fundamentals of Data Engineering overview)*

---

## Core Mental Model & Production Standards (Staff Level)

1. **Idempotency & Safe Backfills:** Every pipeline stage produces the same result when re-run for the same time window. Prefer atomic **partition-level overwrites** (`dt=YYYY-MM-DD`) or deterministic `MERGE/UPSERT` over blind `APPEND`.
2. **Write-Audit-Publish (WAP):** Write to a staging branch/table -> run automated data quality checks (null rates, row-count deltas, schema/bounds) -> atomically swap/publish to production only if checks pass.
3. **Lakehouse Table Formats (Parquet + Iceberg / Hudi / Delta):** Metadata layers over object storage providing ACID transactions, time travel, hidden partitioning, and safe schema evolution.
   - **Apache Hudi:** Built for incremental processing & CDC/upserts. Know **Copy-on-Write (CoW)** (synchronous Parquet rewrite; slower writes, fastest reads) vs. **Merge-on-Read (MoR)** (row-based delta logs + async compaction; fastest writes for streaming/CDC) and query types (**Snapshot**, **Incremental**, **Read-Optimized**).
   - **Apache Kudu** *(if referenced)*: Columnar storage engine sitting between Parquet (scan-heavy) and Cassandra/HBase (point lookups).
4. **Right-Sizing Compute (When *Not* to Use Spark):** For datasets <50–100 GB, avoid cluster orchestration/shuffle overhead; consider single-node vectorized engines (**DuckDB / Polars**).
5. **Decoupling Scientific / Algorithm Workloads:** Containerized, versioned execution (Docker image or Python wheel + strict I/O schema contract); platform owns orchestration, scaling, retries, and lineage while algorithm teams own validation/correctness.
6. **Out-of-Order / Late-Arriving Telemetry:** Event-time windowing + watermarks for near-real-time alerting, paired with idempotent partition-overwrite batch reconciliation.

---

## Phase 1: Breadth-First Video Triage (~2.5 hrs at 1.5x, Cherry-Picked)

Do not watch all 4 videos end-to-end (~5.5 hrs with ~70% overlap). Keep a two-column note open while watching: **Concept** | **My Production Example**.

| Video | Status / Verdict | Exact Timestamps | Focus |
| :--- | :--- | :--- | :--- |
| **[Darshil Parmar — 25 Mins DE Overview](https://www.youtube.com/watch?v=5ubG_ui8cfM)** | **Done (Notes captured)** | Full video | Fundamentals of Data Engineering lifecycle -> saved in [`../notes/data-engineering/REAME.md`](../notes/data-engineering/REAME.md). |
| **[Ankit Bansal — System Design for Data Engineers in 45 Mins](https://www.youtube.com/watch?v=pVVPWNGESk0)** | **Watch Full** (~30m at 1.5x) | `00:00` – `44:54` | 5-step framework, 10 building blocks, real-time OLAP (**Pinot, Druid, ClickHouse**), and **CDC-to-Lakehouse (SCD Type 2)** case study. |
| **[Manjinder Brar — DE System Design (Zero to Senior)](https://www.youtube.com/watch?v=auIupgKGNTg)** | **Cherry-Pick** (~40m at 1.5x) | **Module 1**, **Module 3**, **Module 4** | Ingestion pitfalls (back-pressure, late data, schema evolution); Spark shuffles/skew/AQE, Flink watermarks, Lambda vs. Kappa; Airflow vs. Dagster, circuit breakers, DLQs, lineage. *(Skip Module 5 basics & Module 6 intro.)* |
| **[Afaque Ahmad — How I Mastered DE System Design Interviews](https://www.youtube.com/watch?v=r58Cf_kc_bY)** | **Cherry-Pick** (~65m at 1.5x) | `1:02:29`–`1:16:40`, `1:23:59`–`1:27:33`, `1:29:02`–End | Medallion/OBT/Liquid Clustering; Delta/Iceberg/Hudi; Data Contracts, Idempotency, Backfills, Schema Evolution; Uber/DoorDash walkthrough. |

### Optional Short Gap-Fillers (10–30 min each, watch only as needed)
- **Open Table Formats (~14m):** [Iceberg vs. Hudi vs. Delta Tables (Darshil Parmar)](https://www.youtube.com/watch?v=LRqmFX6mOM0)
- **Airflow Internals (~8m):** [Apache Airflow Architecture Deep Dive (Arun Yadav)](https://www.youtube.com/watch?v=Fw5mMXfZBiE)
- **Real-Time OLAP:** [ClickHouse vs. Apache Druid vs. Apache Pinot (Uplatz)](https://m.youtube.com/watch?v=MaoTeMaQmrE)
- **Spark Tuning (~21m):** [SPARK: 10 Concepts (Ankit Bansal)](https://www.youtube.com/watch?v=UGCQRXIchgo)
- **Active Recall (~30m):** [DE Interview Prep — 20 Questions (Ankit Bansal)](https://www.youtube.com/watch?v=J3SIOMDahDU)

---

## Phase 2: Depth & Gap-Filler Reading (~60–75 min)

### 1. Apache Hudi & Lakehouse Table Formats (~15 min)
- Read [Apache Hudi Table & Query Types](https://hudi.apache.org/docs/table_types/) and [Concepts](https://hudi.apache.org/docs/concepts/).
- Focus: **CoW vs. MoR** write/read/compaction tradeoffs; Snapshot vs. Incremental vs. Read-Optimized queries; when to pick Iceberg vs. Hudi vs. Delta Lake.

### 2. SQL Aggregation & OLAP Engines (~10 min)
Know where each category sits vs. BigQuery / Spark:
- **Distributed SQL over Data Lakes:** **Trino / Presto** (interactive SQL directly over Parquet/Iceberg/Hudi).
- **Real-Time OLAP:** **ClickHouse, Apache Druid, Apache Pinot** (sub-second `GROUP BY`, rollups, time-series over Kafka streams).
- **Embedded / Single-Node SQL:** **DuckDB** (vectorized SQL inside Python over local/S3 Parquet).

### 3. Apache Airflow 3.x Architecture & Orchestration Tradeoffs (~15 min)
- Skim [Airflow Architecture Overview](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html).
- Components: **DAG Processor** (parses DAG bundles into Metadata DB), **Scheduler** (checks dependencies, queues tasks), **API Server** (3.0+: Task Execution API mediating worker/UI calls with no direct DB creds in workers), **Workers**, and **Triggerer** (`asyncio` loop for deferrable operators).
- Executors: `CeleryExecutor` (fast startup, lightweight tasks) vs. `KubernetesExecutor` (pod isolation, custom scientific deps) vs. `EdgeExecutor` (3.0+: remote HTTP/HTTPS execution near on-prem/air-gapped data sources).
- **XComs:** Metadata/URIs only — never pass data payloads.
- **Airflow vs. Dagster:** Task-centric imperative DAGs vs. asset-centric data-aware lineage & observability.

### 4. Change Data Capture (CDC) & Safe Publishing (~15 min)
- **Log-Based CDC (Standard):** Debezium tailing WAL/Binlog -> Kafka. Near-zero OLTP load, preserves ordering, captures hard deletes via **tombstone records** (key + `null` payload for compaction).
- **Query-Based CDC (Polling):** `WHERE updated_at > checkpoint` — misses hard deletes & intermediate states, adds OLTP read load.
- **Transactional Outbox Pattern:** Write domain mutation + `outbox` row in the same local DB transaction; tail `outbox` with Debezium to eliminate dual-write failures.
- **Edge Cases:** Consistent initial snapshot (locking vs. incremental watermarking) and Schema Registry compatibility rules (Avro/Protobuf).
- **WAP Pattern:** Stage -> DQ Audit -> Atomic Publish.

### 5. Spark Performance Tuning Levers (~10 min)
- **Data Skew:** AQE skew join optimization or key salting.
- **Shuffle Minimization:** Broadcast Hash Joins for small dimension tables (<10–100 MB).
- **Partitioning vs. Bucketing:** Low-cardinality pruning columns (`date`, `sensor_id`) vs. high-cardinality repeated join keys.
- **Small Files Problem:** Periodic compaction or `coalesce()` (vs. full-shuffle `repartition()`).

---

## Phase 3: Active Recall & Whiteboard Dry Run (~45–60 min)

1. **Whiteboard Prompt (~30 min, using 5-step or RADIO framework):**
   > *"Design a data platform that ingests orbital telemetry from ground and space-based sensors, runs algorithm-team collision/threat models in near real-time for operator dashboards, and supports historical reprocessing when scientists release a new model version."*
2. **Tighten 3 Staff Leadership Stories (~15 min):**
   - **Cross-team technical influence:** Protobuf contract governance (50+ services) / multi-tenant HITL onboarding (8 weeks -> 1 week).
   - **Reliability under scale:** 600M+ SKU checkpointed backfill with priority-aware rate limiting without starving live Kafka traffic.
   - **Partnering with ML/Science teams:** CADIX multi-stage inference orchestration & automated QC pipelines.
3. **Framing Gaps Without Bluffing (e.g., Hudi / ClickHouse):**
   - Anchor on production equivalents (BigQuery for columnar SQL aggregations, Spark/Kafka for batch/streaming, Cassandra/ES for serving), then name the exact architectural tradeoff where you would pick Hudi MoR/Iceberg (high-frequency CDC/upserts) or ClickHouse/Druid (sub-second live `GROUP BY` dashboards).
