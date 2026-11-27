<!-- ═══════════════════════════ HEADER ═══════════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0f2027,50:203a43,100:2c5364&text=Churnika%20Marappa%20Reddy&fontColor=e0f7fa&fontSize=42&fontAlignY=38&desc=raw%20data%20%E2%86%92%20trusted%20pipelines%20%E2%86%92%20decisions&descAlignY=58&descSize=18&animation=fadeIn" width="100%"/>
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3000&pause=800&color=4DD0E1&center=true&vCenter=true&width=640&lines=Data+Engineer+%C2%B7+Software+Engineer+%C2%B7+ML+Builder;Idempotent+loads.+Quality+gates.+Honest+evals.;Airflow+%2B+Spark+%2B+Iceberg+%2B+Snowflake;MS+Data+Science+%40+University+at+Buffalo;Open+to+Data+Engineering+roles+across+the+US" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://churnika67.github.io"><img src="https://img.shields.io/badge/portfolio-churnika67.github.io-0f2027?style=flat-square&logo=githubpages&logoColor=4DD0E1"/></a>
  <a href="https://linkedin.com/in/churnika"><img src="https://img.shields.io/badge/linkedin-in%2Fchurnika-0f2027?style=flat-square&logo=linkedin&logoColor=4DD0E1"/></a>
  <a href="mailto:churnika@buffalo.edu"><img src="https://img.shields.io/badge/email-churnika%40buffalo.edu-0f2027?style=flat-square&logo=gmail&logoColor=4DD0E1"/></a>
  <img src="https://komarev.com/ghpvc/?username=churnika67&style=flat-square&color=2c5364&label=profile+views"/>
</p>

---

## 🥉 `bronze` · raw — who I am

```sql
-- every good pipeline starts by knowing its source
SELECT *
FROM   engineers
WHERE  handle = 'churnika67';
```

| field | value |
|:--|:--|
| `name` | Churnika Marappa Reddy |
| `studying` | MS Data Science @ **University at Buffalo, SUNY** · grad May 2027 |
| `working_on` | Software Engineering Intern @ **Product Manager Accelerator** (backend + ML integration, PMA Apply) |
| `researching` | Generative handwriting recognition @ **UB** |
| `obsessed_with` | idempotency, write-audit-publish, tests that check the math, evals that admit their sample size |
| `looking_for` | **Data Engineer** roles (also SWE / ML) · anywhere in the US |
| `status` | ✅ `OK` — 1 row returned |

---

## 🥈 `silver` · validated — how I build

```mermaid
flowchart LR
    A[📥 Ingest<br/>Airflow · Snowflake streams<br/>SHA-256 fingerprints] --> B{🛡️ Audit<br/>write-audit-publish<br/>dedup · quarantine}
    B -- pass --> C[⚙️ Transform<br/>Spark · Iceberg · SQL]
    B -- fail --> Q[(🚧 quarantine<br/>+ ingestion log)]
    C --> D[🧠 Model<br/>PyTorch · LightGBM · RAG]
    D --> E[🚀 Serve<br/>FastAPI · Streamlit · ONNX]
    E -.feedback.-> A
```

<table>
<tr>
<td valign="top" width="25%">

**🗄️ data**

<img src="https://skillicons.dev/icons?i=postgres,aws,sqlite&theme=dark"/><br/>
`Airflow` `Spark` `Iceberg`<br/>`Snowflake` `SQL` `Docker`

</td>
<td valign="top" width="25%">

**🧠 ml / ai**

<img src="https://skillicons.dev/icons?i=pytorch,sklearn,opencv&theme=dark"/><br/>
`LightGBM` `Optuna` `ONNX`<br/>`RAG` `Qdrant` `TruLens`

</td>
<td valign="top" width="25%">

**⚙️ backend**

<img src="https://skillicons.dev/icons?i=fastapi,dotnet,java&theme=dark"/><br/>
`FastAPI` `ASP.NET Core`<br/>`EF Core` `REST`

</td>
<td valign="top" width="25%">

**💻 languages**

<img src="https://skillicons.dev/icons?i=python,cpp,ts&theme=dark"/><br/>
`Python` `Java` `C#`<br/>`C/C++` `TypeScript` `SQL`

</td>
</tr>
</table>

---

## 🥇 `gold` · served — what I've shipped

