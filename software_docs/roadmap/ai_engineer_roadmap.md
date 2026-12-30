# Applied AI & Agentic AI Engineer: 0 to 100

**The only roadmap I follow.** Checked against the field on 30 December 2026.

**Target roles:** AI Engineer, Applied AI Engineer, LLM / Agent Engineer, AI Platform Engineer, ML Engineer (LLM systems), at big tech, AI labs, AI-native companies, crypto exchanges and trading firms.

---

## 0. Rules

1. **Order:** follow phases in sequence. Tracks A to C run alongside them all year.
2. **70 / 30:** 70% building and measuring, 30% reading.
3. **Manual core:** write by hand, without AI assistance: DSA, math, from-scratch models, the first agent loop, the first retriever, eval logic. AI coding agents are fine for boilerplate, UI, Dockerfiles, fixtures and review.
4. **Done means:** committed, a short architecture note, at least one measured number, and you can explain it aloud in 5 minutes without notes.
5. **Test out:** if you can already pass a phase's **Gate** cold, tick it and move on.
6. **Version rule:** concepts last, APIs change. Before building with any library, protocol or model, read its current official docs. That is part of following this roadmap, not a second roadmap.
7. **One main resource per phase.** Don't collect courses.
8. **Never publish a number you didn't measure.**

### Levels

| Level | Phases | You can |
|---|---|---|
| 0–20 | 1–2 | Write and deploy a tested backend service |
| 20–40 | 3–5 | Train and explain models, including a small transformer |
| 40–65 | 6–9 | Build LLM, RAG and tool-using applications |
| 65–85 | 10–12 | Ship reliable, evaluated, observable agent systems |
| 85–100 | 13–16 | Optimize, secure, fine-tune, design at scale, pass interviews |

### Pace
About **52 weeks at 15–20 hours a week** from zero. With software engineering experience, gates may cut this to 7–9 months.

| Weeks | Phases | Ship |
|---|---|---|
| 1–8 | 1, 2 | Deployed backend service |
| 9–18 | 3, 4, 5 | ML project + mini-GPT |
| 19–28 | 6, 7, 8 | Raw agent + hybrid RAG |
| 29–38 | 9, 10, 11 | MCP server + agent with eval gate. **Start applying.** |
| 39–46 | 12, 13, 14 | Load-tested, hardened flagship |
| 47–52 | 15, 16 | Fine-tune experiment + interview sprint |

---

## Parallel tracks (every week)

### Track A: DSA (4–5 h/week)
- [ ] Arrays, strings, hashing, two pointers, sliding window, prefix sums
- [ ] Stack, queue, monotonic stack, binary search (including on the answer)
- [ ] Linked lists, trees, BST, tries, heaps
- [ ] Graphs: BFS, DFS, topological sort, union-find, Dijkstra
- [ ] Recursion, backtracking, greedy, intervals
- [ ] Dynamic programming: 1D, 2D, knapsack, strings
- [ ] Design problems: LRU/LFU cache, rate limiter, autocomplete, task scheduler

**Resource:** NeetCode 150. **Gate:** an unseen medium in 30 minutes, explaining as you go.

### Track A2: Low-level design and machine coding (2 h/week from Phase 2)
- [ ] OOP, SOLID, composition vs inheritance, interfaces
- [ ] Common patterns: strategy, factory, observer, adapter, decorator, state
- [ ] Thread safety: locks, queues, producer-consumer, deadlocks
- [ ] Practice: parking lot, splitwise, rate limiter, job scheduler, pub-sub, in-memory key-value store

**Gate:** working, extensible, tested code for an unseen problem in 90 minutes.

### Track B: Communication (1–2 h/week)
- [ ] One short technical write-up every two weeks
- [ ] Explain one concept aloud each week, recorded
- [ ] Keep a failure log: symptom, cause, fix

