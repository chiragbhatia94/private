# Pushgateway Cardinality Analysis

> Impact of `run_id` in grouping keys on Pushgateway memory and operational overhead.

## Context

When using Prometheus Pushgateway for Airflow batch observability, adding `run_id` to the grouping key fixes race conditions (parallel tasks overwriting each other) but introduces **high cardinality** — every task execution creates a unique metric group that persists indefinitely in the Pushgateway's in-memory store.

This document models the cardinality impact across realistic DAG fleet configurations.

### Grouping Keys Analysed

**DAG-level** (`job=airflow_dags`):
```
{dag_id, run_id, instance}
```

**Task-level** (`job=airflow_tasks`):
```
{dag_id, task_id, run_id, instance}
```

Each unique combination of grouping key values = 1 Pushgateway group.
Each group holds ~5-8 metric names (state gauge, duration, timestamps, retries, etc.).

---

## Scenario 1: Base Fleet (50 DAGs, no sub-10-min schedules)

### Inputs

| DAG Category | Count | Schedule       | Runs/Day |
|--------------|-------|----------------|----------|
| Every 10 min | 5     | `*/10 * * * *` | 144      |
| Hourly       | 30    | `0 * * * *`    | 24       |
| Daily        | 15    | `0 0 * * *`    | 1        |
| **Total**    | **50**|                |          |

- **Avg tasks per DAG**: 5

### Groups Per Day

| Level        | 10-min         | Hourly         | Daily      | **Total**  |
|--------------|----------------|----------------|------------|------------|
| DAG groups   | 5 × 144 = 720  | 30 × 24 = 720  | 15 × 1 = 15 | **1,455**  |
| Task groups  | 5×5×144 = 3,600| 30×5×24 = 3,600| 15×5×1 = 75| **7,275**  |
| **Combined** | **4,320**      | **4,320**      | **90**     | **8,730**  |

### Accumulation Over Time (No Sweeper)

| Timeframe | Groups Accumulated | Time Series (~6/group) |
|-----------|--------------------|------------------------|
| 1 day     | ~8,730             | ~52K                   |
| 7 days    | ~61,110            | ~367K                  |
| 21 days   | ~183,330           | ~1.1M                  |
| 30 days   | ~261,900           | ~1.6M                  |
| 90 days   | ~785,700           | ~4.7M                  |

### Verdict

At 21-day retention with a Sweeper: **~183K groups, ~1.1M series, ~1-1.5 GB memory**.

This is the **sweet spot** for Pushgateway + Sweeper. Comfortable memory footprint, manageable Prometheus scrape times, and the Sweeper only needs to clean ~8,730 groups/day (~6/minute) — trivial.

---

## Scenario 2: Add 1 DAG at 1-min Schedule (51 DAGs)

### Inputs

| DAG Category | Count | Runs/Day |
|--------------|-------|----------|
| Every 1 min  | 1     | 1,440    |
| Every 10 min | 5     | 144      |
| Hourly       | 30    | 24       |
| Daily        | 15    | 1        |
| **Total**    | **51**|          |

### Groups Per Day

| Level        | 1-min           | 10-min  | Hourly  | Daily | **Total**  |
|--------------|-----------------|---------|---------|-------|------------|
| DAG groups   | 1,440           | 720     | 720     | 15    | **2,895**  |
| Task groups  | 1×5×1,440=7,200 | 3,600   | 3,600   | 75    | **14,475** |
| **Combined** | **8,640**       | 4,320   | 4,320   | 90    | **17,370** |

### At 21-Day Retention

| Metric                  | Value        |
|-------------------------|--------------|
| Total groups            | **~364,770** |
| Time series (~6/group)  | **~2.2M**   |
| Pushgateway memory      | **~2-3 GB** |
| Sweeper deletes/day     | ~17,370      |

### Composition

A **single** 1-min DAG contributes **~50%** of total cardinality (8,640 out of 17,370 daily groups) — equal to 30 hourly DAGs + 5 ten-minute DAGs combined.

