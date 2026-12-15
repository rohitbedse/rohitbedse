<div align="center">

<!-- Hero Header -->
# Hey there, I'm Rohit Bedse 👋

<a href="https://github.com/rohitbedse">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=680&lines=AI+%2F+ML+%26+Generative+AI+Engineer;Designing+Evaluated+RAG+%26+Multi-Agent+Systems;Fine-Tuning+LLMs+%C2%B7+FastAPI+%C2%B7+End-to-End+MLOps" alt="Typing SVG" />
</a>

**Turning raw data & open-source models into evaluated, low-latency AI systems.**  
📍 Pune, India &nbsp;·&nbsp; 🎓 B.Tech CSE '26 &nbsp;·&nbsp; 🟢 **Open to AI/ML & GenAI Engineer Roles**

<br />

<p>
  <a href="https://rohitbedse.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-rohitbedse.vercel.app-0F172A?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/rohit-bedse-086b86262">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:rbedse81@gmail.com">
    <img src="https://img.shields.io/badge/Email-rbedse81%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="tel:+918698533040">
    <img src="https://img.shields.io/badge/Call-%2B91%208698533040-10B981?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Phone" />
  </a>
</p>

</div>

---

### ⚡ Engineering Snapshot — Why My Projects Stand Out

> I don't just wrap APIs — I **benchmark retrieval**, **audit faithfulness**, **track experiments**, and **optimize latency**.

