# Interview Prep Plan — Apple (Jan 12) & Digantara (Dec 22)

*Created: 2026-12-20 | Sources: Apple JD #200677847 & Digantara Staff SWE JD*

---

## 1. Digantara — Tue, Dec 22 (Hebbal Onsite)
**Role:** Staff Software Engineer (5 days/week WFO, Hebbal) — Platform, Backend & Data Engineering (Python/Go, Spark, Airflow/Dagster/Kafka, Observability, practical Frontend-Backend contracts).

**Strategy (Dec 20–21 — Light Review Only, Protect Sleep):**
Your `batch-workloads-observability` experience (Airflow + Spark + Prometheus/StatsD + day-two ops) is already a direct match. Do not cram new topics.
- [ ] **Spark Internals & Tuning (30 min):** Shuffles, data skew/salting, broadcast vs. sort-merge joins, partitioning/coalesce, OOM debugging, incremental processing, Parquet/Iceberg basics.
- [ ] **Pipeline Reliability & Orchestration (20 min):** Retries, idempotency, backfills, data quality gates, Airflow/Kafka tradeoffs, batch + streaming convergence.
- [ ] **API Contracts & Platform Leadership (20 min):** AuthN/AuthZ, real-time data delivery to frontend, partnering with algorithm/science engineers without owning scientific correctness, mentoring & platform adoption.
- [ ] **War Stories (15 min):** Prep 2–3 concise **Headline + 3-bullet** stories (Batch Observability, cross-team platform influence, reliability incident).

---

## 2. Apple — Tue, Jan 12, 2027 (4 Face-to-Face Rounds)
**Role:** Senior Software Engineer (Java, Spring Boot & Microservices), Customer Systems — IS&T (AppleCare online support: 6B visits/yr, Genius Bar, contact center).

> **Note on Existing Notes:** You already have strong Notion notes in `private/notes/interview-prep/` for **System Design**, **DSA**, **LLD**, and **Behavioral** — **revise** those instead of re-studying from scratch. Spend fresh study time on **Java / JVM Internals / Spring / GoF**, which do not have notes yet.

### High-Priority Study Checklist (Mapped Directly to JD)

#### A. Advanced JVM & JDK Internals *(Explicit JD Priority)*
- [ ] **Memory Model & Allocation:** Heap generations (Young/Eden/Survivor/Old), Metaspace, Off-heap / Direct ByteBuffers, TLAB (Thread Local Allocation Buffer), Escape Analysis & scalar replacement.
- [ ] **Garbage Collection:** G1GC (regions, remembered sets, humongous objects, mixed GC), ZGC / Shenandoah (colored pointers, load barriers, sub-ms pauses), pause-time vs. throughput tuning, reading GC logs.
- [ ] **JIT & Execution:** Bytecode -> Interpreter -> C1/C2 Tiered Compilation, method inlining, safepoints, deoptimization, JNI overhead/pitfalls.
- [ ] **Java Concurrency & JMM:** `happens-before`, `volatile`, `synchronized` (biased/thin/fat locks) vs. `ReentrantLock`, CAS / `Atomic*` / `LongAdder`, `ConcurrentHashMap` internals (Java 8+ bins/CAS/treeification), `ThreadPoolExecutor` sizing & rejection policies, `CompletableFuture`, Virtual Threads (Project Loom) & pinning pitfalls.
- [ ] **Production Diagnostics:** Thread dumps (deadlocks, thread starvation), heap dumps (OOM / memory leaks), JFR (Java Flight Recorder).

#### B. Design Principles, GoF Patterns & LLD *(Explicit JD Priority)*
- [ ] **OOP & SOLID:** Composition over inheritance, dependency inversion, testable/extensible backend design (JUnit/Mockito testability). *(Revise `../notes/interview-prep/lld.md`.)*
- [ ] **GoF Patterns in Production Java:** Strategy, Factory/Abstract Factory, Builder, Decorator, Proxy, Chain of Responsibility, Observer, State, Template Method, Singleton (double-checked locking + `volatile`, enum singleton).
- [ ] **LLD Practice (2–3 timed problems in clean Java):** e.g., Rate Limiter, Notification/Ticket Routing System (Customer Systems domain), In-Memory Cache with TTL/LRU, Circuit Breaker.

#### C. Spring, Spring Boot & Reactive *(Explicit JD Priority)*
- [ ] **Spring Core:** IoC container, bean lifecycle & scopes, AOP proxies (JDK Dynamic vs. CGLIB, self-invocation trap), auto-configuration internals.
- [ ] **Transactions & Data:** `@Transactional` propagation, isolation levels, rollback rules, connection pooling (HikariCP tuning).
- [ ] **Spring WebFlux / Project Reactor:** Event-loop model (Netty), `Mono`/`Flux`, backpressure, why blocking I/O kills WebFlux threads, when MVC + Virtual Threads beats WebFlux.

