<h1 align="center">Hi, I'm Harshit Kumar 👋</h1>
<h3 align="center">AI Engineer · Agentic AI · RAG · LLMOps · Forward Deployed Engineering</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/harshitkumarpoddar"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://harshit-poddar-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="mailto:harshit.krwork2@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://leetcode.com/harshit_132/"><img src="https://img.shields.io/badge/LeetCode-450%2B%20solved-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/></a>
</p>

I build **production Generative AI systems**: multi-agent workflows, RAG pipelines, evaluation harnesses and the platforms that run them. For 3+ years at **Tata Consultancy Services**, I've shipped GenAI for **Amgen** (biopharma, GxP-regulated), working directly with business and engineering stakeholders to take AI from prototype to production.

- 🥇 **1st place globally** (6,000+ engineers) at the **TCS × AMD AI Hackathon**; 3× AI hackathon winner
- 🎓 **Anthropic Claude Certified Architect – Professional** · **AWS Certified DevOps Engineer – Professional**
- 🎤 Speaker on recent AI developments at GDG and NVIDIA community events
- 🚀 Building **[GenAI4E](https://genai4e.com)**, a platform that makes enterprise AI enablement and governance simple  
- 📍 Kolkata, India · open to relocation, remote roles and customer travel

---

### 🏗️ What I've shipped in production

| Area | Impact |
|---|---|
| **Multi-agent systems** (LangGraph, LangChain, CrewAI, MCP, A2A) | **95%** fewer agent failures at **350 ms** average routing latency; **65%** fewer tool-call failures |
| **Hybrid RAG** (BM25 + HNSW, RRF, cross-encoder reranking, RBAC filters) | **+30% Recall@5** with **0%** cross-tenant leakage |
| **Evals & guardrails** (DeepEval, Ragas, LLM-as-a-Judge, 500+ golden cases as CI gates) | **45%** fewer hallucinations |
| **LLMOps & cost** (semantic caching, token budgeting, model routing, MLflow) | **30%** lower inference cost |
| **Observability** (OpenTelemetry, Prometheus, Grafana, LangSmith) | MTTR from **2+ hours to under 15 min** |
| **Data platform** (Databricks, Spark, Delta Lake, Unity Catalog) | **+50%** query performance; a batch job cut from 32 min to 3.5 min |
| **Platform** (AWS EKS, Terraform, GitLab CI/CD) | **99.9%** uptime; **40%** faster releases; **$15K/month** saved |

---

### ⭐ Featured projects

**[🤖 Autonomous Incident Agent](https://github.com/harshit-poddar/incident-agent)** · *1st place, TCS × AMD Hackathon*  
Multi-agent system that watches infrastructure telemetry, detects anomalies, diagnoses root cause with runbook RAG, proposes a fix, gates it behind **human approval**, executes it and verifies recovery, with a full audit trail. It can turn a failing GitHub CI run into an **agent-authored fix PR**. Served on **AMD MI300X with vLLM**.  
`Python` `FastAPI` `LangGraph` `vLLM` `Qdrant` `Postgres` `React`

**[📜 ClauseTrace: AI Contract Risk Review](https://github.com/harshit-poddar/RAG-pipeline)**  
Agentic RAG over contracts (PDF/DOCX, scanned PDFs via vision-LLM OCR) that extracts obligations and risks, flags non-standard clauses and answers questions. **Every finding links to its source clause.** Hybrid dense + BM25 retrieval with RRF and LLM reranking, plus a runtime **faithfulness judge**.  
`RAG` `Agents` `Qdrant` `FastAPI` `Next.js` `Evals`

**[🔧 LoRA Fine-Tuning for Vulnerability-Aware Code Fixes](https://github.com/harshit-poddar/Java_Fine_tuning)**  
End-to-end PEFT/LoRA fine-tuning pipeline (dataset augmentation → training → evaluation) for Qwen2.5-Coder, serving the base model and adapter with **vLLM on AMD ROCm**.  
`PyTorch` `Hugging Face` `PEFT/LoRA` `vLLM` `ROCm`

---

### 🧰 Tech stack

**Agentic AI & LLMs:** LangGraph · LangChain · CrewAI · AutoGen · MCP · A2A · Claude API · OpenAI SDK · Gemini · vLLM · Prompt Engineering  
**RAG & Retrieval:** Hybrid search · GraphRAG (Neo4j) · pgvector · Pinecone · Qdrant · FAISS · Reranking  
**ML & Fine-Tuning:** PyTorch · Hugging Face Transformers · PEFT/LoRA · scikit-learn · pandas  
**Evals & LLMOps:** DeepEval · Ragas · LLM-as-a-Judge · MLflow · LangSmith · OpenTelemetry · Guardrails  
**Data:** Databricks (Genie, Agent Bricks, Unity Catalog, Lakeflow) · Apache Spark · Delta Lake · Kafka · Airflow · SQL  
**Backend & Cloud:** Python (asyncio) · FastAPI · Java/Spring Boot · React/Next.js · TypeScript · AWS (EKS, Bedrock, S3, SQS, Lambda) · Docker · Kubernetes · Terraform · GitLab CI/CD

---

<p align="center"><b>Hiring for AI Engineer / Forward Deployed Engineer roles?</b> Let's talk: <a href="mailto:harshit.krwork2@gmail.com">harshit.krwork2@gmail.com</a></p>
