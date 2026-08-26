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
Mi propia herramienta de agente CLI, usando Gemma vía llama.cpp/LiteLLM.
 
**NexusOps Homelab**
Pipeline de asistente de voz (mic XVF3800 → Whisper.cpp → LLM → Piper TTS) con arquitectura de gating multi-señal ("USER GATE": DoA + verificación de hablante ECAPA-TDNN + detección de liveness), más agente de automatización VMware e infraestructura de inferencia local.
 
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
**Asistente de voz (NexusOps)**
Pipeline propio: mic USB XVF3800 → Whisper.cpp → LLM → Piper TTS, con arquitectura de activación "USER GATE" (dirección de llegada + verificación de hablante ECAPA-TDNN + detección de liveness + modelado contextual) para que solo responda a quien debe.
 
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
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
 
---
 
### 📊 Estadísticas
 
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=choruzo&show_icons=true&theme=default&hide_border=true" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=choruzo&layout=compact&hide_border=true" height="165"/>
</p>
