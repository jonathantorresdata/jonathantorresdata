<div align="center">

### Hi, I'm Jonathan: Data Engineer in Valencia, Spain

**I turn raw data into decisions a business can trust:** pipelines built end to end, every number tested, every design choice documented. See the projects as [business cases](https://jonathantorresdata.github.io/).

[![Portfolio](https://img.shields.io/badge/Portfolio-jonathantorresdata.github.io-161513?style=for-the-badge&logo=githubpages&logoColor=white)](https://jonathantorresdata.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-jonathan--torres--rosas-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jonathan-torres-rosas)
[![Email](https://img.shields.io/badge/Email-jonathan.torres.data@gmail.com-8a6a45?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jonathan.torres.data@gmail.com)

![SQL](https://img.shields.io/badge/SQL-161513?style=flat-square&logo=postgresql&logoColor=e9e0d0)
![Python](https://img.shields.io/badge/Python-161513?style=flat-square&logo=python&logoColor=e9e0d0)
![dbt](https://img.shields.io/badge/dbt-161513?style=flat-square&logo=dbt&logoColor=e9e0d0)
![Azure](https://img.shields.io/badge/Azure-161513?style=flat-square&logo=microsoftazure&logoColor=e9e0d0)
![Databricks](https://img.shields.io/badge/Databricks-161513?style=flat-square&logo=databricks&logoColor=e9e0d0)
![Airflow](https://img.shields.io/badge/Airflow-161513?style=flat-square&logo=apacheairflow&logoColor=e9e0d0)
![Terraform](https://img.shields.io/badge/Terraform-161513?style=flat-square&logo=terraform&logoColor=e9e0d0)
![DuckDB](https://img.shields.io/badge/DuckDB-161513?style=flat-square&logo=duckdb&logoColor=e9e0d0)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-161513?style=flat-square&logo=githubactions&logoColor=e9e0d0)
![Power BI](https://img.shields.io/badge/Power_BI-161513?style=flat-square&logo=powerbi&logoColor=e9e0d0)

</div>

---

#### Projects

| | Project | What it shows | Result |
|---|---|---|---|
| ⭐ | [**E-commerce Data Pipeline**](https://github.com/jonathantorresdata/ecommerce-data-pipeline) | 100,000 real orders replayed as a live store on **Azure**: Data Lake, **Databricks** (Unity Catalog), **dbt** with 39 tests and incremental merge, **Data Factory** daily schedule, **Terraform**, Power BI | Late deliveries drop reviews from 4.28★ to 2.55★ |
| 🏗️ | [**Spain Data Pipelines**](https://github.com/jonathantorresdata/spain-data-pipelines) | One reusable architecture for Spanish open data: Python extract → bronze → **dbt** silver/gold star schemas → tests → CI, with the Azure platform as a shared **Terraform** module | Jaén led the 12-month fall in unemployment (−13.1%) |
| ⚡ | [**Spain Grid Pulse**](https://github.com/jonathantorresdata/spain-grid-pulse) | Daily pipeline over the Red Eléctrica and Open-Meteo APIs: incremental, idempotent extraction with retries, **dbt + DuckDB**, a public page rebuilt every morning | ≥60% renewables: 33.5 €/MWh vs 127.2 below 40% · [live](https://jonathantorresdata.github.io/spain-grid-pulse/) |
| 🌀 | [**Grid Pulse on Airflow**](https://github.com/jonathantorresdata/grid-pulse-airflow) | **Apache Airflow 3**: DAGs linked by assets, dynamic task mapping, dbt as a quality gate, retries, alerts and DAG tests in CI | A real failure caught, retried and diagnosed |
| 📡 | [**Wiki Stream Pulse**](https://github.com/jonathantorresdata/wiki-stream-pulse) | **Streaming** from the live Wikimedia event stream (Kafka underneath): checkpoints, micro-batches, at-least-once delivery with deduplication, event-time windows | Restarted with no data loss · [live](https://jonathantorresdata.github.io/wiki-stream-pulse/) |
| ⛽ | [**Fuel Price History**](https://github.com/jonathantorresdata/fuel-price-history) | ~11,500 Spanish petrol stations: **SCD type 2** with gaps and islands, **change data capture** from daily snapshots, reconciliation tests | The brand moves diesel prices 16× more than the weekday · [live](https://jonathantorresdata.github.io/fuel-price-history/) |
| 📊 | [**Olist SQL Analytics**](https://github.com/jonathantorresdata/olist-sql-analytics) | Six business questions in **SQL**: cohorts, RFM, Pareto, delays vs reviews, logistics by state; tests that enforce business rules | Bad reviews: 9% early → 80% when 8+ days late |

#### How I build

```
 ingest      raw         model           test           schedule        infra         serve
 extract ──► bronze ──► silver/gold ──► data tests ──► orchestration   Terraform     dashboards
 APIs,       exact      dbt, star       block bad      ADF, Airflow,   create and    and live
 files,      copy       schemas         data           GitHub Actions  destroy       pages
 streams                                                               the platform
```

- Know the data before modelling it: grain, keys, gaps.
- Nothing is deleted silently: issues are fixed or flagged, and documented.
- Every pipeline is idempotent, tested in CI and documented with decision records.

<div align="center">

*Background in BI (Power BI, Excel): I design data for the people who will use it.*

</div>
