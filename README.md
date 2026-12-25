<div align="center">

# Hi, I'm Ali Dara 👋

### Full Stack, AI Systems & MLOps Engineer

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=7C3AED&center=true&vCenter=true&width=640&lines=Building+autonomous+tool-calling+agents;Shipping+production-grade+RAG+pipelines;Catching+data+drift+before+it+bites;Streaming+power+market+data+in+near+real+time;Turning+business+metrics+into+software" alt="Typing animation" />
</a>

<br/>

<a href="https://www.linkedin.com/in/ali-dara-sk/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://www.kaggle.com/alidara"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" /></a>
<a href="mailto:skalidara@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.notion.so/Sk-Ali-Dara-Developer-Resume-349f0db3c41f800eb21ddeb7ebe0386f"><img src="https://img.shields.io/badge/Resume-000000?style=for-the-badge&logo=notion&logoColor=white" alt="Resume" /></a>

<img src="https://img.shields.io/github/followers/danishdynamic?label=Followers&style=flat-square&logo=github" alt="Followers" />
<img src="https://img.shields.io/github/stars/danishdynamic?label=Stars&style=flat-square&logo=github" alt="Stars" />
<img src="https://img.shields.io/github/last-commit/danishdynamic/danishdynamic?label=Profile%20updated&style=flat-square" alt="Last updated" />

<br/><br/>

