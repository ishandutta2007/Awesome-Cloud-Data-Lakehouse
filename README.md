# Awesome-Cloud-Data-Lakehouse

# Top Cloud Data Lakehouse Tools Ecosystem


<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub Forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome Cloud Data Lakehouse

> 🌟 A curated directory of leading Cloud Data Lakehouse platforms, open table format catalogs, serverless SQL/AI lakehouse engines, and open-source lakehouse storage, query, and catalog (`Apache Iceberg`, `Delta Lake`, `Apache Hudi`, `DuckDB`, `Trino`, `ClickHouse`, `Unity Catalog`, `Apache Polaris`) repositories.

---

## 📌 Overview

Modern **Cloud Data Lakehouses** merge the low-cost, open-format scalability of cloud object storage (S3, GCS, ADLS, MinIO) with the ACID transactions, schema evolution, time travel, fine-grained governance, and sub-second SQL performance of enterprise data warehouses. Powered by open table formats (**Apache Iceberg**, **Delta Lake**, **Apache Hudi**, **Apache Paimon**) and universal REST catalogs (**Apache Polaris**, **Unity Catalog**, **Project Nessie**), organizations eliminate proprietary storage lock-in while serving BI, streaming ETL, and AI/ML workloads from a single copy of data.

This repository tracks the modern cloud data lakehouse ecosystem across two distinct layers:
- ☁️ **SaaS / Hosted Platforms**: Managed enterprise lakehouses, Iceberg-native cloud platforms, and serverless analytical engines (e.g., Google BigLake, Amazon Redshift, Oracle HeatWave Lakehouse, Databricks Lakehouse, Snowflake, Starburst Galaxy, ClickHouse Cloud, Dremio, Tabular / Databricks Iceberg, MotherDuck).
- 🛠️ **Open-Source GitHub Projects**: Open table formats (`Apache Iceberg`, `Delta Lake`, `Apache Hudi`, `Apache Paimon`, `Lance`), open lakehouse catalogs (`Unity Catalog`, `Apache Polaris`, `Project Nessie`, `Lakekeeper`), vectorized query engines (`ClickHouse`, `Apache Spark`, `DuckDB`, `Trino`, `StarRocks`, `Apache Doris`), and lakehouse version-control/storage (`lakeFS`, `MinIO`).

---

## 📑 Table of Contents

