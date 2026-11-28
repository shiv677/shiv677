# 👋 Hi, I'm Shivansh Dimri

🚀 **Associate AI Engineer & Systems Architect** @ **[InfoBay AI](https://infobay.ai)**  
🎯 Fine-tuning open-source LLMs (Qwen2.5-Coder LoRA), architecting high-throughput Python systems, and distributed multi-agent evaluation frameworks  
🤗 **Hugging Face**: [shivanshDIMRI](https://huggingface.co/shivanshDIMRI) &nbsp;|&nbsp; 🌐 **Live Portfolio**: [shivanshdimri.in](https://shivanshdimri.in) &nbsp;|&nbsp; 📍 Kanpur, India

[![Hugging Face Model](https://img.shields.io/badge/Hugging_Face-shivanshDIMRI%2Fcode--security--auditor--qwen-FFD21E.svg?logo=huggingface&logoColor=white)](https://huggingface.co/shivanshDIMRI/code-security-auditor-qwen)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shiv677/code-security-auditor/blob/main/demo.ipynb)
[![Security Audit CI](https://github.com/shiv677/code-security-auditor/actions/workflows/security-audit.yml/badge.svg)](https://github.com/shiv677/code-security-auditor/actions)
[![Python 3.12](https://img.shields.io/badge/Python-3.12%20Production-3776ab.svg?style=flat&logo=python&logoColor=white)](https://python.org)
[![NVIDIA CUDA](https://img.shields.io/badge/NVIDIA-RTX_5070_bfloat16-76B900.svg?logo=nvidia&logoColor=white)](https://huggingface.co/shivanshDIMRI/code-security-auditor-qwen)
[![Organization](https://img.shields.io/badge/Organization-InfoBay%20AI-blueviolet.svg?style=flat)](https://infobay.ai)

---

## 🔥 Flagship AI Model & Open-Weights Release

### 🛡️ [Code Security Auditor (Qwen2.5-Coder-1.5B LoRA)](https://github.com/shiv677/code-security-auditor)
[![Hugging Face](https://img.shields.io/badge/🤗_Model_Hub-Live_v2_Weights-FFD21E.svg)](https://huggingface.co/shivanshDIMRI/code-security-auditor-qwen)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shiv677/code-security-auditor/blob/main/demo.ipynb)

- **What it is**: Autonomous vulnerability research and patch synthesis engine fine-tuned on Alibaba Cloud's `Qwen2.5-Coder-1.5B-Instruct` using LoRA ($r=16, \alpha=32$) on an NVIDIA GeForce RTX 5070 (Blackwell `sm_120`, PyTorch 2.11+cu128).
- **Dataset & Scale**: 4,568 curated 3-turn ChatML CVE/CWE training traces + 240 evaluation holdouts across 10 languages (**Rust**, **Java**, **Ruby**, **PHP**, **Python**, **C/C++**, **Go**, **Solidity**).
- **Convergence**: Training loss converged smoothly from `1.787` to **`0.03935`** in native `bfloat16`.
- **Ecosystem**: Includes automated CLI scanner (`scripts/audit.py`), [GitHub Actions PR Security Bot](https://github.com/shiv677/code-security-auditor/blob/main/.github/workflows/security-audit.yml), pre-commit hooks, and 1-click Google Colab demo.

---

## 🏢 Organization & Current Focus

- 🤖 **[InfoBay AI](https://infobay.ai)** – Architecting autonomous multi-agent evaluation frameworks, distributed inference schedulers, and high-throughput training infrastructure.
- ⚡ **Core Philosophy**: Zero data-loss crash resilience, deterministic data verification, and strict memory bounds.

---

## 🧠 Core Technical Stack

### Distributed Systems & Python Engineering
- **Languages & Concurrency**: Python 3.12, AsyncIO, `multiprocessing.Pool`, `ProcessPoolExecutor`, ThreadPools
- **Distributed Training & Inference**: DeepSpeed ZeRO-style sharded optimizers, Tensor & Pipeline Parallelism, Paged KV-Cache, Continuous Batching
- **Data Integrity & Storage**: SQLite Write-Ahead Logging (WAL), Atomic Journaling, Inverted & Subgraph Indices, LRU Cache
- **Data Validation & Schemas**: Pydantic v2, Strict Schema Sentinels, SimHash & MinHash Deduplication, NFKC Normalization
- **Testing & Quality Assurance**: Pytest (159 production unit tests passing), `pytest-asyncio`, synthetic adversarial fixtures, GitHub Actions CI/CD

### AI & Autonomous Agent Architecture
- **Multi-Agent Systems**: 3-Agent Consensus Debates, LangGraph DAG task decomposition, AST sandbox execution, Rubric scoring
- **VLM & Foundation Models**: ViT patch projection, Cross-Modal MLP alignment, Causal Decoders, Spatial IoU grounding
- **Evaluation & Security**: Automated LLM-as-a-Judge rubrics, secret canary leak detection, adversarial red-teaming probes, paired t-test statistical significance

---

## 🔬 Top 10 Frontier AI Engineering Repositories

All 10 flagship systems feature dedicated unit test suites, automated CI workflows, and multi-staged commit histories:

| Repository | Domain | Architectural Highlights | Status |
| :--- | :--- | :--- | :--- |
| **[code-security-auditor](https://github.com/shiv677/code-security-auditor)** | Applied LLM & Fine-Tuning | Qwen2.5-Coder LoRA (bfloat16 on RTX 5070), 4,500+ CVE/CWE traces across 10 languages, CI bot, Colab demo, live on Hugging Face | [![HF](https://img.shields.io/badge/🤗_HF-Live_v2-FFD21E.svg)](https://huggingface.co/shivanshDIMRI/code-security-auditor-qwen) [![CI](https://github.com/shiv677/code-security-auditor/actions/workflows/security-audit.yml/badge.svg)](https://github.com/shiv677/code-security-auditor/actions) |
| **[distributed-llm-training-infra](https://github.com/shiv677/distributed-llm-training-infra)** | Distributed Training | DeepSpeed ZeRO-style sharded optimizer states, Tensor/Pipeline Parallelism, gradient accumulation, and crash checkpoint recovery | [![CI](https://github.com/shiv677/distributed-llm-training-infra/actions/workflows/tests.yml/badge.svg)](https://github.com/shiv677/distributed-llm-training-infra) |
| **[multimodal-foundation-model](https://github.com/shiv677/multimodal-foundation-model)** | Multimodal AI | ViT patch projection, cross-modal MLP projection, causal transformer decoder, prefix-causal attention masking, and visual reasoning evaluation | [![CI](https://github.com/shiv677/multimodal-foundation-model/actions/workflows/tests.yml/badge.svg)](https://github.com/shiv677/multimodal-foundation-model) |
| **[autonomous-multi-agent-research](https://github.com/shiv677/autonomous-multi-agent-research)** | Autonomous Agents | LangGraph-style DAG task decomposition, AST tool sandbox, persistent working memory, conflict resolution referee, and self-verification | [![CI](https://github.com/shiv677/autonomous-multi-agent-research/actions/workflows/tests.yml/badge.svg)](https://github.com/shiv677/autonomous-multi-agent-research) |
| **[frontier-ai-eval-engine](https://github.com/shiv677/frontier-ai-eval-engine)** | AI Evaluation | Multi-model evaluation orchestrator, LLM-as-a-Judge rubrics, secret canary leak detection, benchmark contamination auditing, and paired t-tests | [![CI](https://github.com/shiv677/frontier-ai-eval-engine/actions/workflows/tests.yml/badge.svg)](https://github.com/shiv677/frontier-ai-eval-engine) |
| **[training-data-intelligence-platform](https://github.com/shiv677/training-data-intelligence-platform)** | Data Intelligence | High-throughput chunked stream pipeline, 64-bit SimHash, 64-permutation MinHash Jaccard deduplication, PII/toxicity filtering, and audit ledger | [![CI](https://github.com/shiv677/training-data-intelligence-platform/actions/workflows/tests.yml/badge.svg)](https://github.com/shiv677/training-data-intelligence-platform) |
| **[custom-inference-kernel-engine](https://github.com/shiv677/custom-inference-kernel-engine)** | Inference Optimization | Tiled online-softmax attention kernel, INT8 dynamic quantization, Paged KV-Cache block allocator, and continuous batching scheduler | [![CI](https://github.com/shiv677/custom-inference-kernel-engine/actions/workflows/tests.yml/badge.svg)](https://github.com/shiv677/custom-inference-kernel-engine) |
| **[autonomous-software-engineering-agent](https://github.com/shiv677/autonomous-software-engineering-agent)** | Software Agents | Full-repo AST symbol parser, issue-to-patch planner, AST code patcher, automated CI failure diagnostician, and zero-loss rollback | [![CI](https://github.com/shiv677/autonomous-software-engineering-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/shiv677/autonomous-software-engineering-agent) |
| **[enterprise-neuro-symbolic-kg](https://github.com/shiv677/enterprise-neuro-symbolic-kg)** | Knowledge Graphs | Relation extraction from unstructured text, dual-index adjacency graph, cycle-safe k-hop BFS, Horn-clause deduction, and hybrid RAG fusion | [![CI](https://github.com/shiv677/enterprise-neuro-symbolic-kg/actions/workflows/tests.yml/badge.svg)](https://github.com/shiv677/enterprise-neuro-symbolic-kg) |
| **[rl-autonomous-decision-system](https://github.com/shiv677/rl-autonomous-decision-system)** | Reinforcement Learning | Gym-compatible MDP environment, potential-based reward shaping, Generalized Advantage Estimation (GAE), and PPO clipped surrogate objective | [![CI](https://github.com/shiv677/rl-autonomous-decision-system/actions/workflows/tests.yml/badge.svg)](https://github.com/shiv677/rl-autonomous-decision-system) |
| **[mechanistic-interpretability-suite](https://github.com/shiv677/mechanistic-interpretability-suite)** | Interpretability | Residual stream activation caching, attention head pattern attribution, Sparse Autoencoder (SAE) decomposition, and causal activation patching | [![CI](https://github.com/shiv677/mechanistic-interpretability-suite/actions/workflows/tests.yml/badge.svg)](https://github.com/shiv677/mechanistic-interpretability-suite) |

---

## 🌐 Connect & Links

- 🌍 **Portfolio**: [https://shivanshdimri.in](https://shivanshdimri.in)
- 🏢 **Organization**: **[InfoBay AI](https://infobay.ai)**
- 💻 **GitHub**: [https://github.com/shiv677](https://github.com/shiv677)
- 💼 **LinkedIn**: [shivansh-dimri](https://www.linkedin.com/in/shivansh-dimri-27820b268)
- 📧 **Email**: [dimrishiv933@gmail.com](mailto:dimrishiv933@gmail.com)
- 📱 **WhatsApp**: [Chat on WhatsApp](https://wa.me/918957543247)