**[💡 About](#about)** · **[🚀 Projects](#projects)** · **[🎮 Break my pipeline](#play)** · **[🛠️ Stack](#stack)** · **[🌍 Open source](#oss)** · **[👾 Activity](#activity)**

</div>

---

<a name="about"></a>

## 💡 What I Do

I translate commercial strategy and growth metrics into resilient, production ready software.

```text
$ whoami
ali-dara

$ ls ./skills
agents/   rag/   mlops/   data-pipelines/   full-stack/

$ cat motto.txt
Ship it, monitor it, and know when it breaks.
```

---

<a name="projects"></a>

## 🚀 Featured Projects

> 👇 Click a project to open it.

<details open>
<summary><b>📰 FinPulse</b> : does this headline sound bullish or bearish?</summary>
<br/>

News for AAPL, MSFT, NVDA and TSLA, classified by **FinBERT** and served through a REST API and dashboard.

```mermaid
flowchart LR
    A[News every 15 min] --> B[Validate] --> C[Preprocess] --> D[FinBERT] --> E[(Storage)] --> F[FastAPI] --> G[Streamlit]
```

- Custom orchestration with task tracking, heartbeats, stale run detection and a retry queue
- MLflow tracking and a pipeline monitoring page
- Docker Compose deployment, automated tests in GitHub Actions

`Python` `FinBERT` `FastAPI` `Streamlit` `MLflow` `Docker`

[🔗 View repository](https://github.com/danishdynamic/finpulse-mlops)
</details>

<details open>
<summary><b>🧑‍💼 Attrition MLOps</b> : who might leave, and can the model be trusted?</summary>
<br/>

End to end employee attrition system on ~700k rows of synthetic data in 12 monthly batches, with drift and a broken schema injected on purpose.

```mermaid
flowchart LR
    A[Monthly batch] --> B{Pandera contract}
    B -- fail --> Q[Quarantine]
    B -- pass --> C[Drift checks] --> D[LightGBM + MLflow] --> E{Parity and regression gates} --> F[ONNX champion] --> G[Litestar API]
```

- Dagster partitions, Pandera data contracts, PSI and KS drift tests with Evidently reports
- Out of time validation (ROC AUC 0.835) and ONNX export with verified prediction parity
- Real time predictions with request tracing, latency logging and a web simulator

`Dagster` `Pandera` `Evidently` `MLflow` `ONNX` `Litestar`

[🔗 View repository](https://github.com/danishdynamic/attrition-mlops)
</details>

<details>
<summary><b>⚡ German Grid & Weather Telemetry</b> : the DE-LU power market in near real time</summary>
<br/>

- SMARD + Open-Meteo → Kafka → Spark → TimescaleDB → FastAPI → React
- Forecast error alerts, DST safe and tested

[🔗 View repository](https://github.com/danishdynamic/German-Grid-Weather-Telemetry-Platform)
</details>

<details>
<summary><b>🏥 Agentic Clinical Ops</b> : multi agent clinical operations backend</summary>
<br/>

- TypeScript, Google Gemini, LangGraph and MCP
- PostgreSQL, Redis, FHIR and openEHR

[🔗 View repository](https://github.com/danishdynamic/agentic-clinical-ops)
</details>

<details>
<summary><b>🌿 Climate Risk Underwriter & Green Bond Auditor</b> : talk to a financial terminal</summary>
<br/>

- Natural language climate intelligence and bond model interrogation
- Automated underwriting audits and portfolio hedging generation

[🔗 View repository](https://github.com/danishdynamic/Agentic-Climate-Risk-Asset-Underwriter-Green-Bond-Auditor)
</details>

<details>
<summary><b>🏎️ F1 Telemetry Platform</b> : race and lap analytics</summary>
<br/>

- Ingestion and batch transforms with Airflow and PySpark into PostgreSQL
- Session analytics served by FastAPI to a React dashboard

[🔗 View repository](https://github.com/danishdynamic/f1-telemetry-platform)
</details>

<details>
<summary><b>🧪 More from the lab</b></summary>
<br/>

- [Agentic Sustainability Platform](https://github.com/danishdynamic/Agentic-Sustainability-Intelligence-Platform): LangGraph agents and RAG with `pgvector`
- [Clinical EHR & FHIR Stack](https://github.com/danishdynamic/Clinical-Ehr-Fhir-Stack): healthcare interoperability with Next.js
- [Urban Heat Real Estate Pricing](https://github.com/danishdynamic/Urban-Heat-Island-Real-Estate-Asset-Pricing-Engine): geospatial climate risk and DCF models
</details>

---

<a name="play"></a>

## 🎮 Try to Break My Pipeline

Pick your sabotage, guess what happens, then click.

<details>
<summary>💣 Drop the <code>burnout_score</code> column from December's data</summary>
<br/>

🛑 **Blocked.** The data contract fails and the whole batch is quarantined.
</details>

<details>
<summary>🌊 Make everyone's overtime hours shift in October</summary>
<br/>

⚠️ **Flagged.** Drift tests raise a non blocking warning and an HTML report is generated.
</details>

<details>
<summary>🐌 Try to ship a model that scores worse than the champion</summary>
<br/>

🚫 **Rejected.** The regression gate keeps the current champion in place.
</details>

---

<a name="stack"></a>

## 🛠️ Tech Stack

<div align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,ts,nodejs,fastapi,django,nextjs,react,postgres,redis,docker,kubernetes,kafka,githubactions&perline=7" alt="Tech stack" />
  </a>
  <br/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/apachespark/apachespark-original.svg" width="48" height="48" alt="PySpark" title="PySpark" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/apacheairflow/apacheairflow-original.svg" width="48" height="48" alt="Apache Airflow" title="Apache Airflow" />
</div>

| Area | Tools |
|:--|:--|
| 🤖 AI & agents | LangGraph, LangChain, tool calling, MCP, hybrid RAG with `pgvector` |
| 🔁 MLOps | MLflow, Dagster, Evidently, Pandera, ONNX Runtime |
| ⚙️ Backend & frontend | FastAPI, Django, Express, TypeScript, React, Next.js |
| ☁️ Data & infra | PostgreSQL, Redis, Kafka, Spark, Airflow, Docker, Kubernetes, CI/CD |

---

<a name="oss"></a>

## 🌍 Open Source Contributions

<details>
<summary><b>Show contributions</b></summary>
<br/>

| Project | Contribution |
|:--|:--|
| [**Spiderpool**](https://github.com/spidernet-io/spiderpool) | Kubernetes IPAM networking and IP address management enhancements |
| [**OpenClimateFix**](https://github.com/openclimatefix) | Python tooling and data pipelines for solar energy forecasting |
| [**HFT-OrderBook**](https://github.com/Crypto-toolbox/HFT-Orderbook) | Proposed O(1) order cancellation via hash map indexing in a C order book |
| [**pygeoapi_k8s-manager**](https://github.com/52North/pygeoapi_k8s-manager) | Multi version Kubernetes CI/CD builds with tagged Docker Hub images |
</details>

---

<a name="activity"></a>

## 👾 Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/danishdynamic/danishdynamic/output/pacman-contribution-graph-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/danishdynamic/danishdynamic/output/pacman-contribution-graph.svg" />
  <img alt="Pac-Man contribution graph" src="https://raw.githubusercontent.com/danishdynamic/danishdynamic/output/pacman-contribution-graph.svg" />
</picture>

</div>
