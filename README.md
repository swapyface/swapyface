# Swapnil Mahure Staff Applied AI Architect @IBM

Staff Applied AI Architect with 13+ years of experience designing production machine learning, hybrid retrieval, and multi-agent systems across regulated financial services, insurance, and education.
Focused on bridging frontier foundation models and enterprise reliability—specializing in Model Context Protocol (MCP) standardization, context engineering, deterministic tool execution, and eval-driven model governance.


• **LinkedIn:** https:www.linkedin.com/in/swapyface
• **Hugging Face:** https:www.huggingface.co/Swapy17
• **Email:** swapnil.e.mahure@gmail.com

## AI Systems Engineering Portfolio

Five independently runnable reference implementations spanning the full AI lifecycle—from distributed pretraining and post-training alignment to paged KV-cache inference, durable execution, and fault-injected agent evaluation.

```mermaid
flowchart TD
    T["Distributed LLM Training — parallelism and recovery"] -.-> A["LLM Post-Training & Alignment — SFT, preference learning and RL"]
    A -.-> I["LLM Inference Engine — KV cache, scheduling and serving"]
    I -.-> R["Agent Execution Runtime — durable orchestration and tool policy"]
    R -.-> E["Agent Reliability — fault injection and state-based evaluation"]
    E -. feedback .-> R
    classDef model fill:#e8eefc,stroke:#31487c,color:#172b45
    classDef runtime fill:#e5f3f2,stroke:#25665e,color:#172b45
    classDef eval fill:#fff0dd,stroke:#8b5727,color:#172b45
    class T,A,I model
    class R runtime
    class E eval
```

The dashed arrows describe conceptual lifecycle relationships, not implemented cross-repository integrations or a deployed end-to-end platform. Each repository contains its own architecture diagram, implementation, benchmarks and limitations.

## Featured Projects

| Project | Focus |
|---|---|
| [Agent Reliability](https://github.com/swapyface/agent-reliability) | Agent evaluation, fault injection, bounded recovery, policy enforcement, observability, and regression testing |
| [LLM Inference Engine](https://github.com/swapyface/llm-inference-engine) | Decoder-only inference, KV caching, continuous batching, memory management, and model serving |
| [Agent Execution Runtime](https://github.com/swapyface/agent-execution-runtime) | Durable execution, DAG orchestration, approvals, context budgets, tracing, replay, backpressure, and authenticated HTTP serving |
| [Distributed LLM Training](https://github.com/swapyface/distributed-llm-training) | Single-node CPU PyTorch training, data, full-shard and tensor parallelism, mixed precision, and checkpoint recovery |
| [LLM Post-Training & Alignment](https://github.com/swapyface/llm-post-training-alignment) | Synthetic SFT, LoRA, reward modeling, DPO, PPO, GRPO, and evaluation |


## Selected Engineering Benchmarks

- **Agent Reliability:** Improved task completion from 50.94% to 92.45% through bounded recovery in a synthetic scripted-policy benchmark.
- **Inference Optimization:** Demonstrated an 8.39× median speedup using KV caching in a controlled CPU inference experiment.
- **Continuous Batching:** Achieved 1.54× throughput relative to serial execution in a synthetic scheduling benchmark.
- **Durable Runtime:** Observed no duplicate effects across 40 subprocess crash cases in a controlled recovery benchmark.
- **Distributed Training:** Demonstrated a 50% reduction in persistent tensor payload, with a measured throughput trade-off in a CPU benchmark.
- **Post-Training:** Reduced synthetic SFT negative log-likelihood from 7.6005 to 2.7159; strict exact-match evaluation remained zero across evaluated policies.

**Core Architecture & Focus Areas**

• Multi-Agent Orchestration & Context Engineering: Designing durable DAG workflows, bounded context assembly, scoped memory, and human-in-the-loop approvals for regulated enterprises.
• Model Context Protocol (MCP) & Deterministic Tooling: Building authenticated, schema-validated MCP servers that pair LLM planning with deterministic pricing, calculation, and database execution.
• Hybrid Graph-Vector Retrieval: Fusing dense semantic search with knowledge-graph relationships via Reciprocal Rank Fusion (RRF) for high-recall, multi-hop reasoning.
• Eval-Driven Reliability & Token Economics: Establishing golden-dataset evaluation harnesses, fault-injection suites, drift monitoring, prompt caching, and semantic model routing to meet strict Model Risk Management (MRM) standards.

**Technical Expertise**

• Agentic & Eval Systems: Model Context Protocol (MCP), FastMCP, LangGraph, Harness Engineering, Fault Injection, Deterministic Replay, OTLP Observability, Ragas, TruLens
• LLM Infrastructure & Training: PyTorch, KV/Prefix Caching, Continuous Batching, FSDP / Tensor Parallelism, SFT, LoRA / QLoRA, DPO, PPO, GRPO
• Retrieval & Serving: Hybrid RAG (Vector + Graph), RRF, Neo4j, Azure AI Search, Pinecone, FastAPI, Docker, Kubernetes, AWS, Azure, Spark, Kafka

**Engineering Principles**

• Measure before optimizing.
• Design for failure, idempotency, and bounded recovery.
• Make benchmarks reproducible and retain negative outcomes.
• Enforce authorization and schema validation at system boundaries.