| Focus Area | Flagship Build | Verified Benchmark |
| :--- | :--- | :--- |
| 🔍 **Production RAG** | [Retrieva](https://github.com/rohitbedse/Retrieva-Local-Document-Retrieval-RAG-Based-QA-System) | **63% → 81% Hit@1** · **0.72 → 0.85 MRR** (`<1.2s`) · **1.00** RAGAS Faithfulness |
| 🤖 **Agentic Workflows** | [Multi-Agent Research System](https://github.com/rohitbedse/Multi-agent-research-system-main) | **4-Agent LangGraph** (`Search → Reader → Writer ⇄ Critic`, up to 2 review loops) |
| 🧭 **Hybrid LLM Routing** | [LLM Router](https://github.com/rohitbedse/LLM-Router-Hybrid-Multi-Model-Routing-System) | **96.88% routing accuracy** across 4 modalities · **0.04 ms** rule-routing latency |
| 🧬 **SLM Fine-Tuning** | [SmolSQL (Live Demo)](https://huggingface.co/spaces/rohitbedse/text2sql-demo) | **0% → 42% execution accuracy** on WikiSQL via LoRA on `SmolLM2-135M` |
| 📊 **End-to-End MLOps** | [YouTube Sentiment API](https://github.com/rohitbedse/yt-comment-sentiment-analysis) | **83% accuracy (0.83 F1)** on **36,000+ comments** · **12+ Flask API endpoints** |

---

## 🚀 Featured AI Systems

### 1. 🔍 Retrieva — Local RAG & Cross-Encoder Retrieval Engine
[![GitHub Repo](https://img.shields.io/badge/View_Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/rohitbedse/Retrieva-Local-Document-Retrieval-RAG-Based-QA-System)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square)
![RAGAS](https://img.shields.io/badge/RAGAS-0EA5E9?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

> **Architecture:** `PyMuPDF` → `Ollama (nomic-embed-text)` → `ChromaDB` → `Cross-Encoder Rerank` → `Llama 3.2 3B` → `RAGAS Audit`

- **Retrieval Benchmarking:** Tested 4 retrieval strategies (`similarity`, `similarity + rerank`, `BM25 + rerank`, `hybrid RRF + rerank`) across 27 queries; cross-encoder reranking boosted **Hit@1 from 63% → 81%** and **MRR from 0.72 → 0.85** under **1.2s** latency.
- **Hallucination & Refusal Control:** Achieved **100% refusal accuracy (3/3)** on unanswerable queries with **zero false refusals** across 30 QA tests.
- **Automated Evaluation:** Audited with **RAGAS** (**Faithfulness: 1.00**, **Completeness: 0.95**, **Context Precision: 0.93**, **Answer Correctness: 0.77**) and documented scoring variance from small local judge models.

---

### 2. 🤖 Multi-Agent Research System — Autonomous LangGraph Pipeline
[![GitHub Repo](https://img.shields.io/badge/View_Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/rohitbedse/Multi-agent-research-system-main)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Tavily](https://img.shields.io/badge/Tavily_Search-2563EB?style=flat-square)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4B5563?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

> **Architecture:** `Tavily + BeautifulSoup` → `Search Agent` → `Reader Agent` → `Writer Agent` ⇄ `Critic Agent (Up to 2 Revisions)`

- **Stateful Orchestration:** Built a 4-agent workflow in **LangGraph** coordinating live web discovery, content extraction, synthesis, and quality review.
- **Self-Correction Loop:** Added conditional graph routing where the **Critic agent** scores draft quality and triggers up to **2 autonomous revision cycles** with actionable feedback surfaced in **Streamlit**.

---

### 3. 📈 YouTube Comment Sentiment Analysis — Full-Lifecycle MLOps
[![GitHub Repo](https://img.shields.io/badge/View_Repository-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/rohitbedse/yt-comment-sentiment-analysis)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![DVC](https://img.shields.io/badge/DVC-945DD6?style=flat-square&logo=dvc&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2_%26_S3-232F3E?style=flat-square&logo=amazonaws&logoColor=white)

> **Architecture:** `36K+ Comments` → `TF-IDF (1–3 n-grams) + SMOTE/RUS` → `LightGBM` → `MLflow & DVC` → `12+ Flask APIs` → `Chrome Extension`

- **Model Selection at Scale:** Benchmarked **8+ ML algorithms across 16 notebooks** on 36,000+ comments, tuning **LightGBM** to **83% accuracy** and **0.83 weighted F1** while logging **7+ runs in MLflow**.
- **Production Integration:** Served live sentiment predictions and analytics via a **12+ endpoint Flask REST API** consumed by a **Manifest V3 Chrome Extension**.

---

### ⚡ More Production Builds

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🧭 <a href="https://github.com/rohitbedse/LLM-Router-Hybrid-Multi-Model-Routing-System">LLM Router — Hybrid Multi-Model Routing</a></h4>
      <p>
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square" alt="Ollama" />
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      </p>
      <p>FastAPI router classifying queries into <strong>Chat, Reasoning, Coding & Vision</strong> using deterministic rules with local Ollama fallback.</p>
      <ul>
        <li><strong>96.88%</strong> hybrid routing accuracy (vs. 90.62% rules-only)</li>
        <li><strong>0.04 ms</strong> average rule-based routing latency</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🧬 <a href="https://huggingface.co/spaces/rohitbedse/text2sql-demo">SmolSQL — LoRA Fine-Tuned Text-to-SQL</a></h4>
      <p>
        <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" />
        <img src="https://img.shields.io/badge/LoRA-7C3AED?style=flat-square" alt="LoRA" />
        <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
      </p>
      <p>Fine-tuned <code>SmolLM2-135M-Instruct</code> on <strong>2,000 WikiSQL</strong> examples (Colab T4), merged weights, and deployed an interactive HF Space.</p>
      <ul>
        <li><strong>42% execution accuracy</strong> & <strong>32% exact match</strong> on 50 test queries</li>
        <li>Up from <strong>0%</strong> baseline accuracy under identical prompts</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🧰 Core Stack & Engineering Toolkit

<p>
  <strong>GenAI, Agents & Retrieval:</strong><br />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/LangGraph-0F172A?style=for-the-badge" alt="LangGraph" />
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/Ollama-111827?style=for-the-badge" alt="Ollama" />
  <img src="https://img.shields.io/badge/ChromaDB-FF6F00?style=for-the-badge" alt="ChromaDB" />
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge" alt="FAISS" />
  <img src="https://img.shields.io/badge/Pinecone-000000?style=for-the-badge" alt="Pinecone" />
  <img src="https://img.shields.io/badge/RAGAS%20%26%20LangSmith-0EA5E9?style=for-the-badge" alt="RAGAS & LangSmith" />
</p>

<p>
  <strong>Machine Learning, NLP & MLOps:</strong><br />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-Learn" />
  <img src="https://img.shields.io/badge/LightGBM-02569B?style=for-the-badge" alt="LightGBM" />
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" alt="MLflow" />
  <img src="https://img.shields.io/badge/DVC-945DD6?style=for-the-badge&logo=dvc&logoColor=white" alt="DVC" />
</p>

<p>
  <strong>Backend, Cloud & Infrastructure:</strong><br />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/AWS%20EC2%20%26%20S3-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

> **Also in my workflow:** Cross-Encoder Reranking · Tool Calling & Streaming · Guardrails · Regression Testing · Sentence Transformers · Claude Code · OpenAI Codex

---

## 📈 GitHub Pulse

<div align="center">
  <img height="170em" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=rohitbedse&theme=tokyonight" alt="Rohit Bedse GitHub Stats" />
  <img height="170em" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=rohitbedse&theme=tokyonight" alt="Top Languages" />
  <br /><br />
  <img src="https://streak-stats.demolab.com?user=rohitbedse&theme=tokyonight&hide_border=true" alt="Rohit Bedse GitHub Streak" />
</div>

---

<div align="center">

### 🤝 Hiring for AI / ML or GenAI Roles? Let's Talk.

**[🌐 Portfolio](https://rohitbedse.vercel.app)** &nbsp;·&nbsp; **[💼 LinkedIn](https://www.linkedin.com/in/rohit-bedse-086b86262)** &nbsp;·&nbsp; **[📧 rbedse81@gmail.com](mailto:rbedse81@gmail.com)** &nbsp;·&nbsp; **[📞 +91 8698533040](tel:+918698533040)**

</div>
