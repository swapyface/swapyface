# Swapnil Mahure — Staff Applied AI Architect

Staff Applied AI Architect with 13+ years of experience designing production machine learning, hybrid retrieval, and multi-agent systems across regulated financial services, insurance, and education.
Focused on bridging frontier foundation models and enterprise reliability specializing in Model Context Protocol (MCP) standardization, context engineering, deterministic tool execution, and eval-driven model governance.

**Core Architecture & Focus Areas**

• Multi-Agent Orchestration & Context Engineering: Designing multi-step agentic workflows, unified context layers, and human-in-the-loop governance for high-stakes enterprise operations.
• Model Context Protocol (MCP) & Deterministic Tooling: Building authenticated, schema-validated MCP servers that pair LLM planning with deterministic pricing, calculation, and database execution to eliminate numerical hallucinations.
• Hybrid Graph-Vector Retrieval: Fusing dense semantic embeddings with knowledge-graph relationships via Reciprocal Rank Fusion (RRF) for high-recall, multi-hop reasoning.
• Eval-Driven Reliability & Token Economics: Establishing golden-dataset evaluation harnesses, continuous drift monitoring, prompt caching, and semantic model routing to meet strict Model Risk Management (MRM) standards while optimizing p95 latency and inference spend.

Featured Open-Source & Technical Work

• LoRA & QLoRA Fine-Tuning Guide & Model: Parameter-efficient fine-tuning implementation and technical walkthrough for memory-constrained domain adaptation.
• Multi-Agent Research & Synthesis Architecture: Stateful multi-agent workflow orchestrating iterative research, structured synthesis, and automated quality checks.

Connect

• **LinkedIn:** https:\\www.linkedin.com/in/swapyface
• Hugging Face: https:\\www.huggingface.co/Swapy17
• Email: swapnil.e.mahure@gmail.com
## AI Systems Engineering Portfolio

Five independently runnable reference implementations spanning the AI engineering lifecycle.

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

## Areas of Focus

- **Agentic AI Systems:** Agent orchestration, harness engineering, context engineering, memory, and tool integration.
- **AI Reliability & Safety:** Evaluation frameworks, fault tolerance, guardrails, authorization, and observability.
- **LLM Infrastructure:** Inference optimization, request scheduling, caching, model serving, and distributed systems.
- **Applied Machine Learning:** Deep learning, NLP, information retrieval, and time-series modeling.
- **Enterprise AI Architecture:** Scalable AI platforms, reusable infrastructure, governance, and production integration.

## Selected Engineering Results

- **Agent Reliability:** Improved task completion from 50.94% to 92.45% through bounded recovery in a synthetic scripted-policy benchmark.
- **Inference Optimization:** Demonstrated an 8.39× median speedup using KV caching in a controlled CPU inference experiment.
- **Continuous Batching:** Achieved 1.54× throughput relative to serial execution in a synthetic scheduling benchmark.
- **Durable Runtime:** Observed no duplicate effects across 40 subprocess crash cases in a controlled recovery benchmark.
- **Distributed Training:** Demonstrated a 50% reduction in persistent tensor payload, with a measured throughput trade-off in a CPU benchmark.
- **Post-Training:** Reduced synthetic SFT negative log-likelihood from 7.6005 to 2.7159; strict exact-match evaluation remained zero across evaluated policies.

Experimental protocols, implementation details, benchmark charts, demonstrations, and limitations are documented in the respective repositories.

## Technical Expertise

**Languages:** Python, SQL, Scala

**Machine Learning:** PyTorch, TensorFlow, Scikit-learn, Hugging Face, LightGBM

**Generative AI:** LLMs, Agentic AI, MCP, RAG, LangChain, LLM Evaluation

**Infrastructure:** AWS, Azure, Docker, Kubernetes, CI/CD, MLOps

## Current Interests

- Reliable autonomous AI systems
- Efficient LLM inference and distributed training
- Evaluation methodologies for stateful agents
- AI security and runtime policy enforcement
- Production-grade AI infrastructure

## Engineering Principles

- Measure before optimizing.
- Design for failure and recovery.
- Make experiments reproducible.
- Enforce security at system boundaries.
- Document architectural decisions and trade-offs.
