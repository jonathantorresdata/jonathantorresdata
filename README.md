<a href="https://jonathantorresdata.github.io/"><img src="assets/banner.png" alt="Jonathan Torres Rosas, Data Engineer in Valencia: I turn raw data into decisions a business can trust" width="100%"></a>

<div align="center">

**[Portfolio](https://jonathantorresdata.github.io/)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/jonathan-torres-rosas)** &nbsp;·&nbsp; **[Email](mailto:jonathan.torres.data@gmail.com)** &nbsp;·&nbsp; **[CV (PDF)](https://jonathantorresdata.github.io/cv/Jonathan_Torres_Rosas_CV.pdf)**

Pipelines built end to end, every number tested, every design choice documented.

</div>

---

#### Projects

| | Project | What it shows | Result |
|---|---|---|---|
| `01` | [**E-commerce Data Pipeline**](https://github.com/jonathantorresdata/ecommerce-data-pipeline) | 100,000 real orders replayed as a live store on **Azure**: Data Lake, **Databricks** (Unity Catalog), **dbt** with 39 tests and incremental merge, **Data Factory** daily schedule, **Terraform**, Power BI | Late deliveries drop reviews from 4.28★ to 2.55★ |
| `02` | [**Spain Data Pipelines**](https://github.com/jonathantorresdata/spain-data-pipelines) | One reusable architecture for Spanish open data: Python extract → bronze → **dbt** silver/gold star schemas → tests → CI, with the Azure platform as a shared **Terraform** module | Jaén led the 12-month fall in unemployment (−13.1%) |
| `03` | [**Spain Grid Pulse**](https://github.com/jonathantorresdata/spain-grid-pulse) | Daily pipeline over the Red Eléctrica and Open-Meteo APIs: incremental, idempotent extraction with retries, **dbt + DuckDB**, a public page rebuilt every morning | ≥60% renewables: 33.5 €/MWh vs 127.2 below 40% · [live](https://jonathantorresdata.github.io/spain-grid-pulse/) |
| `04` | [**Grid Pulse on Airflow**](https://github.com/jonathantorresdata/grid-pulse-airflow) | **Apache Airflow 3**: DAGs linked by assets, dynamic task mapping, dbt as a quality gate, retries, alerts and DAG tests in CI | A real failure caught, retried and diagnosed |
| `05` | [**Wiki Stream Pulse**](https://github.com/jonathantorresdata/wiki-stream-pulse) | **Streaming** from the live Wikimedia event stream (Kafka underneath): checkpoints, micro-batches, at-least-once delivery with deduplication, event-time windows | Restarted with no data loss · [live](https://jonathantorresdata.github.io/wiki-stream-pulse/) |
| `06` | [**Fuel Price History**](https://github.com/jonathantorresdata/fuel-price-history) | ~11,500 Spanish petrol stations: **SCD type 2** with gaps and islands, **change data capture** from daily snapshots, reconciliation tests | The brand moves diesel prices 16× more than the weekday · [live](https://jonathantorresdata.github.io/fuel-price-history/) |
| `07` | [**Olist SQL Analytics**](https://github.com/jonathantorresdata/olist-sql-analytics) | Six business questions in **SQL**: cohorts, RFM, Pareto, delays vs reviews, logistics by state; tests that enforce business rules | Bad reviews: 9% early → 80% when 8+ days late |

#### How I build

<img src="assets/how-i-build.svg" alt="How I build: ingest, bronze, silver, gold, serve; orchestrated with Data Factory, Airflow and GitHub Actions; infrastructure as code with Terraform" width="100%">

- Know the data before modelling it: grain, keys, gaps.
- Nothing is deleted silently: issues are fixed or flagged, and documented.
- Every pipeline is idempotent, tested in CI and documented with decision records.

<div align="center">

*Background in BI (Power BI, Excel): I design data for the people who will use it.*

</div>