### Track C: Staying current (1 h/week)
- [ ] Read one paper or one serious engineering blog post
- [ ] Core papers over the year: Attention Is All You Need, RAG (Lewis et al.), Chain-of-Thought, ReAct, LoRA, DPO, Lost in the Middle
- [ ] Change this roadmap only once a quarter

---

## Phase 1: Programming foundations

**Learn**
- [ ] Python: types, data structures, functions, classes, iterators, generators, decorators, context managers, exceptions, modules, packaging
- [ ] Type hints, dataclasses, Pydantic v2
- [ ] Concurrency: `asyncio`, TaskGroup, semaphores, cancellation, threads vs processes, the GIL
- [ ] Git (branch, rebase, PR, conflict), Linux shell, processes, permissions, SSH
- [ ] Testing with pytest, mocking, linting (ruff), type checking, `uv`
- [ ] Enough TypeScript and React to build a streaming chat UI

**Build:** a CLI that fetches from three APIs concurrently with timeouts, retries with jitter, typed models and tests.

**Gate:** write an async worker with bounded concurrency from memory.

**Resource:** the official Python tutorial and asyncio docs.

## Phase 2: CS, backend and system design

**Learn**
- [ ] OS: processes, threads, memory, scheduling, I/O
- [ ] Networking: TCP, TLS, HTTP/1.1 and 2, DNS, SSE, WebSockets, gRPC
- [ ] SQL: joins, window functions, CTEs, indexes, `EXPLAIN`, transactions, isolation levels
- [ ] PostgreSQL, Redis, one message queue (Kafka or Redis Streams)
- [ ] APIs: FastAPI (or Go), auth (OAuth2, JWT), pagination, rate limiting, idempotency
- [ ] Docker, Compose, Kubernetes basics, CI/CD with GitHub Actions
- [ ] One cloud (AWS, GCP or Azure): compute, object storage, IAM, networking, managed DB, secrets
- [ ] System design: load balancing, caching, sharding, replication, queues, consistency, back-pressure, circuit breakers, SLOs

**Build:** a job-processing service with API, Postgres, Redis, queue, workers, Docker and CI, deployed to a cloud.

**Gate:** design a URL shortener and a notification system, with capacity estimates.

**Resource:** *Designing Data-Intensive Applications* (Kleppmann).

## Phase 3: Math for AI

**Learn**
- [ ] Linear algebra: vectors, matrices, dot product, norms, projections, eigenvalues, SVD
- [ ] Calculus: derivatives, chain rule, gradients, Jacobians
- [ ] Probability: conditional probability, Bayes, distributions, expectation, variance
- [ ] Statistics: sampling, confidence intervals, hypothesis tests, bootstrap, A/B testing
- [ ] Optimization and information theory: gradient descent, SGD, Adam, entropy, cross-entropy, KL divergence

**Implement (NumPy):** matrix ops, PCA, linear and logistic regression with your own gradients, a bootstrap confidence interval.

**Gate:** derive the logistic regression gradient on paper.

**Resource:** *Mathematics for Machine Learning* (Deisenroth et al.).

## Phase 4: Classical ML and data

**Learn**
- [ ] NumPy, pandas, data cleaning, feature engineering
- [ ] Linear models, trees, random forests, gradient boosting, k-NN, k-means
- [ ] Train/validation/test, cross-validation, walk-forward splits, data leakage
- [ ] Bias–variance, regularization, class imbalance, tuning
- [ ] Precision, recall, F1, ROC-AUC, PR-AUC, calibration, Brier score
- [ ] Recommendation and ranking: candidate generation, two-tower, ranking, NDCG
- [ ] Data pipelines: batch vs streaming, orchestration, data validation, feature stores, training/serving skew

**Build:** an end-to-end model (anomaly detection or ranking) with a leakage-safe split, served by an API, with drift checks.

**Gate:** given 99% accuracy on fraud data, explain why it may be worthless.

**Resource:** *An Introduction to Statistical Learning with Python*.

## Phase 5: Deep learning and transformers

