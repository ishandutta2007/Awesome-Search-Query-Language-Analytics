<p align="center">
  <img src="assets/banner.svg" alt="Awesome Search Query Language and Analytics Ecosystem Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔍 Awesome Search Query Language & Analytics

## 🚀 Top Search Query Language, Log Analytics & OLAP Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Pipe-Based Query Languages, SQL Dialects & Self-Hosted Analytics Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Search Query Language & Analytics**. These tools provide the query layer over logs, metrics, and event data—pipe-based languages like Splunk SPL and Elastic ES|QL, SQL dialects like ClickHouse SQL and Databricks SQL, and domain-specific query builders like Honeycomb's—so analysts can filter, transform, and aggregate telemetry without exporting data to a separate system.

**Examples** include Elastic ES|QL, Splunk SPL, Datadog Log Query, Sumo Logic, Honeycomb, ClickHouse, Snowflake, Databricks SQL, BigQuery, Algolia, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the query-engine layer**. **ClickHouse** is an open-source columnar OLAP database with a feature-rich SQL dialect, vectorized execution, and aggressive pruning—designed for high-performance analytics over petabyte-scale data [citation:6][citation:15]. **Elasticsearch** provides the open-source core beneath Elastic ES|QL, with ES|QL itself being a pipe-based query language that works across logs, metrics, and traces [citation:10]. **Databricks SQL** runs ANSI SQL with Delta Lake extensions directly on the data lake [citation:8]. The gap versus SaaS is **managed query optimization and AI-assisted query generation**—Datadog's Log Workspaces offers SQL and natural-language queries [citation:3], and Elastic ES|QL includes approximate queries and subqueries .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📚 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The search query language, log analytics, and cloud OLAP market exceeds **$35B+ annually**, driven by explosive growth in telemetry, observability, and real-time analytics workloads. The sector is **moderately fragmented**, split between specialized observability platforms (Splunk, Datadog, Elastic, Honeycomb) and cloud data warehouses/OLAP engines (BigQuery, Snowflake, Databricks, ClickHouse), with strong open-source foundations at the query-engine layer.

## ☁️ SaaS/Hosted Platforms

