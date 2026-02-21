# Architecture

> **Purpose:** System design documentation for AI_Eval_Pro using C4 model diagrams.
> Demonstrates architectural depth, design decision rationale, and engineering approach.

---

## Design Philosophy

**Multi-Capability Evaluation.** Text generation, embedding, and vision/OCR are fundamentally different LLM capabilities with different metrics, provider interfaces, and scoring approaches. Rather than forcing all evaluation through a single text-generation pipeline, AI_Eval_Pro uses separate provider abstractions, runners, and scorers for each capability type, unified by a dispatcher that routes requests to the correct pipeline.

**Hardware-Grounded Results.** Published benchmarks produce numbers without context. The same model on an M4 Max versus an RTX 4090 versus a MacBook Air produces different throughput, latency, and memory characteristics. AI_Eval_Pro embeds a complete hardware profile in every evaluation result, making cross-machine comparison a first-class feature and ensuring recommendations are actionable for the deployment target.

**Cross-Project Service Architecture.** AI_Eval_Pro operates as a shared evaluation service for the portfolio, not a standalone tool. Projects submit evaluation requests via YAML configs, results are communicated through a centralized message board, and model catalogs are exported to shared reference files. This eliminates redundant evaluation infrastructure and ensures all projects benefit from the same rigorously tested recommendations.

---

## System Context (C4 Level 1)

```mermaid
graph TB
    subgraph Portfolio["Portfolio Projects"]
        RP["ResumePRO<br/><i>Resume generation</i>"]
        VA["VA Assistant<br/><i>Claims analysis</i>"]
        KN["Kendra<br/><i>Personal AI assistant</i>"]
        TT["TommyTalker Pro<br/><i>Voice-to-text processing</i>"]
    end

    AEP["<b>AI_Eval_Pro</b><br/>LLM Evaluation Service<br/><i>Processes evaluation requests,<br/>benchmarks models, delivers<br/>hardware-aware recommendations</i>"]

    OL["Ollama<br/><i>Local LLM inference<br/>(text, embedding, vision)</i>"]
    GG["Google Gemini API<br/><i>Cloud LLM inference</i>"]
    OCR["OCR Engines<br/><i>Tesseract, Surya,<br/>PaddleOCR, HuggingFace</i>"]
    HQ["Shared Evaluations<br/><i>Model catalogs,<br/>decision matrix,<br/>hardware profiles</i>"]
    BD["Message Board<br/><i>Cross-project<br/>communication</i>"]

    Portfolio -->|"YAML evaluation<br/>requests"| AEP
    AEP -->|"Model recommendations<br/>[EVAL COMPLETE]"| BD
    BD -->|"Notifications"| Portfolio
    AEP -->|"Generate / Embed /<br/>Extract text"| OL
    AEP -->|"Generate / Chat"| GG
    AEP -->|"Extract text<br/>from images"| OCR
    AEP -->|"Export catalogs<br/>(marker-based)"| HQ
    AEP -->|"[MODEL ADVISORY]<br/>new model alerts"| BD
```

---

## Container Architecture (C4 Level 2)