### Verdict

Workable but at the **upper bound** of comfortable. The Sweeper must reliably purge ~17K groups/day. If it stalls for a couple days, accumulation gets aggressive fast.

---

## Scenario 3: 10 DAGs at 1-min Schedule (60 DAGs)

### Inputs

| DAG Category | Count  | Runs/Day |
|--------------|--------|----------|
| Every 1 min  | **10** | 1,440    |
| Every 10 min | 5      | 144      |
| Hourly       | 30     | 24       |
| Daily        | 15     | 1        |
| **Total**    | **60** |          |

### Groups Per Day

| Level        | 1-min             | 10-min  | Hourly  | Daily | **Total**  |
|--------------|--------------------|---------|---------|-------|------------|
| DAG groups   | 10×1,440 = 14,400  | 720     | 720     | 15    | **15,855** |
| Task groups  | 10×5×1,440 = 72,000| 3,600   | 3,600   | 75    | **79,275** |
| **Combined** | **86,400**         | 4,320   | 4,320   | 90    | **95,130** |

### At 21-Day Retention

| Metric                  | Value          |
|-------------------------|----------------|
| Total groups            | **~1,997,730** |
| Time series (~6/group)  | **~12M**       |
| Pushgateway memory      | **~12-20 GB**  |
| Sweeper deletes/day     | ~95,130        |

### Composition

| Category                    | % of Daily Cardinality |
|-----------------------------|------------------------|
| 1-min DAGs (10 DAGs)        | **90.8%**              |
| Everything else (50 DAGs)   | 9.2%                   |

### Verdict

**Architecturally untenable.** The Pushgateway is an in-memory Go map with no TTL, no eviction, no compaction. At 2M groups:

- **Memory**: 12 GB is optimistic — Go GC overhead and map fragmentation push real usage to 15-20 GB
- **Scrape time**: Prometheus scraping 12M series from a single `/metrics` endpoint takes 30-60+ seconds, likely exceeding the scrape interval
- **Sweeper pressure**: ~95K deletes/day = ~1.1 HTTP DELETEs/second sustained — feasible but non-trivial

---

## Key Takeaways

### 1. Cardinality is driven by labels, not metric type

Both Counters and Gauges produce **identical cardinality** with the same grouping keys. Switching to Gauges fixes semantic correctness (retry safety, state modelling) — it does **not** reduce cardinality, improve query performance, or eliminate the need for a Sweeper.

### 2. Schedule frequency is the dominant cardinality driver

| Schedule   | 1 DAG × 5 tasks = groups/day |
|------------|-------------------------------|
| Daily      | 6                             |
| Hourly     | 144                           |
| 10-min     | 864                           |
| 1-min      | 8,640                         |

A single 1-min DAG generates more cardinality than 30 hourly DAGs.

### 3. Pushgateway comfort zone

| Scenario                          | Groups at 21 days | Memory   | Sustainable? |
|-----------------------------------|-------------------|----------|--------------|
| 50 DAGs (10-min fastest)          | ~183K             | ~1.5 GB  | ✅ Yes        |
| +1 DAG at 1-min                   | ~365K             | ~3 GB    | ⚠️ Upper bound |
| +10 DAGs at 1-min                 | ~2M               | ~15 GB   | ❌ No         |

### 4. Sub-5-min schedules break the Pushgateway model

At sub-5-minute frequencies, DAGs behave more like near-real-time workloads. Alternatives for these:

1. **Pull-based model** — expose `/metrics` on a sidecar, let Prometheus scrape directly (no Pushgateway)
2. **Remote-write** — push to Mimir/Thanos/VictoriaMetrics with native retention and compaction
3. **Reduced granularity** — aggregate to 5-min windows instead of per-`run_id`

### 5. The Sweeper DAG is structural infrastructure

Without a Sweeper, the Pushgateway is an unbounded memory leak. Even in the comfortable Scenario 1, it would OOM within weeks/months. The Sweeper is not optional — it's a required component of the architecture.