**Learn**
- [ ] Neurons, backpropagation, activations, losses, initialization
- [ ] Normalization, dropout, residuals, optimizers, learning-rate schedules
- [ ] PyTorch: tensors, autograd, modules, data loaders, mixed precision, profiling
- [ ] CNN and RNN ideas (short)
- [ ] Transformers: tokenizers (BPE), embeddings, positional encoding (RoPE), self- and multi-head attention, masking, KV cache, mixture of experts
- [ ] Pretraining, instruction tuning, scaling laws

**Implement by hand:** autograd for scalars, an MLP, BPE tokenizer, attention, a mini-GPT with a training loop and sampling.

**Gate:** write scaled dot-product attention with a causal mask and explain every tensor shape.

**Resource:** Karpathy, *Neural Networks: Zero to Hero*.

## Phase 6: LLM mechanics and APIs

**Learn**
- [ ] Message roles, tokens, context windows, usage accounting (input, output, cached, reasoning)
- [ ] Sampling: temperature, top-p, top-k, stop sequences. Some reasoning models restrict these, so check the docs
- [ ] Standard vs reasoning models, effort and thinking budgets
- [ ] Streaming, partial tool calls, client disconnects
- [ ] Structured outputs vs JSON mode; refusals, truncation, validation and one retry
- [ ] Prompt caching: static content first
- [ ] Embeddings: cosine, dot, L2 (on unit-length vectors cosine and dot are identical), Matryoshka, quantization
- [ ] Multimodal input (images, PDFs, audio)
- [ ] Model selection: closed vs open weights; quality, latency, cost, privacy; why public benchmarks don't replace your own eval

**Build:** a provider-neutral client across two providers with raw SDKs: retries, streaming, structured output, cost logging, failover.

**Gate:** estimate the monthly cost and latency of a chatbot from traffic and token counts.

**Resource:** *AI Engineering* (Chip Huyen), used through Phase 12.

## Phase 7: Prompt and context engineering

**Learn**
- [ ] System prompt structure: role, task, tool policy, uncertainty, output contract
- [ ] Few-shot and dynamic few-shot, prompt chaining, plan-and-execute, reflection, self-consistency
- [ ] Separating untrusted data from instructions (helps, but is not a security boundary)
- [ ] Context budgets, ordering, pruning tool output, compaction
- [ ] External memory: files, scratchpads, handles instead of huge payloads
- [ ] Just-in-time retrieval and tool loading
- [ ] Prompt versioning and regression testing

**Build:** a raw Python ReAct agent, no framework, with max steps, cost cap, loop detection and compaction.

**Gate:** given a failing transcript, say whether the fault is prompt, context, tool or model, and prove it with a test.

## Phase 8: Retrieval and RAG

**Learn**
- [ ] Parsing: Markdown, HTML, PDF layout, tables, OCR
- [ ] Chunking: fixed, structural, semantic, parent-child, contextual retrieval
- [ ] Metadata, versioning, incremental re-indexing, deletion
- [ ] BM25, dense retrieval, hybrid, reciprocal rank fusion
- [ ] ANN: HNSW, IVF, product and binary quantization
- [ ] `pgvector`, plus one of Qdrant, Weaviate or Milvus
- [ ] Query rewriting, multi-query, HyDE, step-back
- [ ] Cross-encoder reranking, MMR, deduplication
- [ ] Citations, abstention, permission filtering before retrieval
- [ ] Agentic RAG, GraphRAG, text-to-SQL, and when plain search beats all of them

**Implement by hand:** BM25, brute-force vector search, RRF, recall@k and MRR.

**Build:** a hybrid RAG service with ingestion, reranking, ACL filtering, citations and a labelled query set.

**Gate:** for a wrong answer, locate the failure: ingestion, chunking, retrieval, ranking or generation.

## Phase 9: Tools, MCP, A2A and skills

