# Credit Risk AI Agent & Predictive Recovery Pipeline

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/AI-RAG%20%7C%20LangChain%20%7C%20OpenAI-green)]()
[![Domain](https://img.shields.io/badge/Domain-Credit%20Risk%20%26%20Analytics-orange)]()

## 📌 Executive Summary
An end-to-end Machine Learning and Generative AI system designed for fintechs and financial institutions to optimize debt recovery, reduce Non-Performing Loans (NPL), and automate collection strategies. 

The pipeline segments delinquent portfolios using predictive modeling (**Propensity to Pay**) and deploys a real-time **Voice/Text AI Agent powered by RAG (Retrieval-Augmented Generation)** to negotiate refinancing agreements based on strict corporate credit policies.

---

## 🏗️ Architecture & Data Flow
[Delinquent Loans Data] ➔ [XGBoost Propensity Model] ➔ [Decision Engine]
📑
[Restructuring Policy RAG] ➔ [Voice/Text AI Agent] ➔ [Automated Verification (SQL)]


1. **Portfolio Analytics & Scoring:** Historical credit data is ingested and processed to calculate Days Past Due (DPD), Roll Rates, and predict payment likelihood.
2. **Decision Engine:** High-risk / high-propensity accounts are prioritized for automated AI intervention.
3. **RAG-Powered Negotiation Agent:** The AI agent retrieves dynamic refinancing rules (discounts, installment plans) and conducts compliant negotiations with borrowers.
4. **Execution & Audit:** Payments are validated against collection accounts, updating loan status in real-time.

---

## 🛠️ Tech Stack & Key Concepts

* **Languages & Core:** Python (pandas, numpy, scikit-learn)
* **Predictive Modeling:** XGBoost, LightGBM (Propensity to Pay & Risk Scoring)
* **Generative AI & RAG:** OpenAI API / LangChain, Vector Database (ChromaDB / Qdrant)
* **Database & Querying:** PostgreSQL / SQL (Window functions, DPD aggregations)
* **Metrics & Evaluation:** Recovery Rate, Roll Rate Reduction, RAG Faithfulness (RAGAS framework)

---

## 📊 Business Impact & Key Metrics

* **Cost-to-Collect Reduction:** Automates first-touch and mid-stage collections at a fraction of traditional call-center costs.
* **NPL Prevention:** Early identification of high-risk accounts to intervene before 90+ DPD.
* **Policy Compliance:** Ensures 100% adherence to financial regulatory standards and internal credit policy limits.

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/Credit-Risk-AI-Agent-Pipeline.git](https://github.com/your-username/Credit-Risk-AI-Agent-Pipeline.git)

    Install dependencies:
    Bash

    pip install -r requirements.txt

    Run the pipeline:
    Bash

    python main.py
