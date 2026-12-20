# Curriculum

# Staff-Level AI Engineering Curriculum: Framework-Agnostic Mastery + Framework Mapping

This document outlines a three-phase study plan for Staff/Principal-level AI engineering interviews. It prioritizes raw system architecture, state machines, protocol boundaries, and production controls first, then maps those exact concepts onto production frameworks (specifically LangChain and LangGraph).

---

## Phase 1: The 24-Hour Breadth Pass (1 Weekend)

**Goal:** Master the vocabulary, architectural boundaries, and system tradeoffs.

**Constraint:** Do not write a single line of code during this phase.

### Day 1: Foundations Refresher, Agentic Orchestration & Protocols (12 Hours)

**Focus:** Quick LLM mechanics refresher, then how agents reason, manage context, route, and communicate across boundaries.

- **Hours 0–0.5 (Quick Skim):** *LLM & ML Fundamentals Refresher*
    - **Resources:** Hugging Face LLM Course Ch. 1 (tokenization/attention) & Google ML Crash Course (selected modules).
    - **Objective:** Fast conceptual refresher on attention, tokenization, context limits, training vs. inference, fine-tuning vs. RAG, and ML splits/loss/overfitting.
- **Hours 0.5–3:** *Anthropic: Building Effective AI Agents*, *Effective Context Engineering*, & *Effective Harnesses for Long-Running Agents*
    - **Links:**
        - [https://www.anthropic.com/research/building-effective-agents](https://www.anthropic.com/research/building-effective-agents)
        - [https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
        - [https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
    - **Objective:** Master the 5 core workflow patterns (Prompt Chaining, Routing, Parallelization via Sectioning/Voting, Orchestrator-Workers, Evaluator-Optimizer), long-horizon context management (compaction, structured note-taking, just-in-time retrieval), and harness design.
- **Hours 3–8:** [*DeepLearning.AI](http://deeplearning.ai/): Agentic AI (Andrew Ng)*
    - **Link:** [https://www.deeplearning.ai/courses/agentic-ai](https://www.deeplearning.ai/courses/agentic-ai)
    - **Objective:** Watch at 1.5x speed, skipping coding labs. Focus on the ReAct loop, tool execution, reflection, multi-agent coordination, and component-level evaluations.
- **Hours 8–9:** *Agentic AI System Design Crash Course — Piyush Garg (Oct 2026)*
    - **Link:** [https://www.youtube.com/watch?v=TDReumVAUmI](https://www.youtube.com/watch?v=TDReumVAUmI)
    - **Objective:** Translate single-agent concepts into a backend/distributed-systems mental model before diving into interoperability protocols.
- **Hours 9–10:** *Model Context Protocol (MCP) Architecture Spec (`2026-07-28`)*
    - **Link:** [https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
    - **Objective:** Understand the vertical client-host-server boundary, stateless **Streamable HTTP** (replacing deprecated `HTTP+SSE`), per-request `_meta` capability negotiation, `server/discover`, `InputRequiredResult` elicitation, and strict server isolation.
- **Hours 10–12:** [*DeepLearning.AI](http://deeplearning.ai/): A2A: The Agent2Agent Protocol* & *A2A v1.0 Spec Overview*
    - **Links:**
        - [https://www.deeplearning.ai/courses/a2a-the-agent2agent-protocol](https://www.deeplearning.ai/courses/a2a-the-agent2agent-protocol)
        - [https://a2a-protocol.org/latest/specification/](https://a2a-protocol.org/latest/specification/)
    - **Objective:** Understand horizontal agent collaboration, `agent-card.json` discovery, state opacity, and multi-binding support (JSON-RPC, gRPC, and HTTP+JSON/REST).

### Day 2: Data, RAG Governance, Security, Evals & System Design (12 Hours)

**Focus:** How to scale, govern, secure, evaluate, and persist these systems in production.

- **Hours 1–4.5:** *Eugene Yan's Blog: Patterns for Building LLM-based Systems & Products*
    - **Link:** [https://eugeneyan.com/writing/llm-patterns/](https://eugeneyan.com/writing/llm-patterns/)
    - **Objective:** Deep dive into RAG (chunking, dense vs. sparse retrieval, Reciprocal Rank Fusion, reranking), Agentic Search vs. Vector RAG tradeoffs, semantic caching, and **enterprise RAG governance** (permission-aware metadata filtering, document-version conflicts, claim-linked evidence ledgers, and explicit abstention on unanswerable queries).
- **Hours 4.5–7.5:** *Evals, Economics & Security (Eugene Yan / [DeepLearning.AI](http://deeplearning.ai/) / OWASP)*
    - **Link:** [https://genai.owasp.org/llm-top-10/](https://genai.owasp.org/llm-top-10/)
    - **Objective:**
        - **Eval Rigor:** LLM-as-a-Judge, **repeated-run variability** (running tasks 3x for pass-rate stability), **grader calibration** (auditing judge drift), **frozen held-out datasets**, and **cost per successful task**.
        - **Economics & Security:** Prompt prefix caching, OWASP LLM Top 10, indirect prompt injection, execution sandboxing (containers/microVMs), cross-user data isolation, tamper-resistant approvals, and scoped OAuth/RBAC across agent boundaries.
- **Hours 7.5–9:** *AI System Design Tutorial — Codebasics (Oct 2026)* + *HITL & State Persistence Whiteboard*
    - **Link:** [https://www.youtube.com/watch?v=S6jy0T85DFs](https://www.youtube.com/watch?v=S6jy0T85DFs)
    - **Objective:** Watch the end-to-end walkthrough (API gateways, auth, guardrails, semantic cache, CDC freshness, HITL, model routers, fallback providers, observability). Sketch a PostgreSQL schema (`threads` + `messages` in `JSONB`, state enums: `RECEIVED`, `CLASSIFIED`, `EVIDENCE_READY`, `AWAITING_APPROVAL`, `EXECUTING`, `COMPLETED`, `FAILED`), idempotency keys, token/step circuit breakers, and OpenTelemetry span tracing.
- **Hours 9–12:** *Synthesis & Whiteboarding (Pick 2 of 3 Prompts, No Notes)*
    - **Prompt A (Autonomous SDLC Agent):** Multi-tenant PR authoring & security remediation combining an A2A Orchestrator, MCP-backed repo/RAG server, sandboxed runner, HITL gate, and eval pipeline.
    - **Prompt B (Enterprise Policy RAG):** Multi-team internal policy assistant covering ingestion, versioning, permission-aware filters, conflicting policies, citations, and an unavailable vector store.
    - **Prompt C (Support Triage with Human-Approved Refunds):** State transitions, tool contracts, tamper-resistant approvals, idempotency, recovery, tracing, cost, and handling a **timeout after an external write succeeds**.

---

## Phase 2: The Deep Execution (Later Sessions, ~2–3 Weeks)

**Goal:** Implement the raw architectural boundaries, handle edge cases, and eliminate execution blind spots without relying on frameworks first.

**Optional Structured Companion:** *AI FDE: The Forward Deployed Engineer & Agentic AI Architect* (Udemy — Ed Donner, 21.5h)

- **Course Notes/Resources:** [https://edwarddonner.com/2026/10/14/ai-fde-the-forward-deployed-engineer-agentic-ai-architect/](https://edwarddonner.com/2026/10/14/ai-fde-the-forward-deployed-engineer-agentic-ai-architect/)
- **How to use it:** Follow selectively for Agent Harness Engineering, ADLC, structured outputs, prompt caching, provider routing/fallbacks, MCP, and Evals/Observability. Save the LangGraph modules for Phase 3.

### 1. State Management, Reliability & Human-in-the-Loop (HITL)

- **Exercise:** Write a Python `FastAPI` service executing a raw ReAct `while` loop with a PostgreSQL `JSONB` event log and explicit state machine (`received` → `classified` → `evidence_ready` → `awaiting_approval` → `executing` → `completed` / `failed`).
- **Crash-Recovery Tests (Must Pass All 3):**
    1. Interruption *before* human approval.
    2. Interruption *after* the external action executes.
    3. Retry after an *uncertain/timed-out* response from a mock external write API (zero duplicate actions; zero actions without required approval).
- **Production Controls:** Row-level locking / optimistic concurrency, idempotency keys, hard `max_steps`/token budgets, malformed-JSON recovery, and OpenTelemetry span logging.

### 1.5. Agentic Workflow Patterns, Harnesses & Structured Outputs

- **Companion:** *AI FDE* (Week 1: Frontier LLMs, Structured Outputs, Prompt Caching, Provider Routing & Fallbacks).
- **Exercise:** Implement **Routing**, **Parallelization (Sectioning/Voting)**, and an **Evaluator-Optimizer** loop in raw async code using structured outputs (JSON Schema / constrained decoding).
- **Focus:** Measure latency vs. accuracy tradeoffs across sequential vs. parallel runs and verify prompt prefix caching behavior when keeping system prompts and tool schemas static.

### 2. RAG Engineering, Governance & Retrieval Tradeoffs

- **Exercise:** Build a custom hybrid retrieval pipeline without abstractions.
- **Implementation:**
    - Manual chunking (fixed vs. recursive/semantic), storing original document/page/version metadata separately from vectors.
    - BM25 sparse search + vector dense search, a **min-heap of size K** (O(N log K)) for top-K selection, **Reciprocal Rank Fusion (RRF)**, and a reranker.
    - **Enterprise Governance:** Server-side permission-aware metadata filtering, a claim-linked evidence ledger persisted separately from conversation summaries, document-version conflict handling, and explicit unanswerable-query abstention.
- **Tradeoffs:** Defend HNSW recall/latency tradeoffs vs. BM25, and articulate when **Agentic Search** (exact symbol search / `ripgrep` tool calls) beats vector RAG.

### 3. Model Context Protocol (MCP) Integration

- **Companion:** *AI FDE* (MCP & Context/Memory Layer modules).
- **Exercise:** Build an MCP server from scratch exposing a local PostgreSQL database or filesystem to an LLM.
- **Implementation:** Implement the JSON-RPC client-host-server boundaries over `stdio` or stateless **Streamable HTTP** (`2026-07-28` spec), advertising tools via `server/discover` and verifying that the server remains isolated from full conversation history.

### 4. Agent-to-Agent (A2A) Distributed Orchestration

- **Exercise:** Implement A2A v1.0 multi-turn task handshakes between two independent processes.
- **Implementation:** Expose an `agent-card.json` discovery endpoint and handle the `input-required` state transition where a remote agent pauses its loop to request missing parameters from the calling agent over HTTP (noting how operations map across JSON-RPC, gRPC, and REST bindings).

### 5. Production Evals, Observability & Adversarial Security

- **Companion:** *AI FDE* (Week 2: Architecture, Evals & Observability).
- **Exercise:** Automate non-deterministic testing and adversarial checks.
- **Implementation:**
    - Freeze a held-out split from a 20–30 case golden dataset (normal, conflicting-evidence, missing-evidence, and unavailable-tool cases).
    - Run each task **3x** to measure repeated-run variability, groundedness, context relevance, tool-call accuracy, and **cost per successful task**. Manually audit a sample of LLM-as-a-Judge scores for **grader calibration**.
    - **Adversarial Suite:** Test indirect prompt injection, **cross-user data access** (ACL bypass), and **forged approvals** against your pipeline.

---

## Phase 3: Framework Mapping & Ecosystem Overview (~4–6 Hours)

**Goal:** Translate your first-principles knowledge into the exact abstractions used by target employers—focusing heavily on **LangChain** and **LangGraph**, with a high-level scan of **LlamaIndex** and **OpenAI Agents SDK**.

### 1. Deep Focus: LangChain & LangGraph (Primary Target)

- **Resources:**
    - *LangChain Academy:* [https://academy.langchain.com/](https://academy.langchain.com/)
    - *AI FDE (Udemy):* LangGraph modules (skipped in Phase 2).
    - *LangChain Docs:* [https://docs.langchain.com/oss/python/langchain/knowledge-base](https://docs.langchain.com/oss/python/langchain/knowledge-base)
- **What to Map (First Principles → Framework):**
    - **LangChain:** Understand where it helps (model-agnostic provider wrappers, structured output parsing, document loaders/splitters, LangSmith tracing hooks) and where it hurts (leaky abstractions, debugging overhead, unnecessary chain nesting).
    - **LangGraph:** Map your Phase 2 PostgreSQL state machine directly onto LangGraph's primitives:
        - `StateGraph` & typed state reducers ↔ your explicit state enums & `messages` array.
        - Conditional edges & cycles ↔ your routing logic & ReAct `while` loop.
        - **Checkpointers** (PostgresSaver) & `thread_id` ↔ your PostgreSQL `JSONB` persistence layer.
        - **`interrupt()` / `Command(resume=...)`** ↔ your HITL pause/resume webhook flow.
- **Interview Angle:** Be ready to explain *when* LangGraph's built-in checkpointers and time-travel debugging justify its operational overhead versus *when* a lightweight custom state machine is safer and easier to debug on-call.

### 2. Quick Comparative Overview: LlamaIndex & OpenAI Agents SDK

- **LlamaIndex** ([https://developers.llamaindex.ai/python/framework/understanding/rag/](https://developers.llamaindex.ai/python/framework/understanding/rag/)):
    - **Mental Model:** Data-centric ingestion, indexing, and retrieval framework (strongest for complex document parsing, hierarchical indices, and hybrid/metadata RAG pipelines).
- **OpenAI Agents SDK** ([https://openai.github.io/openai-agents-python/](https://openai.github.io/openai-agents-python/)):
    - **Mental Model:** Lightweight, minimal-abstraction Python SDK focused on agents, typed tools, **handoffs** (multi-agent delegation), built-in guardrails, and tracing—closer to raw Python than LangGraph.