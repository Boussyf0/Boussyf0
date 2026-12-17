<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:161B22,100:00D4AA&height=220&section=header&text=Abderrahim%20Boussyf&fontSize=42&fontColor=FFFFFF&animation=fadeIn&fontAlignY=35&desc=Applied%20AI%20%7C%20RAG%20%26%20LLM%20Evals%20%7C%20MLOps&descSize=16&descAlignY=55&descAlign=50" width="100%"/>

<a href="https://boussyf0.github.io/portfol/">
  <img src="https://img.shields.io/badge/Portfolio-00D4AA?style=for-the-badge&logo=googlechrome&logoColor=white"/>
</a>&nbsp;
<a href="https://www.linkedin.com/in/abderrahim-boussyf-167539175/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>&nbsp;
<a href="mailto:Boussyf0@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>&nbsp;
<a href="https://github.com/Boussyf0">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

</div>

---

## Abderrahim Boussyf in 15 seconds

- **Target roles:** Applied AI Engineer · ML / GenAI Engineer · MLOps / LLMOps Engineer
- **Location:** Marrakesh, Morocco (**UTC+1 · Remote EMEA / Hybrid / On-site**)
- **Languages:** Arabic / Darija (Native) · French (Fluent) · English (Professional)
- **Currently:** AI Data & NLP Specialist (Contractor) at **Appen (CrowdGen)** — multilingual ASR/NLP curation & RLHF / LLM safety evaluation (FR / AR / Darija)
- **Availability:** Immediate — **full-time roles & scoped B2B remote contracts**
- **Edge:** End-to-end production AI across hybrid RAG, deterministic safety gates, automated retrieval & LLM evaluation harnesses, real-time Kafka/PyTorch pipelines, and regulated deployments (EU AI Act, GDPR, Moroccan Laws 09-08 & 28-08)

---

## What I ship (freelance & pilot scopes)

1. **RAG & Agent Evaluation Audits** — Automated retrieval & LLM-as-a-Judge non-regression suites (Opik / Jev / custom eval gates), citation verification, and deterministic safety guardrails.
2. **Production Hybrid RAG Systems** — Upgrading brittle prototypes to BGE-M3 / Qdrant / ChromaDB dense+sparse RRF fusion, async FastAPI APIs, grounding checks, and latency tracking.
3. **Private LLM & MLOps Stacks** — Self-hosted open-weights serving (Ollama / Qwen2.5 / Llama), Docker / Kubernetes, Airflow, MLflow, Evidently AI drift monitoring, and privacy-by-design architecture.

---

## Engineering proof & benchmarks

