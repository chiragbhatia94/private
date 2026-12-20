# Curriculum

# Staff-Level AI Engineering Curriculum: Framework-Agnostic Mastery + Framework Mapping

This document outlines a three-phase study plan for Staff/Principal-level AI engineering interviews. It prioritizes raw system architecture, state machines, protocol boundaries, and production controls first, then maps those exact concepts onto production frameworks (specifically LangChain and LangGraph).

---

## Phase 1: The 24-Hour Breadth Pass (1 Weekend)

**Goal:** Master the vocabulary, architectural boundaries, and system tradeoffs using **Hello Interview's Agentic System Design** as the primary spine, supplemented by protocol specs, enterprise RAG governance, security, and state-persistence details that Hello Interview does not cover in full.

**Constraint:** Do not write a single line of code during this phase.

### Day 1: Foundations, Delivery Framework, Core Concepts & Protocols (~8–12 Hours)

**Focus:** Establish one unified interview delivery framework (matching Hello Interview's System Design structure), then cover agentic orchestration, context engineering, harnesses, and interoperability protocols.

- **Module 1: Hello Interview — In a Hurry & Core Concepts (Part 1)**
  - **Link:** [https://www.hellointerview.com/learn/agentic-system-design/in-a-hurry/introduction](https://www.hellointerview.com/learn/agentic-system-design/in-a-hurry/introduction)
  - **Sections:** *Introduction*, *Delivery Framework* (Requirements → Core Entities → API/System Interface → HLD → Deep Dives → **Evals**), *LLM Fundamentals*, *Context Engineering*, and *Agents & Harnesses*.
- **Module 2: Workflow Patterns & Long-Horizon Harnesses (Anthropic + DeepLearning.AI)**
  - **Links:**
    - [https://www.anthropic.com/research/building-effective-agents](https://www.anthropic.com/research/building-effective-agents)
    - [https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
    - [https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
    - *(Optional 1.5x depth)* [https://www.deeplearning.ai/courses/agentic-ai](https://www.deeplearning.ai/courses/agentic-ai) (ReAct loop, reflection, component-level evals)
    - *(AI Coding & Harness Practice)* **Luke Alvoeiro (Factory):** *The Multi-Agent Architecture That Actually Ships* (18m, AI Engineer) & **Matt Pocock:** *Full Walkthrough: Workflow for AI Coding* (1h36m, AI Engineer)
  - **Objective (Not in Hello Interview):** Master the 5 core workflow patterns (Prompt Chaining, Routing, Parallelization via Sectioning/Voting, Orchestrator-Workers, Evaluator-Optimizer) and long-horizon context tactics (compaction, structured note-taking, just-in-time retrieval).
- **Module 3: Model Context Protocol (MCP) Architecture Spec (`2026-07-28`)**
  - **Link:** [https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
  - **Objective (Not in Hello Interview):** Vertical client-host-server boundary, stateless **Streamable HTTP** (replacing deprecated `HTTP+SSE`), per-request `_meta` capability negotiation, `server/discover`, `InputRequiredResult` elicitation, and strict server isolation.
- **Module 4: A2A — The Agent2Agent Protocol (v1.0 Spec)**
  - **Links:**
    - [https://www.deeplearning.ai/courses/a2a-the-agent2agent-protocol](https://www.deeplearning.ai/courses/a2a-the-agent2agent-protocol)
    - [https://a2a-protocol.org/latest/specification/](https://a2a-protocol.org/latest/specification/)
  - **Objective (Not in Hello Interview):** Horizontal agent collaboration, `agent-card.json` discovery, state opacity, and multi-binding support (JSON-RPC, gRPC, HTTP+JSON/REST).

### Day 2: RAG Governance, Evals, Security, State Persistence & Problem Breakdowns (~8–12 Hours)

**Focus:** How to scale, govern, secure, evaluate, and persist agentic systems in production, applied through concrete problem breakdowns.

- **Module 5: Hello Interview — Core Concepts (Part 2): RAG & Evals**
  - **Sections:** *RAG* and *Evals* on Hello Interview.
- **Module 6: Enterprise RAG Governance & Retrieval Tradeoffs (Eugene Yan)**
  - **Link:** [https://eugeneyan.com/writing/llm-patterns/](https://eugeneyan.com/writing/llm-patterns/)
  - **Objective (Deeper than Hello Interview):** Chunking, dense vs. sparse retrieval, Reciprocal Rank Fusion (RRF), reranking, Agentic Search vs. Vector RAG tradeoffs, semantic caching, and **enterprise RAG governance** (permission-aware metadata filtering, document-version conflicts, claim-linked evidence ledgers, and explicit abstention on unanswerable queries).
- **Module 7: Eval Rigor, Economics, Security & State Persistence (OWASP + Production Controls)**
  - **Link:** [https://genai.owasp.org/llm-top-10/](https://genai.owasp.org/llm-top-10/)
  - **Objective (Gaps to Cover Explicitly):**
    - **Eval Rigor:** LLM-as-a-Judge, **repeated-run variability** (running tasks 3x for pass-rate stability), **grader calibration** (auditing judge drift), **frozen held-out datasets**, and **cost per successful task**.
    - **Economics & Security:** Prompt prefix caching, OWASP LLM Top 10, indirect prompt injection, execution sandboxing (containers/microVMs), cross-user data isolation, tamper-resistant approvals, and scoped OAuth/RBAC across agent boundaries.
    - **HITL & State Persistence Whiteboard:** PostgreSQL schema (`threads` + `messages` in `JSONB`, state enums: `RECEIVED`, `CLASSIFIED`, `EVIDENCE_READY`, `AWAITING_APPROVAL`, `EXECUTING`, `COMPLETED`, `FAILED`), idempotency keys, token/step circuit breakers, OpenTelemetry span tracing, and handling a **timeout after an external write succeeds**.
- **Module 8: Hello Interview — Problem Breakdowns (Walkthroughs + Tradeoff Defense)**
  - **Problems:** *AI Code Review Bot* (maps to Autonomous SDLC Agent), *Support Agent* (maps to Support Triage with HITL Refunds), *Personal Assistant*, and *Incident Investigation*.
  - **Drill:** Walk through 2–3 breakdowns using Hello Interview's Delivery Framework, explicitly injecting MCP/A2A boundaries, ACL-filtered RAG, and timeout-after-write idempotency into the Deep Dives.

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