**Learn**
- [ ] Tool design: narrow tools, clear descriptions, units, actionable errors, parallel calls
- [ ] Read vs write tools, approval, idempotency
- [ ] MCP (spec 2026-07-28): stateless requests, `server/discover`, tools, resources, prompts
- [ ] MCP Multi Round-Trip Requests (how a server now asks for user input), Tasks and MCP Apps extensions, OAuth authorization
- [ ] Know but don't build on: Roots, Sampling, Logging, HTTP+SSE transport (all deprecated)
- [ ] Agent-to-Agent (A2A): agent cards, task lifecycle, artifacts
- [ ] Agent Skills: `SKILL.md` folders loaded only when needed
- [ ] When to use a plain function, CLI, API, MCP or a skill

**Build:** an authenticated MCP server over Postgres and market data, your own client, and one skill.

**Gate:** run two server instances behind a load balancer and show any request can hit either.

**Resource:** the official MCP specification.

## Phase 10: Agents, harnesses and orchestration

**Learn**
- [ ] Workflow vs agent: use the simplest that works
- [ ] Patterns: chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer
- [ ] Harness engineering: the loop, tools, context, permissions, limits, verification, recovery
- [ ] State, reducers, checkpointing, durable execution, replay (checkpoints don't undo side effects)
- [ ] Human approval: approve, edit, reject, resume
- [ ] Memory: working, semantic, episodic, procedural; conflicts, expiry, deletion
- [ ] LangChain 1.x and LangGraph 1.x; know PydanticAI and one provider agent SDK
- [ ] Multi-agent: subagents, handoffs, isolation, and why one agent often wins
- [ ] Coding agents, browser and computer use, sandboxed code execution
- [ ] Voice and real-time agents (overview)

**Build:** a LangGraph agent with Postgres checkpoints, routing, retries, approval gate and memory. Kill it mid-run and resume it.

**Gate:** justify agent vs workflow for three problems.

**Resource:** official LangGraph documentation.

## Phase 11: Evals and observability

**Learn**
- [ ] Error analysis: read 100 traces, label failures, group them, fix the largest group first
- [ ] Golden sets (50–200+), edge and adversarial cases, held-out split
- [ ] RAG: recall@k, precision@k, MRR, NDCG, faithfulness, relevance
- [ ] Agents: final state, tool choice, arguments, trajectory, steps, cost per success
- [ ] Reliability: `pass@k` vs `pass^k`
- [ ] Graders: code first, LLM judge second; position and length bias; agreement with human labels (Cohen's kappa)
- [ ] Confidence intervals on eval scores
- [ ] OpenTelemetry tracing, Langfuse or LangSmith
- [ ] Online signals, A/B tests, canary releases, turning incidents into test cases

**Build:** an eval suite in CI that blocks a bad prompt or model change, plus dashboards for quality, p95 latency and cost.

**Gate:** show whether V2 beats V1, or whether the difference is noise.

**Resource:** official OpenTelemetry and Langfuse documentation.

## Phase 12: Production and AI system design

**Learn**
- [ ] Model routing and cascades, gateways, fallbacks, quotas
- [ ] Caching: exact, semantic (tenant-safe), provider prefix
- [ ] Queues, batch APIs, back-pressure, long-running jobs
- [ ] LLMOps/MLOps: registries for prompts, models and data; reproducibility; rollback
- [ ] Multi-tenancy, reliability, incident response, capacity planning
- [ ] AI UX: streaming progress, citations, undo, feedback

**Practice designs:** enterprise search, support agent, code review bot, document extraction, LLM gateway, eval platform, recommendation system.

Use this order: goal → requirements → success metric → data → design → estimates → evals → failures → safety → rollout.

**Build:** load-test your gateway and record where it breaks.

**Gate:** a 45-minute design aloud with real arithmetic.

## Phase 13: Inference and GPUs

**Learn**
- [ ] GPU basics: memory vs compute limits, VRAM estimation
- [ ] Prefill vs decode, TTFT, inter-token latency, throughput
- [ ] Continuous batching, paged KV cache, prefix caching, speculative decoding
- [ ] vLLM and SGLang; llama.cpp for local use
- [ ] Quantization: FP8, AWQ, GPTQ, GGUF
- [ ] Distributed serving: tensor, pipeline and data parallelism; disaggregated prefill/decode
- [ ] Autoscaling and self-host vs API break-even

**Build:** benchmark naive generation against vLLM at several concurrency levels, full precision against quantized.

**Gate:** say whether a given model fits a given GPU at a given context and concurrency.

**Resource:** official vLLM documentation.

## Phase 14: Security, safety and governance

**Learn**
- [ ] Direct and indirect prompt injection, data exfiltration, memory poisoning
- [ ] OWASP Top 10 for LLM Applications, for Agentic Applications, and Agentic Skills Top 10
- [ ] Least privilege, agent identity, delegated auth, secrets isolation
- [ ] Supply chain: untrusted MCP servers, skills, packages and weights
- [ ] Quarantined-reader pattern, egress control, sandboxes (containers, gVisor, microVMs)
- [ ] Hard limits in code, never only in prompts
- [ ] PII redaction, retention, audit logs; basics of India's DPDP Act, GDPR, EU AI Act
- [ ] Bias, hallucination and misuse testing

**Build:** attack your own agent with 30+ cases, fix, and add them to CI.

**Gate:** threat-model an agent that reads email and can send money.

**Resource:** OWASP GenAI Security Project.

## Phase 15: Fine-tuning and alignment

**Learn**
- [ ] Prompt vs RAG vs fine-tune vs distill
- [ ] Dataset curation, deduplication, leakage, licensing
- [ ] SFT, LoRA, QLoRA; Hugging Face Transformers, PEFT, TRL
- [ ] DPO, RLHF, reinforcement fine-tuning, GRPO (concepts)
- [ ] Embedding and reranker fine-tuning
- [ ] Data and model parallel training (overview)

**Build:** fine-tune a small model on a narrow task and compare with your prompted baseline on accuracy, p95 latency and cost. A negative result counts.

**Gate:** argue when you would *not* fine-tune.

**Resource:** official Hugging Face PEFT and TRL documentation.

## Phase 16: Portfolio, interviews and job

### Portfolio: 1 flagship + 2 small
**Flagship:** a research agent inside AIAT (`research-agent-svc`): ingests filings and news, hybrid RAG, MCP tools over market data, approval gate, evals, tracing, security tests. Research and paper trading only.

**Small:** (1) mini-GPT from scratch, (2) inference benchmark or fine-tuning study.

Each README: problem, architecture diagram, measured before/after table, three failures and fixes, demo video, one-command run. Share no employer code or data.

### Interview prep
- [ ] Coding: DSA mediums; practical rounds (chunker, retry wrapper, tool loop, parse and validate LLM output) in 60–90 minutes
- [ ] Fundamentals: ML, transformers, sampling, RAG, evals
- [ ] System design: general and AI, 15+ timed mocks
- [ ] Project deep dive: every decision, alternative and number
- [ ] Debugging round: fix a broken RAG or agent
- [ ] AI-assisted coding: direct the tool, verify, explain every line
- [ ] Behavioural: 8 stories (ownership, conflict, failure, ambiguity, impact)
- [ ] Negotiation: compare base, bonus, stock and vesting; get competing offers

### Job search (from week 30)
- [ ] One-page resume with outcomes and numbers
- [ ] Look for AI work at your current job or an internal move
- [ ] Referrals first; 2–3 open-source contributions
- [ ] Apply in batches; log each rejection by round and fix that area

### Optional specialization (after applications start)
Pick **one**: inference performance (C++, CUDA), agent platforms, evals, or quant/finance AI.

---

## Weekly template

| Block | Hours |
|---|---|
| Current phase: build | 6–8 |
| Current phase: learn | 3–4 |
| DSA | 4–5 |
| Low-level design | 2 |
| Writing, speaking, reading | 1–2 |

**Every Sunday:** what did I ship, what number moved, what can't I explain yet?
