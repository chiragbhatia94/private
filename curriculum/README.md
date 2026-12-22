# Curriculum — Single Source of Truth

All technical study roadmaps and active interview prep plans live here. Notion-originated curricula take precedence over any high-level summaries in `private/horizons/`.

## Authoritative Curricula
1. **[Staff-Level AI Engineering Curriculum](ai-engineering.md)** *(from Notion — authoritative)*
   - **Phase 1:** 24-Hour Breadth Pass (LLM refresher, Anthropic agent/context/harness papers, DeepLearning.AI Agentic AI, Piyush Garg system design, MCP `2026-07-28` spec, A2A v1.0, Eugene Yan RAG/governance, OWASP/Evals, Codebasics AI system design, whiteboarding).
   - **Phase 2:** Deep Execution (~2–3 weeks) — raw FastAPI + Postgres JSONB state machine & HITL crash-recovery, raw workflow patterns, hybrid BM25 + vector + RRF + governance RAG, raw MCP server, A2A v1.0 handshake, production evals & adversarial suite (*AI FDE* companion).
   - **Phase 3:** Framework Mapping (~4–6 hrs) — LangChain, LangGraph (`StateGraph`, PostgresSaver, `interrupt()`/`Command`), LlamaIndex, OpenAI Agents SDK.
   - **Study Notes:** [`../notes/ai-engineering/README.md`](../notes/ai-engineering/README.md)
2. **[Staff Engineer Interview Prep Syllabus](interview-prep-syllabus.md)** *(from Notion — authoritative)*
   - Core resources (`hellointerview.com`, GATE DSA/DBMS), System Design, LLD, 92 DSA problems, CARL Behavioral, Core Java & JVM Internals, AI/ML Engineering, and 30-day execution reference.
   - **Study Notes:** [`../notes/interview-prep/README.md`](../notes/interview-prep/README.md)
3. **[Staff-Level Data Engineering Curriculum](data-engineering.md)** *(breadth-first + depth gap-fillers)*
   - **Phase 1:** Triaged video pass (~2.5 hrs: Ankit Bansal 45m, Manjinder Brar M1/M3/M4, Afaque Ahmad selected chapters; Darshil Parmar 25m already noted).
   - **Phase 2:** Depth reading — Apache Hudi (CoW vs. MoR) & Lakehouse formats, OLAP/SQL aggregation engines (Trino, ClickHouse/Druid/Pinot, DuckDB), Airflow 3.x architecture & Airflow vs. Dagster, CDC (Debezium log-based, Outbox, WAP), and Spark tuning levers.
   - **Phase 3:** Active recall & orbital-telemetry whiteboard dry run + 3 Staff leadership stories.
   - **Study Notes:** [`../notes/data-engineering/REAME.md`](../notes/data-engineering/REAME.md)

## Active Sprint Plan
4. **[Apple (Jan 12) & Digantara (Dec 22) Prep Plan](apple-digantara-prep.md)**
   - Immediate JD-mapped execution checklist and day-by-day schedule (including 1M RPS local/edge architecture video: `https://www.youtube.com/watch?v=W4EwfEU8CGA`).