| Platform | Query Model & Key Capabilities | Best For | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[Google BigQuery](https://cloud.google.com/bigquery)** | Serverless data warehouse with ANSI SQL:2011; separates storage from compute; BI Engine, Looker, and BigQuery ML. | GCP-native teams wanting serverless SQL with built-in ML and BI. | `$6.25/TiB` scanned (on-demand) | `10 GiB` storage + `1 TiB` queries/mo (Sandbox: no CC) | `$40B+` Google Cloud ARR (Alphabet) |
| **[Splunk SPL](https://www.splunk.com/)** | Pipe-delimited Search Processing Language (`search`, `parse`, `count`, `timeslice`, `transpose`) over indexed events. | Enterprises wanting a mature pipe-based query language with broad command coverage. | `$15/host/mo` (Observability) / Custom Cloud quote | `14-day` free trial (`5 GB/day`, no CC required) | `$4.2B` ARR (`$28B` Cisco acquisition) |
| **[Databricks SQL](https://www.databricks.com/)** | ANSI SQL with Delta Lake extensions directly on the lakehouse; AI-assisted SQL editor, BI dashboards, metric views. | Databricks teams wanting SQL on lakehouse data with integrated BI and ETL. | `$0.22/DBU` (Classic) / `$0.70/DBU` (Serverless) | `14-day` free trial with workspace & SQL compute | `$62B` valuation (`~$3B` ARR) |
| **[Snowflake](https://www.snowflake.com/)** | Cloud data warehouse with rich SQL, window functions, semi-structured data, Cortex AISQL, and Snowpark ML. | Enterprises wanting a mature SQL warehouse with AI features. | `$2.00/credit` (Standard) + `$23/TB/mo` storage | `30-day` free trial (`$400` credits, no CC required) | `$50B+` market cap (`~$3.6B` ARR) |
| **[Datadog Log Query](https://www.datadoghq.com/)** | Key:value and full-text log search with Bits AI natural-language queries and SQL in Log Workspaces. | Datadog customers wanting SQL and natural-language access to log data. | `$0.10/GB` ingested + `$1.06/M` events indexed | `14-day` free trial (Infra free tier: `5` hosts, `1-day` metrics) | `$40B+` market cap (`~$2.7B` ARR) |
| **[Elastic ES\|QL](https://www.elastic.co/)** | Pipe-based query language for logs, metrics, and traces; subqueries, approximate queries, logical views, JSON extraction. | Elastic users wanting a single pipe-based language across all telemetry signals. | `$99/mo` (Hosted Standard) / `$0.35/GB` (Serverless) | `14-day` free trial (`8 GB` RAM, `240 GB` storage or `3` Serverless projects) | `$10B+` market cap (`~$1.4B` ARR) |
| **[Algolia](https://www.algolia.com/)** | Search and discovery API with typo tolerance, faceting, and relevance tuning via API parameters. | Product teams needing low-latency, typo-tolerant search-as-a-service. | `$0/mo` base (pay-as-you-go above free tier) | `10,000` search requests/mo, `50,000` records, `1 GB` index | `$2.25B` valuation |
| **[ClickHouse Cloud](https://clickhouse.com/)** | Columnar OLAP database with vectorized SQL, PRQL, and KQL; aggressive pruning for petabyte-scale analytics. | Teams wanting high-performance SQL analytics on petabyte-scale data. | `$66+/mo` (Basic tier, usage-based) | `30-day` free trial (`$300` credits) | `$2B+` valuation |
| **[Sumo Logic](https://www.sumologic.com/)** | Pipe-based Search Query Language (`parse`, `keyvalue`, `JSON`, `LogReduce` clustering) for log analytics. | Teams wanting pipe-based log analytics with broad operator coverage. | `$0.15/credit` (Essentials) / `~$3.14/TB` scanned | `20` daily credits, `3` users, `7-day` retention (`30-day` full trial) | `$1.7B` acquisition (`~$300M+` ARR) |
| **[Honeycomb Query Builder](https://www.honeycomb.io/)** | Clause-based query model (`SELECT`, `WHERE`, `GROUP BY`, `HAVING`) with trace-aware relational prefixes (`root.`, `parent.`, `any.`). | Teams wanting high-cardinality event analysis with trace-aware relational queries. | `$150/mo` (Pro, `50M` events/mo) | `20M` events/mo, `100M` metric data points, unlimited users | `$400M+` valuation (`~$50M+` est. ARR) |

## 🛠️ Open-Source GitHub Projects

- **[Elasticsearch](https://github.com/elastic/elasticsearch)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/elasticsearch?style=social&color=white)](https://github.com/elastic/elasticsearch/stargazers)  
  **Distributed search and analytics engine**—the open-source core beneath Elastic ES|QL. **Query languages**: DSL (JSON-based), ES|QL (pipe-based), EQL (event query language for security), and SQL. **Best for**: teams wanting a proven search and analytics engine with unified pipe-based querying.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  **Columnar OLAP database**—the Apache 2.0 engine beneath ClickHouse Cloud with vectorized execution, aggressive pruning, and support for SQL, PRQL, and Kusto KQL. **Best for**: teams wanting high-performance analytical SQL on petabyte-scale data.

- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  **Horizontally scalable log aggregation system**—inspired by Prometheus, using **LogQL** (a PromQL-like pipe-based query language) to filter and aggregate logs without full-text indexing. **Best for**: Kubernetes and cloud-native teams wanting cost-effective log analytics integrated with Grafana.

- **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  **Cloud-native observability platform**—written in Rust, supporting SQL and full-text search over logs, metrics, and traces with S3-compatible object storage. **Best for**: teams seeking a lightweight, low-cost Elasticsearch/Splunk alternative.

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  **Community-driven Apache-2.0 search and analytics suite**—forked from Elasticsearch 7.10.2 under the Linux Foundation, supporting SQL and **PPL (Piped Processing Language)**. **Best for**: teams wanting a permissively licensed search engine with pipe-based and SQL query support.

- **[Quickwit](https://github.com/quickwit-oss/quickwit)** [![GitHub_Stars](https://img.shields.io/github/stars/quickwit-oss/quickwit?style=social&color=white)](https://github.com/quickwit-oss/quickwit/stargazers)  
  **Cloud-native search engine**—built in Rust on Tantivy, designed for sub-second full-text and SQL/analytics queries directly on object storage (S3, GCS, Azure). **Best for**: teams wanting stateless, decoupled search over massive log and trace archives.

- **[Apache Lucene](https://github.com/apache/lucene)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/lucene?style=social&color=white)](https://github.com/apache/lucene/stargazers)  
  **Java search library**—the high-performance indexing and search core beneath Elasticsearch, OpenSearch, and Solr. **Best for**: Java developers wanting to embed full-text and vector search directly into applications.

- **[Apache Solr](https://github.com/apache/solr)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/solr?style=social&color=white)](https://github.com/apache/solr/stargazers)  
  **Open-source enterprise search platform**—built on Apache Lucene with faceted search, hit highlighting, and rich document handling. **Best for**: teams wanting a mature search platform with a strong administrative UI.

**Frameworks for building custom systems**: For **pipe-based querying across logs, metrics, and traces**, **Elastic ES|QL** provides subqueries, approximate queries, and time-series aggregations—accepting that several features are technical preview . For **columnar SQL analytics on petabyte-scale data**, **ClickHouse** delivers vectorized execution and a feature-rich SQL dialect [citation:6][citation:15]. For **trace-aware relational queries**, **Honeycomb Query Builder** provides `root.`, `parent.`, `child.`, and `any.` prefixes to pull attributes across spans [citation:5][citation:14]. For **ANSI SQL on lakehouse data**, **Databricks SQL** runs directly on Delta Lake without moving data [citation:8]. **No open-source project matches Splunk SPL's mature command ecosystem** or **Datadog's natural-language query translation**—those are commercial platform capabilities [citation:2].

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Query languages are not interchangeable**: **Splunk SPL** is a pipe-delimited command sequence starting with `search` [citation:2][citation:11]. **Elastic ES|QL** is a pipe-based language designed for unified logs, metrics, and traces [citation:10]. **Honeycomb Query Builder** uses six clauses (`SELECT`, `WHERE`, `GROUP BY`, `LIMIT`, `HAVING`) with relational prefixes [citation:5]. **ClickHouse** uses a SQL dialect with vectorized execution [citation:6][citation:15]. These solve different problems and are not portable between platforms.
- **Elastic ES|QL features are partially technical preview**: Subqueries, approximate queries, logical views, and JSON function extraction are all **technical preview** in Elastic 9.4—not GA . Time-series ES|QL is GA. Verify feature stability before relying on preview capabilities for production.
- **Datadog Log Workspaces is a newer capability**: It extends Log Explorer with SQL and natural-language queries, transformation cells, and joins [citation:3]. Verify maturity and feature completeness against your log analysis requirements.
- **Honeycomb's relational fields are UI-only**: Relational prefixes (`root.`, `parent.`, `child.`, `any.`) work only within the **Query Builder in the Honeycomb UI**—not in raw API queries [citation:5]. Using `any.` in `GROUP BY` requires the same attribute in a `WHERE` clause with an `exists` check [citation:14].
- **Splunk SPL and Sumo Logic have similar pipe-based models**: Both use `|` to chain commands, with `parse`, `count`, `sum`, `avg`, `top`, and `timeslice` operators [citation:4]. They are **not syntax-compatible**—migrating queries between platforms requires rewriting.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Search-Query-Language-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Search-Query-Language-Analytics&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Search Query Language & Analytics**! If you found this curated guide helpful, please **star ⭐, fork 🍴, and share 📢** this repository with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)

**Made for data analysts, SREs, and platform teams evaluating search query language and analytics infrastructure.**  
Let's make query language choices more open, dialect-aware, and honestly scoped.

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Search-Query-Language-Analytics&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Search-Query-Language-Analytics_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Search-Query-Language-Analytics_growth.svg">
  </picture>
</a>
