<!-- ![AI_Eval_Pro](assets/social-preview.png) -->

![Showcase](https://img.shields.io/badge/type-showcase-purple?style=flat-square)
![Python](https://img.shields.io/badge/python-3.12+-blue?style=flat-square)
![Tests](https://img.shields.io/badge/tests-799%20passing-brightgreen?style=flat-square)
![Coverage](https://img.shields.io/badge/coverage-72%25-yellow?style=flat-square)
![License](https://img.shields.io/badge/license-proprietary-red?style=flat-square)

# AI_Eval_Pro

**Commercial LLM evaluation service** that benchmarks local and cloud models across text generation, embedding, and vision/OCR capabilities — delivering hardware-aware recommendations grounded in real deployment performance on Apple Silicon.

AI_Eval_Pro operates as a shared evaluation service across a 15-project portfolio. Portfolio projects submit evaluation requests via YAML configuration files, and the system returns scored recommendations with hardware context, acceptance criteria results, and exportable model catalogs. Every evaluation result embeds a complete hardware profile, making cross-machine comparison a first-class feature.

> **Note:** This is a showcase repository — documentation and architecture only. Source code is proprietary. See [AI_Eval](https://github.com/TJ-Neary/AI_Eval) for the open-source evaluation framework this project extends.

---

## Architecture Highlights

### Multi-Capability Evaluation Pipeline

Text generation, embedding, and vision/OCR are fundamentally different LLM capabilities with different metrics, provider interfaces, and scoring approaches. Rather than forcing everything through a single pipeline, AI_Eval_Pro uses a **capability dispatcher** that classifies each evaluation request and routes it to a dedicated runner with purpose-built providers and scorers.

### 18 Domain-Specific Scorers

Generic evaluation metrics miss domain nuance. AI_Eval_Pro implements 18 specialized scorers across 6 evaluation domains — from medical evidence extraction and regulatory citation accuracy to embedding recall metrics and OCR character error rates. Each scorer follows a protocol-based architecture with lazy registration, allowing new scorers to be added without modifying existing code.

### Hardware-Grounded Results

Published benchmarks produce numbers without deployment context. The same model on an M4 Max versus an RTX 4090 produces different throughput, latency, and memory characteristics. AI_Eval_Pro embeds a complete hardware profile in every evaluation result, ensuring recommendations are actionable for the target machine.

---

## Features

| Feature | Technical Implementation | Business Value |
|---------|------------------------|----------------|
| **Capability Dispatcher** | Request classification routing to text, embedding, or vision/OCR evaluation runners | Single entry point evaluates any LLM capability type without manual pipeline selection |
| **18 Domain Scorers** | Protocol-based scorer architecture across 6 domains (schema, content quality, medical/regulatory, code generation, embedding, vision/OCR, text formatting) | Domain-expert evaluation quality without manual scoring rubrics |
| **Model Advisory Pipeline** | Three-stage pipeline: model release monitoring → candidate evaluation → board notification | Automatic detection and evaluation of new model releases relevant to portfolio projects |
| **Multi-Project Orchestration** | SQLite-backed request queue with priority ordering, request deduplication, cost tracking, and storage management | Eliminates redundant evaluations across 15 projects; tracks API spend per project |
| **Optimization Benchmarking** | Parameter sweep engine testing flash attention, KV cache quantization, and batch size tuning | Data-driven Ollama server configuration — flash attention delivered +13.4% throughput on M4 Max |
| **Hardware-Aware Profiling** | Automatic detection of Apple Silicon, NVIDIA, AMD, and CPU configurations with memory/compute assessment | Recommendations tied to actual deployment hardware, not abstract benchmark scores |
| **Cross-Project Export** | Marker-based partial file updates to shared model catalogs and decision matrices | Updates shared reference files without overwriting manual annotations from other tools |
| **Three Scoring Methodologies** | pass@k (sandboxed code execution), LLM-as-Judge (bias-mitigated), DeepEval RAGAS (retrieval quality) | Rigorous, multi-dimensional model assessment matching published evaluation research |
| **Declarative Evaluation Configs** | YAML request specifications with acceptance criteria, candidate models, and scenario definitions | Reproducible, version-controlled evaluations portable across projects and machines |
| **Bias-Mitigated Judging** | Position shuffling, multi-evaluation consensus, no self-evaluation policy | LLM-as-Judge scores resistant to known position and self-preference biases |

---

## Evaluation Pipeline

```
YAML Request → Capability Dispatcher → Runner (Text / Embedding / Vision-OCR)
                                          ↓
                                    Provider Layer (Ollama, Google Gemini, Sentence-Transformers, OCR Engines)
                                          ↓
                                    Domain Scorers (18 across 6 domains)
                                          ↓
                                    Acceptance Evaluation (pass/fail per criterion)
                                          ↓
                                    Model Recommendation (Adopt / Consider / Keep API)
                                          ↓
                                    Report Generation → Catalog Export → Board Notification
```

---

## Key Results

Processed **12 evaluation requests** across the portfolio, covering:

- **Text generation**: Resume writing, claims analysis, conversational AI, code generation, structured output
- **Embedding**: Semantic search recall and latency for RAG pipelines
- **Vision/OCR**: Document text extraction accuracy and layout preservation
- **Text formatting**: Voice-to-text cleanup with content preservation

**Selected findings:**
- No single local model passes all acceptance criteria for complex domain tasks — cloud APIs remain necessary for production quality
- **mxbai-embed-large** achieved perfect MRR@5 (1.0) with 19.5ms latency — effectively production-ready for local semantic search
- Flash attention is the highest-impact single optimization on M4 Max: +13.4% throughput for 32B models, +8.8% for 7B
- Content preservation is the primary blocker for local text formatting — models paraphrase instead of reformatting (0.48–0.84 vs 0.95 threshold)

---

## Supported Providers

| Provider | Type | Capability | Status |
|----------|------|-----------|--------|
| Ollama | Local | Text Generation | Complete |
| Ollama | Local | Embedding | Complete |
| Ollama | Local | Vision | Complete |
| Google Gemini | Cloud API | Text Generation | Complete |
| Sentence-Transformers | Local | Embedding | Complete |
| Tesseract | Local | OCR | Complete |
| Surya | Local | OCR | Complete |
| PaddleOCR | Local | OCR | Complete |
| HuggingFace Vision | Local | OCR | Complete |
| Anthropic Claude | Cloud API | Text Generation | Planned |
| OpenAI GPT | Cloud API | Text Generation | Planned |

---

## Scoring Domains

| Domain | Scorers | Capability |
|--------|---------|-----------|
| **Schema / Structure** | Schema compliance, pipe format validation | Structured output evaluation |
| **Content Quality** | Metric preservation, format compliance | Output accuracy and formatting |
| **Medical / Regulatory** | VA citation accuracy, medical evidence extraction, regulatory criteria matching | Domain-specific compliance |
| **Code Generation** | Code compliance (syntax, execution, style) | Code quality assessment |
| **Embedding** | MRR@5 recall, embedding latency | Semantic search evaluation |
| **Vision / OCR** | Character accuracy, CER, structure preservation, table preservation, redaction detection | Document extraction quality |
| **Text Formatting** | Content preservation, filler word removal, format compliance | Voice-to-text cleanup |

---

## Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Runtime | Python 3.12+ | Core language with full type annotations |
| Local LLM | Ollama | Text generation, embedding, and vision inference |
| Cloud LLM | Google Gemini (google-genai) | Cloud API model evaluation |
| Embeddings | Sentence-Transformers | Local embedding alternative |
| OCR | Tesseract, Surya, PaddleOCR, HuggingFace Vision | Text extraction from images |
| RAG Evaluation | DeepEval | RAGAS metrics (relevancy, faithfulness, precision) |
| State Management | SQLite | Request queue, cost tracking, evaluation state |
| Configuration | YAML + python-dotenv | Evaluation configs and environment variables |
| Reporting | Jinja2 | Markdown and JSON report generation |
| Hardware Detection | psutil, platform | Cross-platform hardware profiling |
| Testing | pytest, pytest-asyncio, mutmut | TDD with mutation testing |
| Code Quality | black, ruff, mypy, isort, bandit | Formatting, linting, type checking, security |

---

## System Design

See **[ARCHITECTURE.md](ARCHITECTURE.md)** for the complete system design including:
- C4 System Context and Container diagrams (Mermaid)
- 10 key design decisions with rationale and alternatives considered
- Evaluation and advisory pipeline data flows
- Security posture documentation

---

## Relationship to AI_Eval

[AI_Eval](https://github.com/TJ-Neary/AI_Eval) is the open-source LLM evaluation framework (MIT License, 203 tests). AI_Eval_Pro extends it with commercial capabilities:

| Capability | AI_Eval (Open Source) | AI_Eval_Pro (Commercial) |
|-----------|----------------------|--------------------------|
| Text generation evaluation | Yes | Yes |
| Embedding evaluation | — | Yes (dedicated pipeline) |
| Vision/OCR evaluation | — | Yes (4 OCR engines) |
| Domain-specific scorers | — | 18 scorers, 6 domains |
| Model advisory pipeline | — | Monitor → Evaluate → Notify |
| Multi-project orchestration | — | Queue, dedup, cost, storage |
| Optimization benchmarking | — | Flash attention, KV cache, batch size |
| Cross-project export | — | Marker-based catalog updates |

---

Copyright 2026 TJ Neary. All Rights Reserved.