- [💡 Core Cloud Data Lakehouse Concepts](#-core-cloud-data-lakehouse-concepts)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 Core Cloud Data Lakehouse Concepts

| Concept / Layer | Full Form / Mechanism | Primary Focus |
|:---|:---|:---|
| **Open Table Formats & UniForm** | `Apache Iceberg`, `Delta Lake`, `Apache Hudi`, `Apache Paimon` | 🧊 Bringing ACID transactions, hidden partitioning, time travel, and snapshot isolation to Parquet/ORC files on object storage. |
| **Universal REST & Governance Catalogs** | `Apache Polaris`, `Unity Catalog`, `Iceberg REST`, `Nessie` | 🗂️ Providing multi-engine table discovery, cross-engine RBAC/ABAC security, lineage, and Git-like branching over lakehouse tables. |
| **Decoupled Vectorized Query Engines** | `Photon`, `Velox`, `DataFusion`, `DuckDB`, `Trino` | ⚡ Executing zero-copy, SIMD-vectorized SQL and Python/AI queries directly against cloud object storage without proprietary ingestion. |

---

## 📊 Sector Overview & Market Dynamics

> The global Data Lakehouse market is valued at approximately **$14.5 billion–$17.8 billion** in 2026 and is projected to exceed **$65 billion by 2034** (**20%+ CAGR**), driven by open table format convergence around **Apache Iceberg** and **Delta Lake** and enterprise AI/RAG data readiness. Hyperscale cloud engines (**Google BigLake**, **Amazon Redshift**, **Oracle HeatWave Lakehouse**, **Databricks**, **Snowflake**) anchor enterprise deployments, specialized lakehouse platforms (**Starburst**, **Dremio**, **ClickHouse Cloud**, **MotherDuck**) lead federated and sub-second analytics, and open-source projects (**Apache Iceberg**, **Delta Lake**, **DuckDB**, **Trino**, **Unity Catalog**, **Apache Polaris**, **lakeFS**) form the open lakehouse standard.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud Data Lakehouse platforms and managed Iceberg/DuckDB/OLAP lakehouse clouds. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Table Formats & Lakehouse Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Google BigLake (BigQuery)](https://google.com)** | **~$2T+ Parent Market Cap** (NASDAQ: GOOGL) | ☁️ Storage engine unifying BigQuery and multi-cloud object storage (GCS, AWS S3, Azure) with fine-grained security and open formats. | Apache Iceberg (managed & external), Delta Lake, Apache Hudi, Parquet, BigQuery Metastore | **On-demand ($6.25/TiB scanned)** or **Capacity Editions** (from **$0.04/slot-hour**) | **Permanent Free Tier**: **1 TiB query processing/mo** + **10 GB storage/mo** free forever (+$300 GCP trial) |
| **[Amazon Redshift & S3 Tables](https://amazon.com)** | **~$2T+ Parent Market Cap** (NASDAQ: AMZN) | 🟧 Cloud data warehouse and lakehouse engine querying S3 Data Lakes (Spectrum) and managed Apache Iceberg S3 Tables seamlessly. | Apache Iceberg, Delta Lake, Apache Hudi, Parquet, AWS Glue Data Catalog, Redshift Serverless | **Pay-as-you-go** (Redshift Serverless from **~$0.375/RPU-hr**; Provisioned nodes from **$0.25/hr**) | **No permanent free tier**; **$300 in free Redshift Serverless credits** for new AWS accounts |
| **[Oracle HeatWave Lakehouse](https://oracle.com)** | **~$400B+ Parent Market Cap** (NYSE: ORCL) | 🔴 High-performance cloud lakehouse querying hundreds of terabytes in object storage alongside transactional MySQL OLTP and in-DB ML/GenAI. | Parquet, CSV, Avro, Aurora/Redshift exports, HeatWave AutoML & Vector Store | **Usage-based** (Starts around **~$0.43–$1.50+/hr** per HeatWave node + object storage) | **Permanent Free Tier**: OCI Always Free tier + **$300 in free Oracle Cloud credits** (30 days) |
| **[Databricks Data Intelligence Platform](https://databricks.com)** | **$190B Valuation** ($7B+ revenue run-rate; private decacorn) | 🧱 Flagship unified Data Lakehouse built on Delta Lake, Apache Iceberg (UniForm & Tabular integration), Photon, and Unity Catalog. | Delta Lake, Apache Iceberg, Apache Hudi, Unity Catalog, Serverless SQL & Spark, Mosaic AI | **Consumption-based (DBUs)** (Starts at **$0.07–$0.22/DBU** + underlying AWS/Azure/GCP cloud compute) | **Permanent Free Edition / Trial**: Databricks Free Edition for learners + **14-day full enterprise free trial** |
| **[Tabular (Acquired by Databricks)](https://databricks.com)** | **~$1B–$2B Acquisition Scale** (Created by Apache Iceberg co-creators) | 🧊 Autonomous Apache Iceberg storage & catalog platform offering automated table compaction, Z-ordering, and universal engine interoperability. | Native Apache Iceberg REST Catalog, multi-engine RBAC (Spark, Trino, Snowflake, Flink) | **Integrated into Databricks** (Bundled within Databricks Unity Catalog & Enterprise plans) | **No standalone free tier**; available via Databricks Free Edition & upstream Apache Iceberg OSS |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | **~$90B–$120B Public Market Cap** (NYSE: SNOW) | ❄️ Multi-cloud data platform supporting Snowflake-managed and externally-managed Apache Iceberg tables alongside Snowpark and Cortex AI. | Apache Iceberg (Read/Write & Polaris Catalog), Parquet, Dynamic Tables, Hybrid Tables | **Consumption-based** (Compute starts at **$2.00/credit** Standard; **$3.00/credit** Enterprise; Storage ~$23/TB/mo) | **No permanent free tier**; **30-day free trial** with **$400 in free compute/storage credits** |
| **[Starburst Galaxy](https://starburst.io)** | **$3.35B Valuation** ($414M+ raised, Series D unicorn; Trino creators) | 🌟 Fully managed **Trino** Iceberg lakehouse platform featuring automated Iceberg table maintenance, Warp Speed caching, and cross-cloud federation. | Apache Iceberg, Delta Lake, Hive, 50+ federated connectors, fine-grained attribute access control | **Credit-based** (Starts at **$0.25/credit** on-demand; Enterprise custom-quoted) | **Permanent Free Tier**: Up to **$500 in free usage credits** / ongoing free developer tier for small clusters |
