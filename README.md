<h1 align="center">Javi Martín 👋</h1>

<p align="center">
  <strong>Systems & AI Infrastructure</strong><br/>
  Linux · VMware · Local LLM Serving · Agents · MLOps · Observability
</p>

<p align="center">
  <a href="https://linkedin.com/in/javier-martin-sysadmin/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://github.com/choruzo">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

---

### 🧭 Sobre mí

- 🔧 Administrador de sistemas en **Indra**, trabajando en el proyecto satelital **Galileo**.
- 🖥️ Base técnica en **Linux (RHEL, SUSE, Ubuntu)**, **VMware vSphere/ESXi**, automatización y observabilidad.
- 🤖 Construyo sistemas de **IA aplicada**, especialmente alrededor de agentes, RAG, serving de LLMs locales e infraestructura para inferencia.
- ⚙️ Me interesa especialmente la intersección entre **sistemas e IA**: rendimiento, fiabilidad, observabilidad, consumo y operación en producción.
- 🎓 Cursando una especialización en **Inteligencia Artificial y Big Data**.
- 📍 Madrid, España.
- 💼 Interesado en conversar sobre roles de **AI Infrastructure, AI Platform, MLOps, LLM Inference** y **Systems Engineering aplicado a IA**.

---

### 🚀 Proyectos destacados

#### 🧠 [Stratum CLI](https://github.com/choruzo/CLI)

Agente de terminal **local-first y provider-agnostic** construido sobre un loop ReAct, con planificación y arquitectura multi-agente.

`ReAct + streaming` · `plan-and-execute` · `subagentes aislados` · `MCP client` · `memoria en 3 capas` · `SSH nativo` · `provider router con fallback` · `auditoría`

Compatible con **Ollama, llama.cpp, vLLM, LiteLLM y APIs OpenAI-compatible**. Incluye ejecución remota sobre SSH con verificación de host keys y un cliente desktop en desarrollo basado en **Tauri v2 + sidecar autónomo**.

---

#### 🎙️ [Antares / Jarvis_V2](https://github.com/choruzo/Jarvis_V2) *(repositorio privado)*

Asistente de voz **local y distribuido**, diseñado para funcionar sobre hardware propio sin depender de APIs cloud. Usa una arquitectura multi-nodo con satélites **Raspberry Pi + reSpeaker XVF3800**, un Hub Central y una máquina GPU dedicada para la inferencia.

`wake word + VAD` · `Whisper STT` · `Piper TTS` · `FastAPI` · `LangGraph` · `Rasa NLU` · `ReAct agent` · `tool discovery` · `Home Assistant` · `Telegram` · `SvelteKit`

Mantiene contexto conversacional, ejecuta herramientas reales bajo guardrails y prepara cada turno mediante routing determinista pre-LLM. Integra **28 herramientas** para meteorología, transporte, recordatorios, inventario doméstico, búsqueda web, hogar conectado y estado del sistema, con discovery y carga dinámica de providers.

El stack de inferencia corre en local sobre **AMD Radeon AI PRO R9700 + ROCm/HIP + llama.cpp**. En benchmarks del agent path se han medido **351 ms de TTFU P50** y **822 ms de latencia total P50**, con degradación controlada, presupuestos de ejecución y recuperación ante errores de herramientas.

#### 🖥️ [vCenter Agent System](https://github.com/choruzo/Proyectos/tree/main/vCenter-Agent)

Plataforma de IA para operaciones sobre **VMware vCenter** y consulta de documentación técnica.

`LangGraph` · `MCP + pyVmomi` · `RAG híbrido ChromaDB + BM25` · `SSE streaming` · `RBAC + auditoría` · `ML predictivo` · `reporting operacional`

Combina agentes persistentes, ejecución controlada de herramientas, recuperación documental híbrida, monitorización y generación automática de informes.

---

