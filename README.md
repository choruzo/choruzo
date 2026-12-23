<h1 align="center">Javi Martín</h1>

<p align="center">
  <strong>Systems Administrator · AI Infrastructure & LLM Inference Engineering</strong><br/>
  Linux · VMware · GPU Optimization · AI Agents · MLOps · Observability
</p>

<p align="center">
  <a href="https://linkedin.com/in/javier-martin-sysadmin/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/choruzo">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

I am a **Systems Administrator at Indra**, working on the Galileo satellite programme. My background in Linux, virtualisation, automation and infrastructure operations is the foundation of my work in AI: building, optimising and operating local inference systems that are measurable, reliable and reproducible.

Madrid, Spain · Specialisation in Artificial Intelligence and Big Data (in progress).

---

## Open-source contributions · Tintero

[**Tintero**](https://github.com/GodGMN/tintero) is a native LLM inference engine. I contribute GPU backend support, performance optimisations and reproducible validation on real hardware.

**24 merged pull requests as of 23 December 2026** · [View my merged contributions](https://github.com/GodGMN/tintero/pulls?q=is%3Apr+author%3Achoruzo+is%3Amerged)

| Selected merged PR | Contribution |
|---|---|
| [#140](https://github.com/GodGMN/tintero/pull/140) | Experimental AMD RDNA4 HIP support and Radeon AI PRO R9700 presets |
| [#184](https://github.com/GodGMN/tintero/pull/184) | RDNA4 prefill optimisations and validation through 256K context |
| [#209](https://github.com/GodGMN/tintero/pull/209) | Experimental Intel SYCL/Level Zero backend for Qwen4 on Arc Pro B50 |
| [#243](https://github.com/GodGMN/tintero/pull/243) | Glimmer DFlash verification and fused Q4_K FFN projections |
| [#276](https://github.com/GodGMN/tintero/pull/276) | Grouped MTP verification on RDNA4 and selective Q8 KV cache |
| [#289](https://github.com/GodGMN/tintero/pull/289) | Glimmer KV checkpoint reuse across prompts in RAM and on disk |

Focus areas: C++ · HIP/ROCm · SYCL/oneAPI · Quantised GGUF kernels · MoE · Prefill and decode · Speculative decoding · KV cache.

## Local AI Inference Lab

I work across three GPU ecosystems to evaluate model serving, inference performance, memory use, power and operational reliability.

### Primary inference server

| Component | Hardware |
|---|---|
| CPU | AMD Ryzen 9 9900X · 12 cores / 24 threads |
| Motherboard | ASUS ProArt X870E-Creator WiFi |
| System memory | 32 GB DDR5-5600 CL46 · 2 × 16 GB Crucial |
| Primary GPU | AMD Radeon AI PRO R9700 · 32 GB VRAM |
| Secondary GPU | Intel Arc Pro B50 · 16 GB VRAM |
| Storage | NVMe and SATA SSDs, plus HDD for bulk storage |
| Power supply | NOX Hummer GDM · 850 W |
| Chassis | Endorfy Ventum 200 Air |

I also use an AMD Ryzen 7 7730U mini-PC as a CPU inference and ASR benchmarking node.

### GPU platforms

| Accelerator | Focus |
|---|---|
| **AMD Radeon AI PRO R9700 · 32 GB** | RDNA4, HIP/ROCm, Tintero, SGLang, llama.cpp |
| **Intel Arc Pro B50 · 16 GB** | Xe2, SYCL/oneAPI, Level Zero, local inference |
| **NVIDIA L4 · 24 GB** | CUDA, model serving, RAG and service workloads |

### Selected measurements

- **Intel Arc Pro B50:** approximately 205–211 input tokens/s and 38–39 decode tokens/s on warm Qwen4 35B-A3B IQ3_XXS requests at 16K–32K context, using the experimental SYCL backend. See [PR #209](https://github.com/GodGMN/tintero/pull/209) for the exact configurations, measurements and limitations.
- **AMD Radeon AI PRO R9700:** Qwen4 35B-A3B IQ3_XXS passed **42/50 tasks (84%)** in the high-reasoning configuration of the first published Benchmancer run, with a median time of 33.3 seconds per task. See the [run report](https://github.com/choruzo/Benchmancer/blob/main/results/2026-12-21/README.md) for the protocol and comparison caveats.

My serving stack includes Tintero, llama.cpp, SGLang, Ollama and LiteLLM, with Prometheus/Grafana, PostgreSQL and systemd for service operation and telemetry. I evaluate throughput, TTFT, VRAM budgets, concurrent requests, thermals and performance per watt.

---

## Featured projects

### [Voxmancer](https://github.com/choruzo/Voxmancer) — Self-hosted speech-to-text

Privacy-first transcription platform running open-weight ASR models locally on commodity hardware. Includes Cohere Transcribe 2.0 Nano via GGUF/CrispASR, HTTP API, React interface, persistent job scheduling, incremental segmented transcription, word-level timestamps and exports.

**[v0.1.0-alpha.1 security update](https://github.com/choruzo/Voxmancer/blob/main/docs/releases/0.1.0-alpha.1.md)** · Docker/Compose · CPU benchmarks · CI · SBOM · Backup/restore. Diarisation and generated minutes remain experimental; GPU validation is pending.

### [Benchmancer](https://github.com/choruzo/Benchmancer) — LLM agent evaluation beyond tokens per second

Reproducible benchmark of **50 Spanish-language software engineering tasks** covering bug fixes, features, refactoring, planning, delegation and read-only evidence gathering. Measures task success, latency, failures and, where available, GPU energy.

[Interactive results dashboard](https://choruzo.github.io/Benchmancer/) · [Evaluation methodology](https://github.com/choruzo/Benchmancer/blob/main/docs/methodology.md) · [Published results](https://github.com/choruzo/Benchmancer/tree/main/results/2026-12-21)

### [vCenter Agent System](https://github.com/choruzo/Proyectos/tree/main/vCenter-Agent) — Enterprise infrastructure automation

AI platform for VMware vCenter operations and technical documentation. Combines persistent LangGraph agents, MCP/pyVmomi, hybrid RAG (ChromaDB + BM25), SSE streaming, RBAC, audit trails, predictive ML and automated operational reporting. Designed to put infrastructure operations and controlled tool execution at the centre of AI workflows.

### Hexmancer — Isolated agent evaluation *(private, in development)*

Research laboratory for evaluating AI agents in authorised synthetic security scenarios. Designed around disposable virtual machines, restricted tool interfaces, independent ground truth and scoring, and reproducible containment checks. Intended to complement Benchmancer with bounded security and defensive remediation evaluations.

### [Stratum CLI](https://github.com/choruzo/CLI) — Local-first, provider-agnostic agents

Terminal agent built around ReAct and plan-and-execute, with isolated subagents, MCP client, persistent memory in three layers, native SSH, provider fallback and auditability. Compatible with Ollama, llama.cpp, vLLM, LiteLLM and OpenAI-compatible APIs. Desktop client in development with Tauri v2.

[npm package](https://www.npmjs.com/package/stratum-cli) · [Project website](https://taskplatform.pro/)

### Antares — Distributed local voice assistant *(private)*

Multi-node voice assistant with Raspberry Pi/reSpeaker satellites, a central hub and a dedicated inference server. Local speech processing, agent orchestration, tool discovery, Home Assistant integration and deterministic pre-LLM routing. Built to operate on self-hosted infrastructure rather than depend on cloud inference.

---

## Systems administration & professional background

Infrastructure is my starting point, not just another layer of the AI stack.

- **Indra · Galileo:** systems administration in a satellite programme environment.
- **Linux:** RHEL, SUSE and Ubuntu; service management, troubleshooting, automation and monitoring.
- **VMware:** vSphere, ESXi, vCenter, virtualisation and infrastructure operations.
- **Storage, networking and observability:** infrastructure telemetry, capacity monitoring and operational reliability.
- **AI applied to systems:** local model deployment, agent-based operations, RAG, predictive analytics and reproducible performance testing.

I am interested in roles at the intersection of **Systems Engineering, AI Infrastructure, AI Platforms, MLOps and LLM Inference Engineering**.

## Research & additional projects

| Project | Focus |
|---|---|
| [Voxforge](https://github.com/choruzo/Voxforge) | CPU-first local text-to-speech for European Spanish; experimental, pre-release |
| Intelligent IT observability *(academic project, private)* | Reproducible time-series ML experiments for anomaly detection in infrastructure metrics; Isolation Forest and One-Class SVM |
| [Qwen Docker/Kubernetes Fine-Tuning](https://github.com/choruzo/qwen_exp_docker_kubr) | Reproducible Qwen3.5-4B QLoRA pipeline, data quality, leakage controls and GGUF evaluation |
| [Hummer H-200 Linux](https://github.com/choruzo/hummer-h200-linux) | USB HID protocol reverse engineering and a native Linux daemon tested on real hardware |
| [Claude OpenCode MCP v2](https://github.com/choruzo/claude-opencode-mcp-v2) | MCP bridge for delegating engineering tasks to OpenCode 2.x agents |
| Antares Robot *(private prototype)* | Early-stage Physical AI and local inference for a modular desktop robot |
| [Teams Transcript](https://github.com/choruzo/teams_transcript) | Local meeting intelligence with speech recognition, diarisation and LLM summaries |
| Persistent agent memory *(private)* | Neo4j, ChromaDB, hybrid retrieval, RRF and versioned procedural memory |

[Technical portfolio and infrastructure projects](https://github.com/choruzo/Proyectos)

---

## Technology stack

**Systems Administration & Infrastructure**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![VMware](https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white)
![RHEL](https://img.shields.io/badge/RHEL-EE0000?style=flat-square&logo=redhat&logoColor=white)
![SUSE](https://img.shields.io/badge/SUSE-0C322C?style=flat-square&logo=suse&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**AI / LLM Infrastructure**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![SYCL](https://img.shields.io/badge/SYCL-0071C5?style=flat-square)
![ROCm](https://img.shields.io/badge/ROCm-ED1C24?style=flat-square&logo=amd&logoColor=white)
![llama.cpp](https://img.shields.io/badge/llama.cpp-000000?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-orange?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat-square&logo=neo4j&logoColor=white)

**Observability & Data**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

---

<p align="center">
  <i>Building AI systems that can be measured, observed, operated and maintained — not just demonstrated.</i>
</p>
