# 🏗️ End-to-End Medallion Data Pipeline on Microsoft Fabric

![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-0078D4?logo=microsoft&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD8)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

A production-style data pipeline that ingests **[dataset name, e.g. HM Land Registry Price Paid data]**, cleans and models it through the **Medallion architecture (Bronze → Silver → Gold)**, and serves it to a **Power BI** report, all inside **Microsoft Fabric**.

> 🎥 **[Watch the 4-minute walkthrough](<video-link>)**  ·  📊 **[View the live Power BI report](<publish-to-web-link>)**

---

## 📌 Business problem

_[Two or three sentences. Example: "Estate agents and analysts need up-to-date, trustworthy views of UK property prices by region and property type. The raw government data arrives as large monthly files containing duplicates, corrections and inconsistent formats. This project turns it into a clean, query-ready star schema refreshed automatically every month."]_

---

## 🧭 Architecture

![Architecture diagram](docs/architecture.png)

```
 Sources                Bronze (raw)            Silver (clean)           Gold (business)          Serve
┌──────────┐  Copy    ┌──────────────┐  Spark  ┌───────────────┐  Spark  ┌────────────────┐  Direct  ┌──────────┐
│ CSV files├─────────►│ Lakehouse    ├────────►│ Delta tables  ├────────►│ Star schema    ├─────────►│ Power BI │
│ REST API │ Pipeline │ Files/ (raw) │ Notebook│ dedup, typed, │ Notebook│ fact + dims,   │  Lake    │ report   │
└──────────┘          └──────────────┘         │ validated     │         │ SCD Type 2     │          └──────────┘
                                               └───────────────┘         └────────────────┘
                     ◄──────────── Orchestrated by Fabric Data Factory master pipeline ────────────►
```

| Layer | Fabric item | Responsibility |
|---|---|---|
| **Bronze** | Data Factory pipeline → Lakehouse `Files/` | Land source data unchanged and add metadata (`_ingest_ts`, `_source_file`) |
| **Silver** | PySpark notebook → Delta tables | Enforce schema, cast types, deduplicate, apply data-quality rules, quarantine bad rows, incremental `MERGE` |
| **Gold** | PySpark / T-SQL → Delta tables | Star schema (`fact_sales`, `dim_date`, `dim_location`, `dim_property`), SCD Type 2 dimension, aggregates |
| **Serve** | Direct Lake semantic model → Power BI | Business KPIs and trends |

---

## ⭐ Key engineering features

- **Incremental loading** using a watermark table, so only new or changed data is processed
- **Metadata-driven ingestion**: a control table lists sources and one parameterised pipeline loops over them (`ForEach`)
- **Delta Lake `MERGE` upserts** for idempotent, re-runnable loads
- **SCD Type 2** on `[dimension name]` to preserve history
- **Data-quality framework**: null, range, uniqueness and referential checks, with failing rows sent to a quarantine table and results logged to `dq_results`
- **Orchestration & monitoring**: master pipeline, scheduled trigger, failure alerts, run audit log
- **CI/CD**: Fabric Git integration with GitHub, Dev → Prod promotion via [deployment pipelines / `fabric-cicd` + GitHub Actions]

---

## 📈 Results

| Metric | Value |
|---|---|
| Rows processed | _[e.g. 30M+]_ |
| Full pipeline runtime | _[e.g. 12 min on F2 capacity]_ |
| Incremental run runtime | _[e.g. 2 min]_ |
| Duplicate / invalid rows caught | _[e.g. 0.8%, quarantined]_ |
| Report refresh | _[e.g. Direct Lake, no import refresh needed]_ |

> Use only real numbers from your own runs. Interviewers will ask about them.

---

## 🖼️ Screenshots

| Pipeline run | Lineage view | Power BI report |
|---|---|---|
| ![](docs/pipeline-run.png) | ![](docs/lineage.png) | ![](docs/report.png) |

---

## 📂 Repository structure

```
fabric-medallion-pipeline/
├── pipelines/          # Data Factory pipeline definitions (synced via Fabric Git)
├── notebooks/
│   ├── 01_bronze_ingest.ipynb
│   ├── 02_silver_transform.ipynb
│   └── 03_gold_model.ipynb
├── sql/                # Warehouse / T-SQL scripts
├── config/             # Control & watermark table definitions
├── tests/              # Data-quality rules and unit tests
├── .github/workflows/  # CI/CD deployment workflow
├── docs/               # Architecture diagram and screenshots
└── README.md
```

---

## 🧠 Design decisions

- **Why Medallion?** It separates raw, cleaned and business-ready data, so any layer can be reprocessed without re-ingesting from the source.
- **Why Delta `MERGE` instead of overwrite?** Loads stay idempotent and efficient, and Delta time travel keeps an audit history.
- **Why Direct Lake?** Power BI reads Delta tables directly, so there's no duplicate import model and no scheduled dataset refresh.
- _[Add one decision specific to your build, e.g. partitioning strategy, how you handled late-arriving data.]_

---

## ▶️ How to run it

1. Create a Fabric workspace on a capacity (Trial or F2+).
2. Connect the workspace to this repo via **Workspace settings → Git integration**.
3. Create a Lakehouse named `lh_medallion` and run `config/setup.sql` / `notebooks/00_setup.ipynb`.
4. Run the `pl_master` pipeline.
5. Open the `Medallion Report` in Power BI.

---

## 🔮 Future improvements

- Real-time branch: Eventstream → Eventhouse (KQL) for streaming data
- Great Expectations / custom DQ dashboard
- Cost and performance tuning (V-Order, partitioning, `OPTIMIZE` / `VACUUM` schedules)

---

## 👤 Author

**Nuranga Bandara**, Data Engineer · MSc Data Analytics (Distinction)
[LinkedIn](https://www.linkedin.com/in/<your-profile>) · [Email](mailto:<your-email>)