#### 🧪 [Qwen Docker/Kubernetes Fine-Tuning](https://github.com/choruzo/qwen_exp_docker_kubr)

Pipeline reproducible para especializar **Qwen3.5-4B** en Docker y Kubernetes.

`ETL` · `deduplicación exacta + semántica` · `control de leakage` · `QLoRA` · `GGUF` · `benchmarking` · `CUDA + ROCm`

Incluye extracción y validación de datos, generación sintética controlada, trazabilidad por hashes, entrenamiento, exportación y comparación reproducible entre modelo base y modelos ajustados.

---

#### 🔌 [Hummer H-200 Linux](https://github.com/choruzo/hummer-h200-linux)

Implementación Linux para controlar la pantalla LCD del disipador **NOX Hummer H-200**, desarrollada mediante ingeniería inversa del protocolo USB HID.

`Python` · `USB HID` · `hwmon` · `udev` · `systemd` · `CI/CD` · `~90 tests sin hardware`

El daemon obtiene métricas reales de CPU/GPU desde Linux, gestiona reconexiones USB y dispone de empaquetado, instalación y pruebas automatizadas.

---

### 🧩 Otros proyectos

**[Teams Transcript](https://github.com/choruzo/teams_transcript)**  
Pipeline local de inteligencia de reuniones: captura WASAPI, **Whisper**, diarización, perfiles de voz, resumen mediante LLM local y seguimiento histórico de acciones, bloqueos y decisiones.

**[Portfolio técnico](https://github.com/choruzo/Proyectos)**  
Documentación de proyectos de automatización de infraestructura, RAG, agentes, asistentes de voz, VMware y CI/CD.

**memoria-agentes** *(privado)*  
Memoria persistente para agentes con **Neo4j + ChromaDB**, retrieval híbrido, RRF, memoria procedural versionada y extracción de entidades/relaciones mediante LLM local.

**LiteLLM Proxy**  
Gateway para modelos locales con persistencia PostgreSQL, métricas Prometheus y gestión mediante systemd en entornos aislados.

---

### 🔬 Inference Lab

Trabajo habitualmente con distintos backends y aceleradores para entender no solo cuánto rinde un modelo, sino **cómo se comporta operativamente**.

| Acelerador | Uso principal |
|---|---|
| **AMD Radeon AI PRO R9700 32 GB** | ROCm/HIP, SGLang, llama.cpp, benchmarks de throughput, potencia y temperatura |
| **NVIDIA L4 24 GB** | Serving de modelos, RAG y cargas de servicio |
| **Intel Arc Pro B50 16 GB** | SYCL/oneAPI y experimentación con inferencia local |

Actualmente estoy experimentando con:

- ⚡ **eficiencia de inferencia**: tokens/s, TTFT, potencia, temperaturas y rendimiento por vatio;
- 🚀 serving con **SGLang, llama.cpp y LiteLLM**;
- 🧩 orquestación multi-modelo y gestión del presupuesto de VRAM;
- 🏎️ *speculative decoding* y técnicas para reducir latencia;
- 📊 observabilidad de servicios de IA mediante **Prometheus/Grafana**.

---

### 🛠️ Stack

**Infraestructura & Systems**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![VMware](https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white)
![RHEL](https://img.shields.io/badge/RHEL-EE0000?style=flat-square&logo=redhat&logoColor=white)
![SUSE](https://img.shields.io/badge/SUSE-0C322C?style=flat-square&logo=suse&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**AI / LLM Infrastructure**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![ROCm](https://img.shields.io/badge/ROCm-ED1C24?style=flat-square&logo=amd&logoColor=white)
![llama.cpp](https://img.shields.io/badge/llama.cpp-000000?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-orange?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat-square&logo=neo4j&logoColor=white)

**Observabilidad & Data**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

---

<p align="center">
  <i>Me interesa construir sistemas de IA que no solo funcionen en una demo, sino que puedan observarse, medirse, operarse y mantenerse.</i>
</p>

