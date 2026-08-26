<h1 align="center">¡Hola! Soy Javi 👋</h1>

<p align="center">
  Sysadmin de infraestructura virtualizada (VMware) construyendo sistemas de IA aplicada en producción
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

- 🔧 Administrador de sistemas en **Indra**, trabajando en el proyecto satelital **Galileo** (subproyectos TTCF y ULS)
- 🖥️ Mi día a día: **VMware vSphere/ESXi**, Linux (**RHEL, SUSE, Ubuntu**)
- 🤖 A partir de esa base construyo despliegues de **IA aplicada en producción**, no proyectos de juguete
- 📍 Madrid, España
- 🎓 Cursando una especialización en IA y Big Data (iLERNA, ~600h) para credencial oficial

---

### 🚀 Proyectos destacados

**[vCenter-Agent](https://github.com/choruzo)** — *proyecto insignia*
Plataforma multi-agente en producción para gestión de infraestructura VMware.
`32 herramientas MCP vía pyVmomi` · `RAG v2.4 (ChromaDB + BM25 híbrido)` · `188+ tests automatizados` · `interfaz web con SSE + auth bcrypt` · corre sobre una NVIDIA L4 24GB.

**[Stratum CLI](https://github.com/choruzo/CLI)**
Agente de línea de comandos extensible, provider-agnostic y local-first, construido sobre un loop **ReAct** con **plan-and-execute** y arquitectura **multi-agente**.
`delegate_task` a subagentes en contexto aislado · `memoria en 3 capas` (STRATUM.md + decision store + índice semántico sqlite-vec) · `MCP client` propio · `provider router` con fallback automático · compatible con Ollama, llama.cpp, vLLM, LiteLLM y OpenAI.

**memoria-agentes**
Sistema de memoria con autoaprendizaje para agentes IA: grafo de conocimiento en **Neo4j** + búsqueda vectorial en **ChromaDB** + retrieval híbrido (vector search + BM25 + grafo + filtro temporal, fusionado con RRF), con aislamiento multi-tenant por `bank_id`.
Extrae entidades y relaciones tipadas con LLM local (llama.cpp/Ollama + Instructor) a partir de texto, documentos, audio e imagen. Incluye tareas de aprendizaje autónomo (consolidación, reflexión, detección de conflictos, Deep Research local) y memoria procedural versionada (DRAFT/ACTIVE/DEPRECATED/QUARANTINED). API en FastAPI + UI de inspección en Streamlit.

**Antares — Asistente de Voz Local Distribuido** *(privado)*
Asistente de voz que corre **completamente en hardware propio**, sin APIs en la nube. Arquitectura multi-nodo: satélites de captura de audio (Raspberry Pi 4 + reSpeaker XVF3800), un Hub Central (FastAPI + LangGraph + Rasa NLU) y una máquina GPU dedicada (LFM2.5-8B-A1B vía llama.cpp ROCm/HIP).
Pieza central: un **router determinista pre-LLM** que decide entre *fast path* (intent único, `classify_intent → select_tools → invoke_llm`, objetivo P50 < 1.5s) y *agent path* (loop ReAct acotado con presupuesto de rondas/tool-calls y confirmación por voz) — evita meter las 28 herramientas disponibles en cada prompt mediante auto-descubrimiento por grupos.

**LiteLLM Proxy en producción**
Stack de proxy LiteLLM en un entorno empresarial air-gapped, sirviendo Qwen3.6-35B-A3B (llama.cpp) y Gemma4-26B (Ollama), con persistencia PostgreSQL, métricas Prometheus y gestión systemd.

---

### 🔬 Homelab (modo cacharreo)

Mi banco de pruebas para todo lo de inferencia local y experimentación:

**GPUs**
- 🎮 NVIDIA L4 24GB — motor principal de vCenter-Agent (RAG + modelo de servicio)
- 🎮 AMD Radeon AI PRO R9700 32GB (RDNA4/gfx1201) — ampliación para inferencia local, evaluando backends Vulkan vs ROCm
- 🎮 Intel Arc Pro B50 16GB (SYCL) — pruebas con modelos MoE pequeños

**Servicios corriendo en paralelo (llama.cpp vía systemd, agrupados en `llama-models.target`)**
- `llama-extraction` — Qwen3-14B
- `llama-reflection` — Qwen3.5-9B
- `lfm25` — LFM2.5 2.6B Q8

**En qué ando metido últimamente**
- Gestión fina del presupuesto de VRAM para hacer convivir varios servicios (Qwen3.6-35B-A3B-UD-Q4_K_XL, whisper-server, LFM2.5) en una misma máquina
- Evaluando *speculative decoding* (DSpark, DFlash) para acelerar inferencia
- Investigando patrones de orquestación multi-modelo
- Comprobado en la práctica: modelos MoE grandes tipo gpt-oss-20b no corren en SYCL por límites de asignación en buffer único
- Migración planeada del equipo de inferencia: de un Ryzen 4 núcleos / 8GB DDR4 a una config con Ryzen 9 9900X + placa ASRock X870 Taichi Creator + R9700 como GPU principal + Arc Pro B50 como secundaria

**Asistente de voz (Antares)**
Ver detalle completo arriba, en Proyectos destacados. Corre sobre satélites RPi4 + Hub Central + la máquina GPU de este apartado.

---

### 🛠️ Stack

**Infraestructura**
![VMware](https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white)
![RHEL](https://img.shields.io/badge/RHEL-EE0000?style=flat-square&logo=redhat&logoColor=white)
![SUSE](https://img.shields.io/badge/SUSE-0C322C?style=flat-square&logo=suse&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)

**IA / ML**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![llama.cpp](https://img.shields.io/badge/llama.cpp-black?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-orange?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat-square&logo=neo4j&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

---

### 📊 Estadísticas

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=choruzo&show_icons=true&theme=default&hide_border=true" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=choruzo&layout=compact&hide_border=true" height="165"/>
</p>
---
 
### 📊 Estadísticas
 
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=choruzo&show_icons=true&theme=default&hide_border=true" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=choruzo&layout=compact&hide_border=true" height="165"/>
</p>