#### D. High-Scale Distributed Systems, Databases & Networking *(AppleCare 6B Visits/Yr)*
- [ ] **1M RPS Local/Edge Architecture Deep-Dive:** Watch `https://www.youtube.com/watch?v=W4EwfEU8CGA` and distill key concurrency/OS/networking takeaways into `garden/drafts/`.
- [ ] **Networking & Edge (Explicit Preferred JD):** OSI model, TCP 3-way handshake & slow start, TLS/HTTPS handshake, HTTP/1.1 vs HTTP/2 (multiplexing, HOL blocking) vs HTTP/3 (QUIC), DNS, CDN caching & invalidation, L4 vs L7 load balancing. *(Revise `../notes/interview-prep/system-design/core-concepts/networking-essentials.md`, `key-technologies/cdn.md`, `key-technologies/load-balancer.md`.)*
- [ ] **Relational (Postgres/MySQL) & NoSQL (Cassandra/MongoDB):** Indexing (B-Tree, composite index order, covering indexes), query execution plans (`EXPLAIN ANALYZE`), MVCC & isolation anomalies, Cassandra partitioning/clustering keys/compaction/consistency levels, schema design tradeoffs. *(Revise `../notes/interview-prep/system-design/core-concepts/data-modeling-indexing.md`, `sharding.md`, `cap-theorem.md`, `key-technologies/core-database.md`.)*
- [ ] **Distributed Reliability:** Idempotency keys, retries with exponential backoff + jitter, circuit breakers, bulkheads, distributed locking, saga/outbox pattern, K8s deployment & zero-downtime rollouts.
- [ ] **Bonus Differentiator:** Leverage your **Airflow / Spark / Observability** depth (explicitly listed under Apple Preferred Qualifications).

#### E. DSA & Tech Lead Communication
- [ ] **DSA (Java):** 1–2 timed medium/hard problems/day during Jan 3–11 (trees/graphs, sliding window, heap, DP, concurrency coding) — clean, bug-free Java. *(Revise `../notes/interview-prep/dsa/dsa.md` & `constraints-to-complexity.md`.)*
- [ ] **Staff/TL Behavioral & Design Reviews:** Prep 3 crisp **Headline + 3-bullet** stories (architecture tradeoff under pressure, cross-team influence/mentoring, high-scale outage/performance fix). *(Revise `../notes/interview-prep/behavioral.md` & `system-design/delivery-framework.md`.)*

---

## 3. Execution Schedule (Dec 20 – Jan 12)

| Dates | Focus | Guardrail |
| :--- | :--- | :--- |
| **Mon, Dec 21** | **1M RPS video** (`W4EwfEU8CGA`, ~2 hrs) + **AI Coding talks** (Luke Alvoeiro 18m + Matt Pocock 1h36m) + **start `urhives.com`** (~4–5 hrs) + bike orders | 90-min blocker cap on `urhives`; 5–6 hrs chill. |
| **Tue, Dec 22** | **Morning (~4 hrs):** Review `system-design/` notes + `batch-workloads-observability/posts/`. **Afternoon:** **Digantara F2F (Hebbal)** | Evening off / chill. |
| **Wed, Dec 23** | Continue **`urhives.com`** (~5–6 hrs) + **JVM Memory & GC** (~3 hrs) + bike orders | 90-min blocker cap on `urhives`; 5–6 hrs chill. |
| **Thu, Dec 24** | **AI Eng Phase 1 — Day 1** (Hello Interview + Anthropic + MCP + A2A) + bike prep | No code; 5–6 hrs chill. |
| **Fri, Dec 25** | **AI Eng Phase 1 — Day 2** (Hello Interview RAG/Evals/Breakdowns + Eugene Yan + OWASP/HITL) + bike prep | No code; 5–6 hrs chill. |
| **Sat, Dec 26** | **JVM Concurrency/GC wrap-up** (~3–4 hrs) or finish/park `urhives.com` + 4 Goal Cards note | Bike packing + early sleep. |
| **Dec 27 – Jan 2** | **Bike Trip** | **Zero study, zero laptop.** Full recharge. |
| **Jan 3 – Jan 4** | **Apple Sprint — JVM & Concurrency:** GC (G1/ZGC), JMM, JIT, `ConcurrentHashMap`, `ThreadPoolExecutor`, Virtual Threads, JFR/dumps | Start Jan 30-day morning anchor habit. |
| **Jan 5 – Jan 6** | **Apple Sprint — Design Patterns, LLD & Spring:** SOLID, GoF patterns, 2 timed Java LLD problems, Spring/WebFlux/@Transactional | 1–2 timed DSA problems/day in Java. |
| **Jan 7 – Jan 8** | **Apple Sprint — Distributed Systems, DBs & Networking:** Postgres + Cassandra schema/query tuning, HTTP/TLS/CDN/LB, 2 AppleCare-scale system designs | Practice **Headline + 3-bullet** delivery out loud. |
| **Jan 9 – Jan 10** | **Apple Sprint — Mock Loops & Gap Closure:** Full timed mocks (DSA + LLD + HLD + JVM rapid-fire) | Keep 1 Protected Zero Day (Jan 10 or Jan 11 light). |
| **Mon, Jan 11** | Light review of cheat-sheets & behavioral stories only | **Hard stop by 6 PM**; sleep 8 hours. |
| **Tue, Jan 12** | **Apple Onsite (4 Rounds)** | Pause 3 seconds, lead with headline, stay composed. |
