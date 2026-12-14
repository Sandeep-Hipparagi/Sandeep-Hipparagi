<div align="center">

# Sandeep Hipparagi
### AI Builder · AI Researcher · Principal Systems Architect · Founder, BluePatterns AI
### Deterministic Agent Harnesses · Control Planes · Zero-Trust Security · Inference Routing · Production AI Workflows

<p align="center">
  <a href="https://sandeep-hipparagi.github.io/Sandeep-Hipparagi/"><img src="https://img.shields.io/badge/Interactive%20Portfolio-FF5500?style=for-the-badge&logo=githubpages&logoColor=white" alt="Interactive Portfolio" /></a>
  <a href="https://sandeep-hipparagi.github.io/"><img src="https://img.shields.io/badge/Technical%20Monographs-0D0D0D?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Technical Monographs" /></a>
  <a href="https://bluepatterns.ai/"><img src="https://img.shields.io/badge/BluePatterns%20AI-007ACC?style=for-the-badge&logo=google-chrome&logoColor=white" alt="BluePatterns AI" /></a>
  <a href="https://huggingface.co/Sandeep4235"><img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" /></a>
  <a href="https://linkedin.com/in/sandeep-hipparagi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://twitter.com/hipparagi_here"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X (Twitter)" /></a>
  <a href="https://sandeephipparagi.blogspot.com/"><img src="https://img.shields.io/badge/Blog-FF5722?style=for-the-badge&logo=blogger&logoColor=white" alt="Blog" /></a>
</p>

<a href="https://sandeep-hipparagi.github.io/Sandeep-Hipparagi/"><img src="assets/launch-preview.gif" alt="Sandeep Hipparagi — Production AI Launch Video Preview" width="720" /></a>

</div>

## Master Portfolio Launch Reel (`media-v2`)

https://github.com/Sandeep-Hipparagi/Sandeep-Hipparagi/releases/download/media-v2/brag.mp4

