# Syllabus

# Staff Engineer Lateral Movement: 30-Day Preparation Syllabus & Schedule

## 1. Study Material & Resources

- **System Design, LLD, DSA, Behavioral:** [hellointerview.com](https://www.hellointerview.com/)
- **Java Foundations:** GeeksforGeeks / GATE DSA & DBMS Notes
- **AI/ML Engineering:**
    - [Building Effective AI Agents (Anthropic)](https://resources.anthropic.com/building-effective-ai-agents)
    - [Agent Skills with Anthropic (DeepLearning.AI)](https://www.deeplearning.ai/courses/agent-skills-with-anthropic)
    - [LangChain for LLM Application Development (DeepLearning.AI)](https://www.deeplearning.ai/courses/langchain)
    - [AI Agents in LangGraph (DeepLearning.AI)](https://www.deeplearning.ai/courses/ai-agents-in-langgraph)

---

## 2. Comprehensive Syllabus

### System Design

- **Must-Read Architectures:** Ecommerce App, Ride Sharing App, Online Auction, Notification System, Distributed Cache.
- **Core Infrastructure:** Load Balancers (L4/L7, Consistent Hashing), API Gateways (Token/Leaky Bucket).
- **Database & Storage:** Relational vs. NoSQL (B-Trees vs. LSM Trees), Partitioning/Sharding, Consistency Models (CAP, PACELC, Quorum), Replication.
- **Asynchronous & Streaming:** Message Queues vs. Event Streams, Kafka Internals (Partitions, Consumer Groups, Offsets, Exactly-Once).
- **Caching:** Patterns (Cache-aside, Write-through, Write-back), Eviction (LRU/LFU), Cache Stampede prevention.
- **Microservices:** Service Discovery, Distributed Tracing, Fault Tolerance (Circuit Breakers, Bulkheads, Jitter), Distributed Transactions (Saga, 2PC).
- **Specialized Systems:** Search Infrastructure (Elasticsearch inverted indices), Vector Databases (pgvector).

### Low-Level Design (LLD)

- **Must-Read Designs:** Consumer Producer, Tic Tac Toe, Parking Lot System, Coffee Machine.
- **Execution Framework:** Requirements -> Entities & Relationships -> Class Design -> Implementation -> Verification.

### Data Structures & Algorithms (DSA - 92 Problems)

- **Patterns:** Two Pointers, Sliding Window, Intervals, Stack, Linked List, Binary Search, Heap, DFS, BFS, Backtracking, Graphs, DP, Greedy, Trie, Prefix Sum, Matrices.

### Behavioral

- **Frameworks:** Interview Cycle (Decode, Select, Deliver), CARL Delivery (Context, Actions, Results, Learnings).
- **Target Signals:** Staff-level scope, cross-team technical governance, navigating ambiguity, conflict resolution.

### Core Java & JVM Internals

- **Memory Management:** JVM Memory Model (Heap regions, Metaspace, TLABs), GC Algorithms, Heap Dump Analysis.
- **Execution Overhead:** Autoboxing/Unboxing, `IntegerCache`, String Pool, `String.intern()`.
- **Collections:** Internal structures (treeification thresholds), exact time complexities, utility methods.
- **Concurrency:** `volatile`, `synchronized`, `Atomic` classes, `ConcurrentHashMap` locking mechanisms, Thread Pools, Virtual Threads.

### AI & ML Engineering

- **Agentic Patterns:** Prompt Chaining, Routing, Parallelization (Sectioning/Voting), Orchestrator-Workers, Evaluator-Optimizer Loops.
- **LangGraph & Orchestration:** Graph-based state management, state persistence across multiple threads, node routing, cyclic execution, and agentic search tools.
- **Production Implementation:** Evaluating framework operational overhead (LangGraph) vs. custom implementations (ADK multi-agent pipelines), Human-in-the-Loop (HITL) workflows.

---

## 3. Daily Execution Schedule (30 Days, 4.5 Hours/Day)

*Structure: 2 hrs DSA | 1.5 hrs System Design/LLD/Behavioral | 1 hr Java/AI*

### Week 1: Foundations & Architecture Core

- **Day 1:**
    - DSA: Two Pointers
    - SD: Load Balancers & API Gateways
    - Java: JVM Memory Model
- **Day 2:**
    - DSA: Sliding Window
    - SD: Relational vs NoSQL, B-Trees vs LSM
    - Java: String Pool, Autoboxing
- **Day 3:**
    - DSA: Intervals
    - SD: Partitioning, CAP/PACELC
    - Java: Collections Internals
- **Day 4:**
    - DSA: Stack
    - SD: Replication & Caching Strategies
    - Java: Concurrency Primitives
- **Day 5:**
    - DSA: Linked List
    - SD: RabbitMQ vs Kafka Internals
    - Java: Thread Pools & Virtual Threads
- **Day 6:**
    - DSA: Binary Search
    - SD: Kafka Deep Dive (Exactly-once semantics)
    - Java: GC Algorithms & Error Handling
- **Day 7:**
    - DSA: Heap
    - SD: Distributed Cache (Implementation)
    - Java: Heap Dump Analysis

### Week 2: LLD Frameworks & Agentic AI

- **Day 8:**
    - DSA: DFS
    - LLD: Delivery Framework & Consumer Producer
    - SD: Service Discovery & Tracing
- **Day 9:**
    - DSA: BFS
    - LLD: Tic Tac Toe
    - SD: Fault Tolerance (Circuit Breakers)
- **Day 10:**
    - DSA: Backtracking
    - LLD: Parking Lot System
    - SD: Distributed Transactions
- **Day 11:**
    - DSA: Graphs
    - LLD: Coffee Machine
    - SD: Search Infrastructure (Elasticsearch)
- **Day 12:**
    - DSA: DP (Part 1)
    - SD: Notification System
    - AI: Anthropic Reading (Prompt Chaining, Routing)
- **Day 13:**
    - DSA: DP (Part 2)
    - SD: Online Auction
    - AI: Anthropic Reading (Orchestrator, Evaluator loops)
- **Day 14:**
    - DSA: Greedy
    - SD: Ride Sharing App
    - AI: [DeepLearning.AI](http://deeplearning.ai/) Agent Skills

### Week 3: Advanced Systems & LangGraph Integration

- **Day 15:**
    - DSA: Trie
    - SD: Ecommerce App
    - AI: [DeepLearning.AI](http://deeplearning.ai/) LangChain overview
- **Day 16:**
    - DSA: Prefix Sum
    - SD: Vector Databases (pgvector)
    - AI: [DeepLearning.AI](http://deeplearning.ai/) AI Agents in LangGraph (State management, cyclic execution, persistence)
- **Day 17:**
    - DSA: Matrices
    - Behavioral: CARL Framework (Extract Staff-level stories)
    - AI: Real-world HITL & LangGraph agentic search implementation defense
- **Day 18:**
    - DSA: Weak Areas (Pointers/Window)
    - Behavioral: Map stories to company values
    - SD: Architecture Defense (Cassandra/ES Consistency)
- **Day 19:**
    - DSA: Weak Areas (Trees/Graphs)
    - Behavioral: Mock verbal delivery (Metrics focus)
    - SD: Architecture Defense (Protobuf & Schema Evolution)
- **Day 20:**
    - DSA: Weak Areas (DP/Greedy)
    - SD: High-Scale Ingestion Pipeline Drill
    - Java: Memory & Concurrency flash recall
- **Day 21:**
    - DSA: Timed Drill (3 random, 60m)
    - LLD: Timed Drill (Rate Limiter)
    - SD: Timed Drill (Key-Value Store)

### Week 4: Speed Drills & Final Polish

- **Day 22:** DSA Mixed (2h) | SD Mock Execution (1.5h) | LLD Code Structure Drill (1h)
- **Day 23:** DSA Mixed (2h) | SD Bottleneck Analysis Drill (1.5h) | LLD Implementation (1h)
- **Day 24:** DSA Mixed (2h) | SD CAP Trade-off Drill (1.5h) | LLD Design Patterns (1h)
- **Day 25:** SD Deep Dive: Partitioning & Failure Modes (1.5h) | Behavioral Delivery (1.5h) | Tech Flashcards (1.5h)
- **Day 26:** SD Deep Dive: Caching & Streams (1.5h) | Behavioral Delivery (1.5h) | Tech Flashcards (1.5h)
- **Day 27:** SD Deep Dive: Latency Optimization (1.5h) | Behavioral Delivery (1.5h) | Tech Flashcards (1.5h)
- **Day 28:** DSA High-Frequency Review (2h) | SD/LLD Architectures Review (1.5h) | Mental Mapping (1h)
- **Day 29:** DSA High-Frequency Review (2h) | SD/LLD Architectures Review (1.5h) | Mental Mapping (1h)
- **Day 30:** Rest, light mental walkthroughs of 5 core system designs and 4 core LLD patterns. No new material.