> Every number below comes from the project's own README, test suite or eval run.

<table>
<tr>
<td width="50%" valign="top">

### 🚲 [Citi Bike Demand Pipeline](https://github.com/churnika67/citibike-demand-prediction-pipeline-DataEngineer)
Medallion lakehouse with write-audit-publish gates, idempotent ingestion and **5 Airflow DAGs**, feeding a cost-sensitive demand model.

**`−50.9%`** operational penalty vs. naïve baseline

`Airflow` `Spark` `Iceberg` `LightGBM` `Postgres`

</td>
<td width="50%" valign="top">

### 📄 [FilingIQ](https://github.com/churnika67/filingiq)
Incremental 10-K ingestion into Snowflake: streams, gated tasks, per-file error isolation, chunk dedup, and a RAG chatbot on top.

**`0.81`** context relevance (TruLens)

`Snowflake` `Python UDFs` `SQL` `Streamlit`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🩺 [CareFlow AI](https://github.com/churnika67/careflow-ai)
Evidence-grounded agentic healthcare platform: CMS policy RAG over synthetic FHIR and claims workflows, with human-in-the-loop review.

**`HITL`** review + built-in evaluation

`FastAPI` `Next.js` `Qdrant` `FHIR`

</td>
<td width="50%" valign="top">

### 🫄 [FetalScan](https://github.com/churnika67/fetalscan)
Fetal ultrasound plane classification and automated head-circumference measurement, exported to ONNX for real-time inference.

**`93.1%`** accuracy · **`0.961`** Dice · **`~300`** fps

`PyTorch` `U-Net` `OpenCV` `ONNX`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 💳 [LedgerGuard](https://github.com/churnika67/ledgerguard)
Event-driven payments ledger that provably never double-charges, loses or creates money.

**`0`** double charges, by design

`Java` `event-driven`

</td>
<td width="50%" valign="top">

### 🏭 [FactorySim](https://github.com/churnika67/factorysim)
Discrete-event production-line simulator for what-if analysis, checked against M/M/1 and Erlang C queueing theory.

**`39`** tests · Little's law within **`3%`**

`Python` `SimPy` `Monte Carlo`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛰️ [NavTrack](https://github.com/churnika67/navtrack)
Heap-free NMEA GPS parser in C with a C++ Kalman smoother, tested under Valgrind and sanitizers.

**`29% → 3.7%`** track-length error

`C99` `C++17` `CMake` `Kalman`

</td>
<td width="50%" valign="top">

### 🔧 [WorkOrderHub](https://github.com/churnika67/workorderhub)
Maintenance work-order API with a two-heap priority dispatcher and SQL backlog reports.

**`30`** xUnit tests · CI on every push

`C#` `ASP.NET Core 8` `EF Core`

</td>
</tr>
</table>

<p align="center"><sub>more in <a href="https://github.com/churnika67?tab=repositories">repositories</a> → Evently · Cognitive Stress Identification · Telco Churn · Weather App</sub></p>

---

## 📊 `monitoring` · pipeline health

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=churnika67&show_icons=true&hide_border=true&bg_color=0f2027&title_color=4DD0E1&icon_color=4DD0E1&text_color=e0f7fa&count_private=true" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=churnika67&layout=compact&hide_border=true&bg_color=0f2027&title_color=4DD0E1&text_color=e0f7fa" />
</p>

<p align="center">
  <img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=churnika67&bg_color=0f2027&color=e0f7fa&line=4DD0E1&point=ffffff&area=true&area_color=2c5364&hide_border=true&custom_title=commit%20throughput" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/churnika67/churnika67/output/github-contribution-grid-snake-dark.svg" width="95%"/>
</p>

---

## 🛠️ `backlog` · currently running

```yaml
jobs:
  - name: pma-apply          # backend + ML integration @ Product Manager Accelerator
    status: running
  - name: handwriting-gen    # research @ UB
    status: running
  - name: careflow-ai        # next stages in progress
    status: running
  - name: filingiq-eval      # full 3-config chunking comparison
    status: queued
```

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:2c5364,50:203a43,100:0f2027&text=a%20model%20alone%20doesn't%20create%20value%20%E2%80%94%20a%20reliable%20pipeline%20does&fontSize=16&fontColor=e0f7fa&fontAlignY=72" width="100%"/>
</p>