[![Master Portfolio Reel](assets/media/preview.webp)](https://github.com/Sandeep-Hipparagi/Sandeep-Hipparagi/releases/tag/media-v2)

---

> *"The real advantage in AI is not just the model. It is the architecture around it."*

I architect and ship **deterministic systems around probabilistic models**: context signal firewalls, zero-trust MCP policy enclaves, Tier 1–5 provenance verifiers, sub-millisecond 2D Pareto inference routers, recursive Propose–Probe–Compose agent harnesses, and biologically grounded RL environments — backed by automated test suites, strict typing, published packages, and CI-enforced reproducible benchmarks.

---

## Architecture & Ecosystem Map

The flagship repositories compose into a governed agentic stack spanning control planes, memory, recursive search, and biological RL simulation:

```mermaid
flowchart LR
    A["agent-snr\nSignal Firewall\n(SNR pruning, loop & drift breakers)"] --> C["context-guard\nState-Ledger Compression\n(OpenAI proxy + MCP server)"]
    C --> R["Inference-Pareto-Router\n2D Model Tier x Reasoning Effort\n(p99 0.181 ms deterministic routing)"]
    R --> G["aegis-core\nZero-Trust Policy Enclave\n(schema gate, WORM ledger, DPDP PII)"]
    G --> P["epistemic-guard\n(provenance-guard)\nTier 1-5 Claim Accountability"]
    G --> N["NexusGraph\nFalkorDB Graph Brain\n(tenant isolation, FastMCP traces)"]
    G --> SM["sentinel-mcp\nRegistry-Ready MCP Server\n(verify -> policy -> WORM -> graph)"]
    PX["perplexica\nVane + Harness2 Engine\n(Propose-Probe-Compose c1..c8)"] -.governed tool loop.-> G
    CG["cellgym\nBio-RL POMDP Virtual Lab\n(5-layer guardrails + CellGemma)"] -.OOD & budget gates.-> B
    A & C & R & G & P & N --> B["agent-benchmark-suite\nUnified Evaluator\n(SHA-256 workloads, CI drift <= 3%)"]
```

Every core infrastructure layer is continuously measured by [`agent-benchmark-suite`](https://github.com/Sandeep-Hipparagi/agent-benchmark-suite) against seeded, SHA-256-digested workloads with CI-enforced drift gates (`<= 3%`).

---

## Top Flagship Systems Matrix

| Repository | Domain | Key Engineering / Security Invariant | Verification & Live Surfaces |
| :--- | :--- | :--- | :--- |
| **[agent-snr](https://github.com/Sandeep-Hipparagi/agent-snr)** | Agentic Signal Firewall | SNR-scored context pruning; loop-entropy & goal-drift circuit breakers; skip-level DAG routing; zero-dep decision path | 108/108 tests · mypy strict · 163 fuzz probes, 0 crashes · CI green · [PyPI](https://pypi.org/project/agent-snr/) · [Monograph](https://sandeep-hipparagi.github.io/agent-snr/) · [Demo (`media-v2`)](https://github.com/Sandeep-Hipparagi/agent-snr/releases/tag/media-v2) |
| **[aegis-core](https://github.com/Sandeep-Hipparagi/aegis-core)** | Zero-Trust MCP Policy Enclave | Fail-closed schema validation; SHA-256 WORM audit ledger; HITL gates; DPDP/HIPAA PII sanitizer; TS + Python SDK | 73 TS + 15 Python tests · SEC-01…09 adversarial suite · CI green · [npm (`@aegiscore-ai/core`)](https://www.npmjs.com/package/@aegiscore-ai/core) · [PyPI (`aegiscore-ai`)](https://pypi.org/project/aegiscore-ai/) · [Monograph](https://sandeep-hipparagi.github.io/aegis-core/) · [Demo (`media-v2`)](https://github.com/Sandeep-Hipparagi/aegis-core/releases/tag/media-v2) |
| **[Inference-Pareto-Router](https://github.com/Sandeep-Hipparagi/Inference-Pareto-Router)** | LLM Inference Routing | 2D `(model-tier, reasoning-effort)` Pareto frontier; deterministic local calculation with zero network in decision path (p99 `0.181 ms`) | 48/48 tests · mypy `--strict` · 214 fuzz probes, 0 crashes · CI green · [PyPI (`pareto-router`)](https://pypi.org/project/pareto-router/) · [Monograph](https://sandeep-hipparagi.github.io/Inference-Pareto-Router/) · [Demo (`media-v2`)](https://github.com/Sandeep-Hipparagi/Inference-Pareto-Router/releases/tag/media-v2) |
| **[sentinel-mcp](https://github.com/Sandeep-Hipparagi/sentinel-mcp)** | Registry-Ready MCP Server | Official MCP Registry (`io.github.Sandeep-Hipparagi/sentinel-mcp`); Merkle-chained WORM audit; fail-closed policy gate; FalkorDB→SQLite fallback | 76/76 tests · 12/12 conformance · p95 `0.014 ms` · CI green · [PyPI (`sentinel-mcp-guard`)](https://pypi.org/project/sentinel-mcp-guard/) · [Monograph](https://sandeep-hipparagi.github.io/sentinel-mcp/) · [Demo (`media-v2`)](https://github.com/Sandeep-Hipparagi/sentinel-mcp/releases/tag/media-v2) |
| **[agent-benchmark-suite](https://github.com/Sandeep-Hipparagi/agent-benchmark-suite)** | Unified Agent Evaluator | SHA-256 workload digests; CI drift gate `<= 3%`; byte-stable leaderboards; native mode executes compiled `aegis-core` & Python flagship adapters | 85/85 tests · mypy strict · CI green · [PyPI](https://pypi.org/project/agent-benchmark-suite/) · [Monograph](https://sandeep-hipparagi.github.io/agent-benchmark-suite/) · [Demo (`media-v2`)](https://github.com/Sandeep-Hipparagi/agent-benchmark-suite/releases/tag/media-v2) |
| **[epistemic-guard](https://github.com/Sandeep-Hipparagi/epistemic-guard)** | Provenance Verification | Deterministic Tier 1–5 source accountability; zero-hallucination `DO_NOT_SHARE_UNCONFIRMED` invariant; MCP 1.x/2.x dual support | 89/89 tests · CI green · [PyPI (`provenance-guard`)](https://pypi.org/project/provenance-guard/) · [Monograph](https://sandeep-hipparagi.github.io/epistemic-guard/) · [Demo (`media-v2`)](https://github.com/Sandeep-Hipparagi/epistemic-guard/releases/tag/media-v2) |
| **[cellgym](https://github.com/Sandeep-Hipparagi/cellgym)** | Biologically Grounded RL Lab | Gymnasium POMDP virtual lab powered by `google/cellgemma-e4b` with 5 anti-reward-hacking layers (Hill kinetics, NB scRNA-seq noise, OOD & wet-lab budget guards) | 8 pytest suites · CI green · `3,509` HF GGUF downloads · [Live Lab (Vercel)](https://cellgym-gamma.vercel.app) · [HF Space](https://huggingface.co/spaces/Sandeep4235/cellgemma) · [GGUF Weights](https://huggingface.co/Sandeep4235/cellgemma-e4b-GGUF) |
| **[context-guard](https://github.com/Sandeep-Hipparagi/context-guard)** | Context Compression Proxy | Dual-layer context health guardrail; state-ledger compression; OpenAI-compatible proxy + MCP server; credential-free CORS | 41/41 tests · ruff clean · CI green · [PyPI (`context-guards`)](https://pypi.org/project/context-guards/) · [Monograph](https://sandeep-hipparagi.github.io/context-guard/) · [Demo (`media-v2`)](https://github.com/Sandeep-Hipparagi/context-guard/releases/tag/media-v2) |
| **[NexusGraph](https://github.com/Sandeep-Hipparagi/NexusGraph)** | Graph Memory & Incident AI | Tenant-isolated FalkorDB sparse-matrix GraphBLAS traversal (PageRank, shortest path); Cypher execution traces; FastMCP tooling | 38/38 tests incl. live-FalkorDB integration · CI green · [GHCR](https://github.com/users/Sandeep-Hipparagi/packages/container/package/nexusgraph) · [Monograph](https://sandeep-hipparagi.github.io/NexusGraph/) · [Demo (`media-v2`)](https://github.com/Sandeep-Hipparagi/NexusGraph/releases/tag/media-v2) |
| **[perplexica](https://github.com/Sandeep-Hipparagi/perplexica)** | Recursive Agent Search Engine | Merges Vane (Next.js 16, SearXNG, Playwright, RAG) with Google Research **Harness²** (`Propose–Probe–Compose`, `c1..c8`, `EXPERIENCE.md`) via JSON Schema → Pydantic v2 / TS contracts | Cross-runtime integration suite · `CI & Vercel CD` green · [Architecture Plan](https://github.com/Sandeep-Hipparagi/perplexica/blob/master/ARCHITECTURE_MERGE_PLAN.md) · [Workflow Diagrams](https://github.com/Sandeep-Hipparagi/perplexica/blob/master/vane-harness2-workflows.html) |

---

## Selected Engineering & Product Systems

Secondary engineering repositories spanning autonomous agent swarms, real-time voice AI, WebGL2 rendering, and vertical systems:

<details>
<summary><strong>Explore 14 Categorized Engineering & Product Repositories</strong></summary>

| Category | Repository | Focus & Verified Highlights | Links |
| :--- | :--- | :--- | :--- |
| **Agent Harnesses & Swarms** | **[Context-Intuition](https://github.com/Sandeep-Hipparagi/Context-Intuition)** | Local-first personal agent swarm (`VibeCore`): Temporal KG, edit-delta rule induction, Tier-2 HITL enclave, Chrome MV3 bridge (12 pytest modules, CI green) | [Repo](https://github.com/Sandeep-Hipparagi/Context-Intuition) |
| **Agent Harnesses & Swarms** | **[arc-agi-3-rsi](https://github.com/Sandeep-Hipparagi/arc-agi-3-rsi)** | Two-loop Recursive Self-Improvement harness for ARC-AGI-3 with pure-NumPy RLM REPL & non-regression evolutionary gate (16 passing tests) | [Repo](https://github.com/Sandeep-Hipparagi/arc-agi-3-rsi) |
| **Agent Harnesses & Swarms** | **[gemini-minecraft-agent-harness](https://github.com/Sandeep-Hipparagi/gemini-minecraft-agent-harness)** | Gemini 2.5 Flash/Pro multi-agent Mineflayer + `pi-coding-agent` harness with telemetry & A/B benchmarking | [Repo](https://github.com/Sandeep-Hipparagi/gemini-minecraft-agent-harness) · [GH npm](https://github.com/users/Sandeep-Hipparagi/packages/npm/package/gemini-minecraft-agent-harness) |
| **Agent Harnesses & Swarms** | **[aware-ai](https://github.com/Sandeep-Hipparagi/aware-ai)** | Local-first dual-plane FastAPI + Ollama + Redis inference gateway with MCP integration and E2E verification | [Repo](https://github.com/Sandeep-Hipparagi/aware-ai) |
| **Voice & Vertical AI** | **[SLNG-AI](https://github.com/Sandeep-Hipparagi/SLNG-AI)** | Sovereign Indic triage voice agent (`unmute` + SLNG `ap-south` gateway + Gemini 2.5 Flash) with fast-path context router (CI green) | [Repo](https://github.com/Sandeep-Hipparagi/SLNG-AI) |
| **Voice & Vertical AI** | **[Failproof-Agent](https://github.com/Sandeep-Hipparagi/Failproof-Agent)** | Fail-closed Sarvam + Gemini + Graphiti voice concierge with playback-verified booking enclave & SHA-256 WORM JSONL ledger | [Repo](https://github.com/Sandeep-Hipparagi/Failproof-Agent) |
| **Voice & Vertical AI** | **[cybersaarthi](https://github.com/Sandeep-Hipparagi/cybersaarthi)** | Voice-first cyber-fraud triage on Cloudflare Workers + D1 with Drizzle ORM & contract-verified API | [Repo](https://github.com/Sandeep-Hipparagi/cybersaarthi) · [Pages](https://sandeep-hipparagi.github.io/cybersaarthi/) · [Demo (`media-v2`)](https://github.com/Sandeep-Hipparagi/cybersaarthi/releases/tag/media-v2) |
| **Voice & Vertical AI** | **[Griffin-R](https://github.com/Sandeep-Hipparagi/Griffin-R)** | Real-time technical interviewer combining Tavus CVI Digital Human and LiveKit SFU with Pydantic state validation | [Repo](https://github.com/Sandeep-Hipparagi/Griffin-R) |
| **Monographs & Creative Tech** | **[Sandeep-Hipparagi.github.io](https://github.com/Sandeep-Hipparagi/Sandeep-Hipparagi.github.io)** | Astro technical monographs portal publishing 6 long-form field engineering post-mortems & architecture specs (CI green) | [Live Hub](https://sandeep-hipparagi.github.io/) |
| **Monographs & Creative Tech** | **[ascii-studio](https://github.com/Sandeep-Hipparagi/ascii-studio)** | 100% client-side WebGL2 & Web Worker ASCII Studio (`2048x2048` instanced glyph atlas, 100k+ cells, SSIM QA gates, CI green) | [Repo](https://github.com/Sandeep-Hipparagi/ascii-studio) · [Live App](https://ascii-studio-brown.vercel.app) |
| **Monographs & Creative Tech** | **[Skipper-UI](https://github.com/Sandeep-Hipparagi/Skipper-UI)** | 107 clean-room motion primitives (Next.js 15 + React 19 + Three.js/GSAP, 100% local digest-verified assets, CI green) | [Repo](https://github.com/Sandeep-Hipparagi/Skipper-UI) · [Pages](https://sandeep-hipparagi.github.io/Skipper-UI/) · [Demo (`media-v2`)](https://github.com/Sandeep-Hipparagi/Skipper-UI/releases/tag/media-v2) |
| **Systems & Domain Tools** | **[Autonomous-Chrome-Dino-Bot](https://github.com/Sandeep-Hipparagi/Autonomous-Chrome-Dino-Bot)** | Sub-ms Win32 GDI + OpenCV autonomous runner (>2,000 FPS) with asymptotic velocity physics & PyInstaller release (CI green) | [Repo](https://github.com/Sandeep-Hipparagi/Autonomous-Chrome-Dino-Bot) · [Pages](https://sandeep-hipparagi.github.io/Autonomous-Chrome-Dino-Bot/) |
| **Systems & Domain Tools** | **[ca_practice_tools](https://github.com/Sandeep-Hipparagi/ca_practice_tools)** | TallyPrime-grade retail POS, zero-mouse voucher entry & Indian GST compliance suite for ERPNext v15 (CI green, Python 3.10–3.12) | [Repo](https://github.com/Sandeep-Hipparagi/ca_practice_tools) |
| **Systems & Domain Tools** | **[Qwen3-4B-PromptCraft](https://github.com/Sandeep-Hipparagi/Qwen3-4B-PromptCraft)** | Zero-reasoning system prompt generation Qwen3-4B LoRA + `promptcraft/` CLI & tests | [Repo](https://github.com/Sandeep-Hipparagi/Qwen3-4B-PromptCraft) · [HF GGUF](https://huggingface.co/Sandeep4235/Qwen3-4B-PromptCraft-GGUF) |

</details>

---

## Published Packages

### PyPI (`pip install`)
```bash
pip install agent-snr context-guards pareto-router aegiscore-ai provenance-guard agent-benchmark-suite sentinel-mcp-guard
```

### npm (Public Registry & GitHub Packages)
```bash
# Public npmjs registry
npm install @aegiscore-ai/core@0.1.3 @aegiscore-ai/sdk@0.1.3

# GitHub Packages (@sandeep-hipparagi scope)
npm config set @sandeep-hipparagi:registry https://npm.pkg.github.com
npm install @sandeep-hipparagi/aegis-core@0.1.3
npm install @sandeep-hipparagi/aegis-sdk@0.1.3
npm install @sandeep-hipparagi/skipper-ui@1.0.1
npm install @sandeep-hipparagi/gemini-minecraft-agent-harness@0.1.0
```

### Docker (`ghcr.io` — Public Images)
```bash
docker pull ghcr.io/sandeep-hipparagi/aegis-core:latest
docker pull ghcr.io/sandeep-hipparagi/agent-benchmark-suite:latest
docker pull ghcr.io/sandeep-hipparagi/sentinel-mcp:latest
docker pull ghcr.io/sandeep-hipparagi/agent-snr:latest
docker pull ghcr.io/sandeep-hipparagi/context-guard:latest
docker pull ghcr.io/sandeep-hipparagi/provenance-guard:latest
docker pull ghcr.io/sandeep-hipparagi/pareto-router:latest
docker pull ghcr.io/sandeep-hipparagi/nexusgraph:latest
```

### Registry Inventory

| Package | Registry | Version | Repository / Scope |
| :--- | :--- | :--- | :--- |
| `agent-snr` | PyPI | `0.1.1` | L4/L5 Signal Firewall for AI agents |
| `context-guards` | PyPI | `0.1.0` | Dual-layer context health guardrail & compression proxy |
| `pareto-router` | PyPI | `0.1.2` | Sub-millisecond 2D LLM Pareto router |
| `aegiscore-ai` | PyPI | `0.1.3` | Python SDK for AegisCore zero-trust enclave |
| `provenance-guard` | PyPI | `0.2.2` | Deterministic Tier 1–5 provenance auditing engine (`epistemic-guard`) |
| `agent-benchmark-suite` | PyPI | `0.1.0` | Unified SHA-256-digested agentic benchmark harness |
| `sentinel-mcp-guard` | PyPI | `0.1.1` | Registry-ready MCP server with Merkle WORM audit (`sentinel-mcp`) |
| `@aegiscore-ai/core` | npmjs | `0.1.3` | Zero-trust policy enclave for MCP tool calls |
| `@aegiscore-ai/sdk` | npmjs | `0.1.3` | Lightweight client SDK for AegisCore |
| `@sandeep-hipparagi/aegis-core` | GitHub npm | `0.1.3` | GitHub Packages mirror of AegisCore enclave |
| `@sandeep-hipparagi/aegis-sdk` | GitHub npm | `0.1.3` | GitHub Packages mirror of AegisCore SDK |
| `@sandeep-hipparagi/skipper-ui` | GitHub npm | `1.0.1` | 107 clean-room motion primitives (`Skipper-UI`) |
| `@sandeep-hipparagi/gemini-minecraft-agent-harness` | GitHub npm | `0.1.0` | Multi-agent Gemini Mineflayer harness |
| `ghcr.io/sandeep-hipparagi/{8 flagship images}` | GHCR | `latest` | OCI-labeled public containers (`context-guard` also tagged `0.1.0`) |

---

## Open-Source Models (`Hugging Face`)

| Model | Base / Stack | Downloads | Release |
| :--- | :--- | :---: | :--- |
| **cellgemma-e4b-GGUF** | `google/cellgemma-e4b` · `llama.cpp` GGUF (`Q8_0`, `Q6_K`, `BF16` · 20,256 gene tokens) | **3,509** | [Hugging Face](https://huggingface.co/Sandeep4235/cellgemma-e4b-GGUF) |
| **Qwen3-4B-PromptCraft-GGUF** | Qwen3-4B · Unsloth QLoRA · GGUF | **146** | [Hugging Face](https://huggingface.co/Sandeep4235/Qwen3-4B-PromptCraft-GGUF) |
| **llama3-8b-Wisdom-gguf** | Llama-3 8B · Unsloth QLoRA · GGUF | **111** | [Hugging Face](https://huggingface.co/Sandeep4235/llama3-8b-Wisdom-gguf) |
| **llama3-2-lora-wisdom** | Llama-3.2 3B · Unsloth QLoRA | **7** | [Hugging Face](https://huggingface.co/Sandeep4235/llama3-2-lora-wisdom) |
| **qwen2.5-7b-adapter** | Qwen2.5 7B · Alpaca-Cleaned LoRA | **0** | [Hugging Face](https://huggingface.co/Sandeep4235/qwen2.5-7b-adapter) |

---

## Prototype → Production

<table>
<thead><tr><th>From (Prototype)</th><th>→</th><th>To (Production)</th></tr></thead>
<tbody>
<tr><td>Experimental Prompts</td><td>→</td><td>Deterministic Multi-Agent State Routing &amp; Recursive Harnesses</td></tr>
<tr><td>Brittle Reasoning Flows</td><td>→</td><td>SNR Circuit Breakers, Self-Healing Loops &amp; Fallback Runtimes</td></tr>
<tr><td>Undefined Vulnerabilities</td><td>→</td><td>Zero-Trust MCP Guardrails &amp; Tier 1–5 Provenance Enclaves</td></tr>
<tr><td>Black-Box Executions</td><td>→</td><td>Merkle WORM-Auditable, HITL-Checkpointed Decisions</td></tr>
<tr><td>Unverified Benchmarks</td><td>→</td><td>CI-Enforced, SHA-256-Digested Leaderboards (&lt;= 3% Drift)</td></tr>
</tbody>
</table>

---

## Professional Experience & Research

- **BluePatterns AI** — *Founder & Principal AI Systems Architect* (Apr 2025 – Present) · Multi-agent inference runtimes, deterministic control planes, zero-trust MCP enclaves, and enterprise LLM evaluation harnesses.
- **Tata Consultancy Services (TCS)** — *Senior System Engineer* (Dec 2022 – May 2025) · Enterprise Python microservices, PostgreSQL/Redis transaction pipelines, and production observability.
- **NIT Tiruchirappalli** — *Engineer Intern* (2020 – 2021) · Applied machine learning and computational research.
- **IEEE Published Research**: [*Artist Based Video Recommendation System using Machine Learning*](https://ieeexplore.ieee.org/document/9544976) (ICIRCA 2021 · DOI: [`10.1109/icirca51532.2021.9544976`](https://doi.org/10.1109/icirca51532.2021.9544976)).

---

## Collaboration

- **Agentic Infrastructure & Control Planes**: deterministic state graphs, MCP security enclaves, context compression, and Pareto inference routing.
- **AI Safety, Provenance & Evals**: reproducible benchmark harnesses, source-tier verification, and biological/agentic RL guardrails.
- **Vertical & Full-Stack AI Systems**: multilingual Indic voice pipelines, statutory compliance auditing, and local-first privacy swarms.
