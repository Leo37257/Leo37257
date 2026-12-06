### Hi, I'm Jiawei (Leo) Liu

MS in Applied Data Science, University of Chicago (December 2026). I build data pipelines, machine learning systems
and LLM applications. I like results that can be traced back to the data and code that produced them, and that hold
up on data they were not tuned on.

**Focus:** data engineering · ML pipelines and MLOps · LLM applications (RAG, agents) · NLP

#### Projects

| Project | What it does | Built with |
|---|---|---|
| [Agentic-Voice-to-Voice-AI-Assistant](https://github.com/Leo37257/Agentic-Voice-to-Voice-AI-Assistant) | Agent and integration lead in a team of 5. A voice shopping assistant: speech in, a LangGraph agent that searches a private catalog through an MCP server, cited answers spoken back. I co-designed the four-agent graph with a teammate, built the MCP client, price reconciliation, guardrails and prompts, and ran the evaluation. 46 of 48 test scenarios pass; speech recognition WER 5.1%. | LangGraph, MCP, Chroma, ElevenLabs, Streamlit |
| [F1-Pit-Stop-Prediction](https://github.com/Leo37257/F1-Pit-Stop-Prediction) | Team lead. Predicts whether a driver pits on the next lap: AutoML training, a FastAPI service with a race dashboard ([live demo](https://f1-pit-predictor-6u64.onrender.com/)), and drift monitoring. Macro-F1 0.801. | FLAML, MLflow, FastAPI, React, Airflow, Evidently |
| [ads-rag-bot](https://github.com/Leo37257/ads-rag-bot) | Answers questions about the UChicago MS-ADS program from its website, with citations ([live demo](https://ads-rag-bot-ehpw26px7np6vtec973m8y.streamlit.app/)). Hybrid search (BGE + FAISS and BM25) with a cross-encoder rerank. Tested on 23 held-out questions as well as the 15 it was tuned on: Hit@6 falls from 1.00 to 0.70, and the reranker drops passages that hybrid search had found. | FAISS, BM25, fastembed, Streamlit, OpenAI |
| [athletes-mlops-pipeline](https://github.com/Leo37257/athletes-mlops-pipeline) | One Airflow DAG takes 423K CrossFit athlete records from a DVC-tracked file through dbt, Feast and MLflow to an Evidently drift report. Every training run records the exact data and code versions behind it. | Airflow, dbt, DuckDB, Feast, MLflow, DVC, Evidently, Docker |
| [NLP_AI_news_sentiment](https://github.com/Leo37257/NLP_AI_news_sentiment) | Which industries does AI news cover, and how positively? BERTopic on 115K articles (topic coherence 0.163 → 0.228 NPMI against TF-IDF + K-Means) and a fine-tuned RoBERTa sentiment model (82.3% test accuracy). | BERTopic, RoBERTa, spaCy, PyTorch |
| [nyc-yellow-taxi-analytics](https://github.com/Leo37257/nyc-yellow-taxi-analytics) | Team lead. 58.9M taxi trips joined with hourly weather on GCP Dataproc, then fare regression (RMSE 3.667 → 2.141) and tip-rate classification. | PySpark, Spark MLlib, GCP Dataproc |
| [us-natural-gas-demand-forecasting](https://github.com/Leo37257/us-natural-gas-demand-forecasting) | Re-tests a course project's model ranking with rolling-origin cross-validation. The model that won the single holdout drops to second. | R, forecast |

#### Experience

- **Power Kiosk** (UChicago capstone, 2026 –) · building the Rate Agent of a multi-agent system that writes daily
  market briefings for energy brokers. Client project, so the code is private.
- **NeuroMuse**, generative AI music startup (Software Engineer Intern, summer 2026) · ingestion pipelines for a 1M+
  item music dataset drawn from 30 sources, and a DynamoDB index audit that cut write cost on AWS.
- **Capgemini**, Shanghai (Data Scientist Intern, summer 2025) · extracting automotive parts from car-review text with
  open-source LLMs.

#### Tools

- **Languages:** Python · SQL · R
- **Data:** PySpark · dbt · Airflow · DuckDB · DVC
- **ML and MLOps:** PyTorch · Hugging Face · scikit-learn · MLflow · Feast · Evidently
- **LLM applications:** LangGraph · MCP · FAISS · Chroma · OpenAI API
- **Serving and cloud:** Docker · FastAPI · Streamlit · GCP · AWS

#### Education

MS Applied Data Science, University of Chicago (Dec 2026) · BSc Mathematics & Business, University of Edinburgh (2025)

[LinkedIn](https://www.linkedin.com/in/jiawei-liu-6637122a1/)
