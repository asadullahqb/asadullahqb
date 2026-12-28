<a href="https://asadullahqb.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Asadullah Qamar Bhatti — MLOps, Applied ML & Agentic Systems" src="./assets/header-light.svg" width="100%" />
  </picture>
</a>

[Portfolio](https://asadullahqb.github.io) · [LinkedIn](https://www.linkedin.com/in/aqb16) · [Email](mailto:asadullah.q.bhatti@gmail.com)

I build closed-loop ML serving pipelines, credit risk models, RAG and agentic workflows, and quantization audits for multimodal vision models. Everything linked below is public code or a live browser demo.

### Selected Work

| Repository | Links | Summary |
| :--- | :--- | :--- |
| **vlm-quant-lab** | [Source](https://github.com/asadullahqb/vlm-quant-lab) | Benchmarks 7 precision regimes (`FP32`, `FP16`, `INT8`, `INT4`, mixed) on `ViLT-B32` / `VQAv2-small`: forward-hook excess kurtosis profiling (`≥ 500` on layers `6–9`), `+52.22 pp` INT4/FP16 recovery (`12.22% → 64.44%`, `3.50×`), and slice-aware release gates passing `INT8 Per-Channel` (`69.44%`, `3.27×`). |
| **loan-repayment-challenge** | [Live Simulator](https://asadullahqb.github.io/loan-repayment-challenge/) · [Source](https://github.com/asadullahqb/loan-repayment-challenge) | Probability-of-default underwriting pipeline (`LightGBM`, `XGBoost`, logistic scorecard `AUC 0.706`) with an interactive GitHub Pages scorecard and profitability backtest. |
| **mlops-model-lifecycle** | [Source](https://github.com/asadullahqb/mlops-model-lifecycle) | Self-contained closed-loop ML lifecycle: `FastAPI` serving, scheduled data refresh, `R²` and `PSI` drift detection, automated retraining, atomic model registry promotion, `Docker`, and CI. |
| **retail-agentic-demo-hub** | [Live Demo](https://retail-agentic-demo-hub.vercel.app) · [Source](https://github.com/asadullahqb/retail-agentic-demo-hub) | Three synthetic browser-only workflows (`/offers`, `/store-ops`, `/promo-graph`) built with React and TypeScript demonstrating consent guardrails, shift planning, and entity-graph triage. |
| **oral-vqa-slr** | [Source](https://github.com/asadullahqb/oral-vqa-slr) | Supplementary material for a PRISMA 2020 systematic review submitted to *Computer Methods and Programs in Biomedicine* (Elsevier, 2026): `451` screened records, `28` included studies, QUADAS-2 audit. |
| **Sovereign-AI-Proof-of-Concept** | [Source](https://github.com/asadullahqb/Sovereign-AI-Proof-of-Concept) | PDF ingestion, hybrid `ChromaDB` vector store, `LangChain`, dual `OpenAI / Azure OpenAI` routing, Plotly analytics, and `Streamlit` UI. |
| **TelcoMLOpsPOC** | [Source](https://github.com/asadullahqb/TelcoMLOpsPOC) | Customer churn pipeline using Azure ML SDK v2, `LightGBM`, `MLflow`, managed online endpoints, and GitHub Actions CI/CD. |
| **expense-categorizer-mlops** | [Source](https://github.com/asadullahqb/expense-categorizer-mlops) | OneDrive / Microsoft Graph ingestion, rule + ML + LLM transaction categorization, `Prefect`, `MLflow`, `FastAPI`, `Docker`, and Azure CI/CD. |
| **Lattice** | [Live App](https://project-315nd.vercel.app) · [Source](https://github.com/asadullahqb/Lattice) | Resume and job matcher built with React 18, TypeScript, Tailwind CSS, OpenAI scoring, optional Supabase storage, and Vercel serverless endpoints. |

### Core Stack

- **MLOps & Cloud** — AWS, Azure ML, Docker, Kubernetes, MLflow, GitHub Actions, Databricks, Prefect
- **LLM / RAG** — LangGraph, LangChain, ChromaDB, OpenAI, Azure OpenAI, Pydantic
- **ML & Vision** — PyTorch 2, HuggingFace Transformers, LightGBM, XGBoost, scikit-learn, INT8 PTQ
- **Serving & Web** — Python, SQL, FastAPI, TypeScript, React, Streamlit, Flutter

<details>
<summary>More public repositories (10)</summary>

| Repository | Focus |
| :--- | :--- |
| [SEEK-Case-Study](https://github.com/asadullahqb/SEEK-Case-Study) | Zero-applicant risk (`XGBoost`), liquidity forecasting, and semantic matching (`HuggingFace`, `Streamlit`). |
| [medical-scribe-assistant](https://github.com/asadullahqb/medical-scribe-assistant) | Browser speech-to-text paired with Qwen LLM SOAP clinical-note generation (`Node.js` PWA). |
| [technical-assessment-submission-aqb](https://github.com/asadullahqb/technical-assessment-submission-aqb) | Pydantic JSON validator, local `ChromaDB` RAG, and DeepSeek multilingual summarizer (`Streamlit`). |
| [CLIP_Demo](https://github.com/asadullahqb/CLIP_Demo) | Zero-shot image classification with `openai/clip-vit-base-patch32` (`PyTorch`, `Transformers`, `Streamlit`). |
| [open-science-challenge](https://github.com/asadullahqb/open-science-challenge) | Urban Heat Islands geospatial ML challenge: feature engineering, `XGBoost`, genetic-algorithm selection. |
| [project-aries](https://github.com/asadullahqb/project-aries) | Time-series stock prediction and backtesting (`LSTM`/`BiLSTM`, `XGBoost`). |
| [TwoSumProblem](https://github.com/asadullahqb/TwoSumProblem) | Two Sum across `O(n²)`, `O(n)`, and `O(√n)` using quantum Grover search. |
| [gdp-and-crime-project](https://github.com/asadullahqb/gdp-and-crime-project) | District-level crime regression and clustering from socio-economic features (`scikit-learn`). |
| [acepack-site](https://github.com/asadullahqb/acepack-site) | Static HTML/CSS/JS site repository. |
| [Laptop-Automation](https://github.com/asadullahqb/Laptop-Automation) | Small `pyautogui` utility to keep a Colab browser session active. |

</details>