| System | Key Metric / Result | Scope | Proof |
| :--- | :--- | :--- | :--- |
| **Chawerni** (LegalTech RAG) | **0.93 `success@5`** (Darija **0.10 → 0.80**) · **0.944** citation rate · **11,096** indexed articles (13 codes) | Public project & 50-question eval gate | [Repository](https://github.com/Boussyf0/Chawerni_Apps) · [Demo](https://drive.google.com/file/d/1G5N00X_OGr3346PGpaheuPfQ6o995Aov/view) |
| **MediSense AI** (HealthTech) | **508 automated tests** (80% coverage) · BiLSTM **0.997 AUC-ROC** (99.2% F1) · XGBoost **0.94 ROC-AUC** | PFE deployment (N.SYNERGY) | [Showcase](https://github.com/Boussyf0/MediSense-AI) *(core codebase private)* |
| **MANTIS** (Industrial PdM) | **RMSE 12.5** (NASA C-MAPSS) · **100k+ events/sec**, **487ms P99** | Factory deployment & streaming benchmark | [Repository](https://github.com/Boussyf0/MANTIS-Maintenance-Intelligence-System-) · [Trailer](https://drive.google.com/file/d/1o17nF4a2F8LqnJhsFRM_v_is22M92TIK/view?usp=sharing) |
| **ML-Pipeline-Pro** (MLOps) | **0.87 AUC-ROC** · Airflow + MLflow + Feast + Evidently AI + Prometheus/Grafana | Public MLOps stack | [Repository](https://github.com/Boussyf0/ML-Pipeline-Pro) |
| **Brain Technology V3** (Sales RAG) | **< 1s LLM latency** · **90.4%** semantic accuracy · **+50%** lead qual · **−60%** CAC | Reported internship KPIs | [Repository](https://github.com/Boussyf0/BRAIN-TECHNOLOGY-V3) · [Demo](https://drive.google.com/file/d/1Dyv4Wf8201M_AeldMLXls4j61r7ocGHg/view?usp=sharing) |
| **Energy Analysis** (Power Grid) | **−30%** reporting time · isolated 3 factors behind **40%+** of MV/LV technical losses | L'ONEEP internship & notebooks | [Repository](https://github.com/Boussyf0/energy-analysis) |

<sub>*Metrics distinguish between public benchmark/test artifacts (50-question RAG eval, C-MAPSS, pytest suite) and reported internship production KPIs.*</sub>

---

## Flagship projects

### Chawerni (شاورني) — Trilingual Moroccan Legal RAG & Mobile Assistant
**Problem:** Legal RAG assistants hallucinate citations, drop retrieval quality on raw Darija queries, and fail on corrupted Arabic PDF text layers.  
**Built:** End-to-end trilingual legal assistant (FR / AR / Darija) grounded on **13 official Moroccan legal codes (11,096 Qdrant points)** with deterministic **1-chunk = 1-article** DP header segmentation, Tesseract Arabic OCR recovery (~87% clean OCR across 5,818 AR articles with zero dropped articles), **BGE-M3** (1024d dense + learned sparse) hybrid search with Qdrant server-side RRF, exact-article lexical short-circuiting, and a dense cosine relevance gate (~0.50). Implemented bi-model Groq inference (`gpt-oss-120b` synthesis + `gpt-oss-20b` Darija → Fusha reformulation lifting Darija `success@5` from **0.10 to 0.80**), post-LLM citation verification (**0.944** citation rate), and an automated 50-question evaluation gate (**0.93** `success@5`). Shipped with a FastAPI/Docker/Caddy backend and RTL-first Flutter mobile app compliant with Moroccan **Laws 28-08 & 09-08** (zero query text logged).  
**Links:** [Repository](https://github.com/Boussyf0/Chawerni_Apps) · [Demo video](https://drive.google.com/file/d/1G5N00X_OGr3346PGpaheuPfQ6o995Aov/view)

### MediSense AI — Multilingual Clinical Triage & Vital-Sign Monitoring
**Problem:** Fragmented clinical triage and delayed vital-sign deterioration detection across French, Arabic, and Darija workflows.  
**Built:** 7-step LLM inference pipeline combining hybrid RAG (Qdrant + BM25 RRF) on Qwen2.5 via Ollama with deterministic safety gates, real-time IoT ingestion (Apache Kafka + BLE/GATT abstraction), BiLSTM anomaly detection (Brier 0.002), XGBoost no-show prediction (90% minority-class recall), FastAPI/PostgreSQL (`pgcrypto`), and full MLOps (MLflow, Airflow, Evidently AI, Docker).  
**Governance:** Architected for Moroccan Law 09-08 (CNDP), GDPR, and EU AI Act high-risk controls (including OCI Casablanca sovereign-hosting study).  
**Links:** [Repository / Showcase](https://github.com/Boussyf0/MediSense-AI) *(full academic source private; architecture walkthrough available on request)*

### MANTIS — Industrial Predictive Maintenance System
**Problem:** Unplanned downtime and late fault detection across concrete manufacturing equipment.  
**Built:** Event-driven PyTorch RUL prediction pipeline deployed in a Moroccan concrete pole manufacturing plant using Apache Kafka, TimescaleDB, FastAPI, Docker, and Prometheus/Grafana observability (monitoring batching plants and overhead cranes).  
**Links:** [Repository](https://github.com/Boussyf0/MANTIS-Maintenance-Intelligence-System-) · [Project trailer](https://drive.google.com/file/d/1o17nF4a2F8LqnJhsFRM_v_is22M92TIK/view?usp=sharing)

### Brain Technology V3 — Lead Qualification RAG Platform
**Problem:** Manual sales lead qualification slows pipelines and weakens conversion quality.  
**Built:** Production conversational RAG architecture (Laravel + FastAPI + Groq Llama-3.1 + ChromaDB + Redis) with real-time qualification analytics and monitoring.  
**Links:** [Repository](https://github.com/Boussyf0/BRAIN-TECHNOLOGY-V3) · [Platform demo](https://drive.google.com/file/d/1Dyv4Wf8201M_AeldMLXls4j61r7ocGHg/view?usp=sharing) · [RAG + Agentforce demo](https://drive.google.com/file/d/1YNzddYCoV093Wuz3dlK04diqqdXmL83s/view?usp=sharing)

### Additional engineering work
- **AeroIntelliCAD:** AI-assisted aerospace CAD/simulation platform featuring Text-to-3D, 2D-drawing-to-3D extrusion, FAA regulatory RAG with engineering tool-calling, and FEA/thermal simulation — [Demo on YouTube](https://www.youtube.com/watch?v=UGsLej-iOrY)
- **Cloud-Native IoT Platform (Kubernetes):** Containerized telemetry ingestion and service orchestration — [Repository](https://github.com/Boussyf0/Cloud-Native-IoT-Platform-on-Kubernetes)
- **ML-Pipeline-Pro (Enterprise MLOps):** Automated churn pipeline with feature store, registry, drift detection, and monitoring — [Repository](https://github.com/Boussyf0/ML-Pipeline-Pro)
- **Energy Analysis (L'ONEEP):** Reproducible Python/Pandas technical-loss EDA notebooks — [Repository](https://github.com/Boussyf0/energy-analysis)

---

## Project demo videos

- **Chawerni (LegalTech RAG):** [Watch demo](https://drive.google.com/file/d/1G5N00X_OGr3346PGpaheuPfQ6o995Aov/view)
- **MANTIS (Industrial PdM):** [Watch trailer](https://drive.google.com/file/d/1o17nF4a2F8LqnJhsFRM_v_is22M92TIK/view?usp=sharing)
- **AeroIntelliCAD (AI CAD & FAA RAG):** [Watch demo on YouTube](https://www.youtube.com/watch?v=UGsLej-iOrY)
- **Brain Technology Platform:** [Watch demo](https://drive.google.com/file/d/1Dyv4Wf8201M_AeldMLXls4j61r7ocGHg/view?usp=sharing)
- **Brain RAG + Agentforce:** [Watch demo](https://drive.google.com/file/d/1YNzddYCoV093Wuz3dlK04diqqdXmL83s/view?usp=sharing)

---

## Production-readiness & governance

- **Architecture:** Event-driven microservices, async FastAPI, deterministic LLM guardrails, bi-model inference, BPMN 2.0 workflows
- **Evaluations & alignment:** Automated RAG eval gates (`success@5`, citation & refusal checks), Opik / Jev LLM-as-a-Judge pipelines, RLHF safety rubrics
- **Observability & MLOps:** Prometheus, Grafana, MLflow, Evidently AI drift monitoring, Airflow, Feast, GitHub Actions CI/CD
- **Deployment & compliance:** Docker, Kubernetes, Caddy TLS, OCI · EU AI Act (high-risk systems), GDPR, Moroccan Laws 09-08 (CNDP) & 28-08
- **Education & certs:** State-equivalent Engineering Degree in Computer Engineering — Data Science & AI (EMSI 2026, Mention Bien; Bulletin Officiel 7296) · 2 yrs Process & Materials Engineering (ENSA Safi) · **OCI 2025 Certified AI Foundations Associate**

---

## Core stack

**GenAI, RAG & Evals**  
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge)
![BGE-M3](https://img.shields.io/badge/BGE--M3-2D3A8C?style=for-the-badge)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-181717?style=for-the-badge)
![Opik / LLM Evals](https://img.shields.io/badge/Opik%20%7C%20LLM%20Evals-00D4AA?style=for-the-badge)

**ML, Data & Backend**  
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)

**MLOps, Cloud & Observability**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![Evidently AI](https://img.shields.io/badge/Evidently%20AI-ED1C24?style=for-the-badge)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Oracle%20Cloud-F80000?style=for-the-badge)

---

## Contribution activity

<div align="center">
<img src="https://github-readme-activity-graph.vercel.app/graph?username=Boussyf0&bg_color=0D1117&color=00D4AA&line=00D4AA&point=FF6446&area=true&area_color=00D4AA&hide_border=true&custom_title=Contribution%20Activity" width="95%" alt="Contribution Activity"/>
</div>

---

## Let's connect

Available for technical screens, architecture reviews, or scoped 2-week paid pilots:

- **Email:** [Boussyf0@gmail.com](mailto:Boussyf0@gmail.com)
- **LinkedIn:** [in/abderrahim-boussyf-167539175](https://www.linkedin.com/in/abderrahim-boussyf-167539175/)
- **Portfolio:** [boussyf0.github.io/portfol](https://boussyf0.github.io/portfol/)

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:161B22,100:00D4AA&height=100&section=footer" width="100%"/>
</div>