```mermaid
graph TB
    CLI["<b>CLI Interface</b><br/>Commands: run, evaluate,<br/>quick-test, compare,<br/>hardware, list-models"]

    subgraph Orchestration["Orchestration Layer"]
        RQ["<b>Request Queue</b><br/><i>SQLite persistence</i><br/>Priority ordering"]
        DD["<b>Deduplicator</b><br/><i>Overlap detection</i>"]
        CT["<b>Cost Tracker</b><br/><i>Per-provider pricing</i>"]
        SM["<b>Storage Manager</b><br/><i>Disk budget tracking</i>"]
    end

    DISP["<b>Capability Dispatcher</b><br/>Routes by capability type"]

    subgraph Runners["Evaluation Runners"]
        TR["<b>Text Runner</b><br/><i>Text generation,<br/>structured output,<br/>code generation</i>"]
        ER["<b>Embedding Runner</b><br/><i>Dense vectors,<br/>semantic recall,<br/>latency scoring</i>"]
        VR["<b>Vision/OCR Runner</b><br/><i>Image-to-text,<br/>layout preservation,<br/>character accuracy</i>"]
    end

    subgraph Scoring["Scoring Engine"]
        PK["<b>pass@k</b><br/><i>Code execution<br/>in sandbox</i>"]
        LJ["<b>LLM-as-Judge</b><br/><i>Bias-mitigated<br/>quality assessment</i>"]
        RM["<b>RAG Metrics</b><br/><i>DeepEval RAGAS<br/>integration</i>"]
        DS["<b>Domain Scorers</b><br/><i>18 registered across<br/>6 evaluation domains</i>"]
    end

    subgraph Providers["Provider Layer"]
        OT["Ollama Text"]
        OE["Ollama Embedding"]
        OV["Ollama Vision"]
        GP["Google Gemini"]
        ST["Sentence-Transformers"]
        TE["Tesseract"]
        SU["Surya"]
        PO["PaddleOCR"]
        HF["HuggingFace Vision"]
    end

    subgraph Advisory["Advisory Pipeline"]
        MN["<b>Monitor</b><br/><i>New model detection,<br/>size classification</i>"]
        AE["<b>Evaluator</b><br/><i>Candidate selection,<br/>score comparison</i>"]
        BN["<b>Notifier</b><br/><i>Board posting</i>"]
    end

    subgraph Support["Support Systems"]
        PR["<b>Profiling</b><br/><i>Hardware detection</i><br/>Apple Si, NVIDIA,<br/>AMD, CPU"]
        RP["<b>Reporting</b><br/><i>Jinja2 templates</i><br/>Markdown + JSON"]
        EX["<b>Export</b><br/><i>Marker-based updates</i><br/>Model catalogs,<br/>decision matrices"]
        OP["<b>Optimization</b><br/><i>Hardware tuning</i><br/>Flash attention,<br/>KV cache, batch size"]
    end

    DB[("SQLite<br/>State DB")]

    CLI --> DISP
    CLI --> Orchestration
    CLI --> OP
    RQ --> DB
    CT --> DB
    DISP --> TR
    DISP --> ER
    DISP --> VR
    TR --> Scoring
    TR --> OT
    TR --> GP
    ER --> OE
    ER --> ST
    VR --> OV
    VR --> TE
    VR --> SU
    VR --> PO
    VR --> HF
    Runners --> PR
    Runners --> RP
    RP --> EX
    MN --> AE
    AE --> Runners
    AE --> BN
```

---

## Key Design Decisions

| # | Decision | Choice | Rationale | Alternatives Considered |
|---|----------|--------|-----------|------------------------|
| 1 | Provider abstraction pattern | Separate abstract base class + factory per capability type | Text, embedding, vision, and OCR have fundamentally different interfaces. A single abstract class would require method stubs and type-checking workarounds. | Single polymorphic provider class; capability-based mixin pattern |
| 2 | Capability dispatching | Dispatcher routes to dedicated runners based on capability type | Each capability requires different metrics, scoring, and report formats. Monolithic runner would accumulate unrelated logic. | Single runner with capability switches; plugin-based runner loading |
| 3 | Evaluation configuration | Declarative YAML request configs | Reproducibility, version control, and cross-project portability. Evaluation requests are data, not code. | Python API, CLI argument-driven, JSON configs |
| 4 | Domain scorer architecture | Protocol-based with lazy registration | Avoids coupling between scorer modules and evaluation runner. New scorers are added without modifying existing code. | Abstract base class with explicit registration; decorator-based discovery |
| 5 | Catalog export mechanism | Marker-based partial file updates | Updates model catalogs in shared reference files without overwriting manual annotations. Safe for concurrent edits by other tools. | Full file replacement; append-only log; database-backed catalog |
| 6 | Orchestration state storage | SQLite | ACID transactions for queue operations, no external dependencies, good enough for single-machine workloads. | File-based JSON; Redis; PostgreSQL |
| 7 | LLM-as-Judge bias mitigation | Position shuffling + multi-eval consensus + no self-evaluation | Position bias is well-documented in LLM evaluation literature. Multi-eval consensus reduces noise. Self-evaluation prohibition prevents inflated scores. | Single evaluation; random seed only; reference-free scoring |
| 8 | Advisory pipeline separation | Monitor → Evaluator → Notifier (pipeline pattern) | Each stage has independent concerns (detection, evaluation, communication). Stages can run independently or be composed. | Monolithic advisory service; event-driven reactive pattern |
| 9 | Hardware-embedded results | Every evaluation report includes a complete hardware profile | Enables cross-machine comparison. Without hardware context, throughput numbers are meaningless. | Separate hardware reference table; normalized-only scores |
| 10 | Security defense-in-depth | Multiple targeted security utilities | Code execution, filesystem operations, and LLM interactions each present distinct threat surfaces. Targeted utilities are more effective than a single general-purpose security layer. | Single security middleware; no security (trust local execution) |

---

## Data Flow: Evaluation Pipeline

