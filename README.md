# Awesome-Cloud-Data-Lakehouse

## Top Cloud Data Lakehouse Tools Ecosystem


<div align="center">

  <img src="assets/banner.svg" alt="Awesome Cloud Data Lakehouse — Open Table Formats, Catalogs, Query Engines &amp; SaaS Platforms" width="100%" />

  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Data-Lakehouse?style=flat-square&logo=github&color=gold" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Data-Lakehouse?style=flat-square&logo=github&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-Data-Lakehouse?style=flat-square&logo=github&color=green" alt="Issues"/>
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-Data-Lakehouse?style=flat-square&color=orange" alt="License"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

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

---

## 🛠️ Open-Source GitHub Projects

### Top Open-Source Repositories (Ranked by Stars)

| Repository | Category | Description & Lakehouse Capabilities |
|:---|:---|:---|
| **[MinIO](https://github.com/minio/minio)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers) | 🗄️ Object Storage | High-performance, S3-compatible distributed object storage powering on-prem and multi-cloud data lakehouses. |
| **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers) | ⚡ OLAP Engine | Columnar analytical database with native Apache Iceberg, Delta Lake, and S3 zero-copy lakehouse querying. |
| **[Apache Spark](https://github.com/apache/spark)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers) | 🔥 Distributed Compute | Unified analytics engine for large-scale ETL, streaming, and ML across Iceberg, Delta Lake, and Hudi. |
| **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers) | 🦆 Embedded SQL | Fast in-process analytical database with native Iceberg, Delta Lake, Parquet, and S3 lakehouse extensions. |
| **[Apache Doris](https://github.com/apache/doris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers) | ⚡ Real-Time OLAP | MPP analytical database supporting federated lakehouse queries over Iceberg, Hudi, Hive, and Paimon. |
| **[Trino](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers) | 🔍 Federated SQL | Distributed SQL query engine built for fast interactive analytics across Iceberg, Delta Lake, and object stores. |
| **[StarRocks](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers) | 🌟 Lakehouse OLAP | Sub-second MPP lakehouse engine with vectorized execution and native Apache Iceberg/Delta/Hudi catalogs. |
| **[Apache Iceberg](https://github.com/apache/iceberg)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers) | 🧊 Open Table Format | High-performance open table format for huge analytic datasets with ACID transactions, time travel, and hidden partitioning. |
| **[Delta Lake](https://github.com/delta-io/delta)** [![GitHub_Stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers) | 🔺 Open Table Format | Open-source storage framework bringing ACID transactions, scalable metadata, and UniForm interoperability to data lakes. |
| **[Lance](https://github.com/lancedb/lance)** [![GitHub_Stars](https://img.shields.io/github/stars/lancedb/lance?style=social&color=white)](https://github.com/lancedb/lance/stargazers) | 🤖 AI Lakehouse Format | Modern columnar data format optimized for multimodal AI, vector search, and zero-copy random access. |
| **[Apache Hudi](https://github.com/apache/hudi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hudi?style=social&color=white)](https://github.com/apache/hudi/stargazers) | 🔄 Streaming Lakehouse | Transactional data lakehouse platform built for incremental processing, upserts, and streaming ingestion. |
| **[lakeFS](https://github.com/treeverse/lakeFS)** [![GitHub_Stars](https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white)](https://github.com/treeverse/lakeFS/stargazers) | 🌿 Data Version Control | Git-like branching, committing, and zero-copy time travel for object-storage data lakehouses. |
| **[Unity Catalog](https://github.com/unitycatalog/unitycatalog)** [![GitHub_Stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers) | 🗂️ Universal Catalog | Open-source multimodal catalog for data and AI supporting Delta Lake, Apache Iceberg (UniForm), and governance. |
| **[Apache Paimon](https://github.com/apache/paimon)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/paimon?style=social&color=white)](https://github.com/apache/paimon/stargazers) | 🌊 Streaming Table Format | Lakehouse format enabling real-time streaming updates and high-speed OLAP queries with Apache Flink & Spark. |
| **[Apache Polaris](https://github.com/apache/polaris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers) | 🧭 Iceberg REST Catalog | Open-source, vendor-neutral Iceberg REST catalog for multi-engine interoperability and fine-grained RBAC. |
| **[Project Nessie](https://github.com/projectnessie/nessie)** [![GitHub_Stars](https://img.shields.io/github/stars/projectnessie/nessie?style=social&color=white)](https://github.com/projectnessie/nessie/stargazers) | 🧬 Transactional Catalog | Git-like transactional catalog for Apache Iceberg enabling multi-table atomic commits and branching. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Data-Lakehouse&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Data-Lakehouse&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cloud Data Lakehouse**! If you found this directory helpful, please consider:

- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing new lakehouse tools or updates
- 📢 **Sharing** it with your data engineering and analytics community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation

---

## 🤝 How to Contribute

Contributions are always welcome! Please feel free to submit a Pull Request to add new Cloud Data Lakehouse platforms, open-source table formats, catalogs, or query engines.

---

## ⚖️ Disclaimer

Pricing, valuations, and Stars_Counts are subject to change. Always verify current pricing and licensing directly with each vendor or repository.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Cloud-Data-Lakehouse&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Cloud-Data-Lakehouse_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Cloud-Data-Lakehouse_growth.svg">
  </picture>
</a>
