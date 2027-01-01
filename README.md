# Uichan Lee

UC Berkeley Data Science (`Dec 2026`) · Incoming Semiconductor Engineer at Samsung Electronics DS (`Spring 2027`).  
Applied machine learning, from forecasting pipelines to LLM fine-tuning and agentic systems.

[uichan-lee.github.io](https://uichan-lee.github.io/) · [Resume (PDF)](https://uichan-lee.github.io/assets/UichanLee_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/uichan-lee/) · [Email](mailto:rickylee7185@gmail.com)

---

## Selected Work

| Project | Overview |
| :--- | :--- |
| **KR Agriculture Market AI** `2026`<br>[Case Study](https://uichan-lee.github.io/work/kr-agriculture-market-ai/) | Checksum-verified wholesale agricultural price forecasting pipeline (2024–2026; 1,014 snapshots, 5,273 rows) with a **10.03% backtest WAPE** (−10.71% MAE vs. naive). An unattended GitHub Actions collector scores live forecasts in an immutable SQLite ledger (**13.08% WAPE** over 28 forecasts as of December 28, 2026), with a Streamlit purchasing simulator and **323** offline tests.<br><br>`Python` `SQLite` `Pandas` `Streamlit` `GitHub Actions` `pytest` |
| **Market Briefing** `2026`<br>[Case Study](https://uichan-lee.github.io/work/market-briefing/) | KR/US equity briefing pipeline that computes reproducible directional ratings for 31 Korean tickers from weighted, normalized features. LLMs score news articles but never set the rating. Published **81** automated briefings through GitHub Actions (Aug – Oct 2026), backed by **1,867** automated tests and pre-registered evaluation criteria.<br><br>`Python` `Pandas` `pykrx` `LiteLLM` `GitHub Actions` |
| **Staffing Impact Analysis** `2025`<br>[Repository](https://github.com/uichan-lee/dd-staffing) · [Case Study](https://uichan-lee.github.io/work/dd-staffing/) · [Poster](https://uichan-lee.github.io/assets/dd-staffing-poster.pdf) | UC Berkeley Data Discovery × Ten Strands research by a team of three. Modeled environmental literacy scores across **937 California school districts** with ordered probit models and Average Marginal Effects (AME). The 17 districts with a Whole-System Coordinator had a **59.5 percentage point** higher modeled probability of an upper-half score (an association, not a causal estimate).<br><br>`Python` `statsmodels` `Scikit-learn` `Pandas` `Matplotlib` |
| **AI Career-to-Project Orchestrator** `2026`<br>[Repository](https://github.com/crunchy-child/AI-Career-to-Project-Orchestrator) · [Case Study](https://uichan-lee.github.io/work/career-orchestrator/) | Two-person prototype that compares a pasted resume with a job description. A LangGraph resume-analysis agent uses two LangChain parsing tools with Pydantic v2 validation, alongside a Dockerized FastAPI backend and a React (TypeScript) frontend.<br><br>`LangGraph` `Pydantic v2` `FastAPI` `React` `Docker` |
| **Agent-to-Agent (A2A) Communication** `2025`<br>[Repository](https://github.com/uichan-lee/agent-to-agent) · [Case Study](https://uichan-lee.github.io/work/agent-to-agent/) | Demo of the A2A protocol in which a Google ADK parent agent delegates questions to a LangGraph agent and a second ADK agent over HTTP with JSON-RPC 2.0. Each remote agent publishes an Agent Card (`/.well-known/agent-card.json`) with its address and skills.<br><br>`Google ADK` `LangGraph` `JSON-RPC 2.0` `FastAPI` |

---

## Technical Stack

| Area | Tools |
| :--- | :--- |
| **Languages** | Python, SQL (PostgreSQL, SQLite), Java, R, C++ |
| **ML & Statistics** | PyTorch, Scikit-learn, XGBoost, statsmodels, SHAP, Pandas, NumPy, Matplotlib |
| **LLMs & Agents** | LangGraph, LangChain, Google ADK, LiteLLM, Pydantic, FastAPI |
| **Infrastructure** | Git, GitHub Actions, Docker, Streamlit, MongoDB |

---

## More

Full case studies, interactive labs, experience, and technical notes are on **[uichan-lee.github.io](https://uichan-lee.github.io/)**.

<a href="https://uichan-lee.github.io/">
  <img src="https://uichan-lee.github.io/assets/og-image.jpg" alt="Uichan Lee — uichan-lee.github.io" width="600" />
</a>