```mermaid
flowchart LR
    A["YAML Request Config<br/><i>Task, candidates,<br/>acceptance criteria</i>"] --> B["Dispatcher<br/><i>Classify capability</i>"]

    B -->|text-generation| C["Text Runner"]
    B -->|embedding| D["Embedding Runner"]
    B -->|vision-ocr| E["Vision/OCR Runner"]

    C --> F["Provider.generate()"]
    D --> G["Provider.embed()"]
    E --> H["Provider.extract_text()"]

    F --> I["Domain Scorers<br/><i>Score each response<br/>against criteria</i>"]
    G --> J["Embedding Metrics<br/><i>MRR@k, latency</i>"]
    H --> K["Vision Metrics<br/><i>Char accuracy, CER,<br/>structure preservation</i>"]

    I --> L["Acceptance Evaluation<br/><i>Pass/fail per criterion</i>"]
    J --> L
    K --> L

    L --> M["Model Recommendation<br/><i>Adopt / Consider / Keep API</i>"]
    M --> N["Report Generation<br/><i>Markdown + JSON</i>"]
    N --> O["Export to Catalogs"]
    N --> P["Board Notification<br/><i>[EVAL COMPLETE]</i>"]
```

---

## Data Flow: Advisory Pipeline

```mermaid
flowchart LR
    A["Model Monitor<br/><i>Poll for new<br/>model releases</i>"] --> B["Classify Model<br/><i>Size class, family,<br/>relevant projects</i>"]

    B --> C["Advisory Evaluator<br/><i>Select candidates<br/>by priority</i>"]

    C --> D["Run Targeted Evaluation<br/><i>Compare against current<br/>recommendations</i>"]

    D --> E{"Score Comparison"}

    E -->|"Higher scores"| F["Upgrade<br/><i>New model recommended</i>"]
    E -->|"Similar scores"| G["Sidegrade<br/><i>Alternative option noted</i>"]
    E -->|"Lower scores"| H["Downgrade<br/><i>Current model retained</i>"]

    F --> I["Board Notifier<br/><i>Post [MODEL ADVISORY]</i>"]
    G --> I
```

---

## Security Posture

| Threat Surface | Protection | Approach |
|---------------|-----------|----------|
| Code execution (pass@k) | Sandboxed subprocess | Timeout enforcement, restricted imports, validation before execution |
| Filesystem access | Write boundary enforcement | Default-deny with exception-based overrides, symlink resolution |
| LLM prompt manipulation | Prompt injection detection | Pattern matching rules, magic byte verification, threat severity classification |
| API credentials | Environment isolation | `.env` + dotenv loading, pre-commit secret scanning, template pattern |
| Data integrity | Sanitization policy | No PII, no hardcoded paths in tracked files. Synthetic test fixtures only. |
| Cross-project communication | Marker-based updates | Content markers prevent overwriting manual annotations in shared files |

---

## Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Runtime** | Python 3.12+ | Core language with type hints |
| **Local LLM** | Ollama | Text generation, embedding, vision inference |
| **Cloud LLM** | Google Gemini (google-genai) | Cloud API model evaluation |
| **Embeddings** | Sentence-Transformers | Alternative local embedding provider |
| **OCR** | Tesseract, Surya, PaddleOCR, HuggingFace Vision | Text extraction from images |
| **RAG Evaluation** | DeepEval | RAGAS metrics (relevancy, faithfulness, precision) |
| **State Management** | SQLite | Request queue, cost tracking, evaluation state |
| **Configuration** | YAML + python-dotenv | Evaluation configs and environment variables |
| **Reporting** | Jinja2 | Markdown and JSON report generation |
| **CLI** | argparse | Command-line interface |
| **Testing** | pytest, pytest-asyncio, mutmut | TDD with mutation testing |
| **Code Quality** | black, ruff, mypy, isort | Formatting, linting, type checking, import sorting |
| **Security** | bandit, pip-audit | Static analysis and dependency auditing |
| **Hardware Detection** | psutil, platform | Cross-platform hardware profiling |

---

## Component Interaction: Full Evaluation Lifecycle

```mermaid
sequenceDiagram
    participant P as Portfolio Project
    participant Q as Request Queue
    participant D as Dispatcher
    participant R as Runner
    participant Pr as Provider
    participant S as Scorers
    participant Rp as Reporter
    participant Ex as Export
    participant B as Message Board

    P->>Q: Submit YAML request
    Q->>Q: Deduplicate, prioritize
    Q->>D: Next request
    D->>D: Classify capability type
    D->>R: Route to correct runner

    loop For each candidate model
        R->>Pr: Generate / Embed / Extract
        Pr-->>R: Response + metrics
        R->>S: Score response
        S-->>R: Score result (score, pass/fail)
    end

    R->>R: Evaluate acceptance criteria
    R->>R: Select recommendation
    R->>Rp: Generate report
    Rp->>Ex: Export to catalogs
    Ex->>B: Post [EVAL COMPLETE]
    B-->>P: Notification
```

---

Copyright 2026 TJ Neary. All Rights Reserved.
