![Awesome Search Query DSL & APIs Banner](assets/banner.svg)

# 🔍 Awesome Search Query DSL & APIs

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 🚀 Top Search Query DSL & API Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Structured Query Languages, GraphQL Engines & Self-Hosted Search APIs*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Search Query DSL & APIs**. These tools provide the query interface over search indexes and databases—JSON-based query DSLs like Elasticsearch Query DSL, GraphQL engines like Hasura and Apollo, and RESTful search APIs like Algolia and Meilisearch—so applications can filter, rank, and retrieve data without hand-rolling query parsers.

**Examples** include Elasticsearch Query DSL, Algolia, Typesense Cloud, Meilisearch Cloud, GraphQL Apollo, Hasura, Supabase, Pinecone, Weaviate Cloud, Coveo, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the search-engine and GraphQL-engine layers**. **Meilisearch** (MIT for Community Edition, BUSL-1.1 for Enterprise) and **Typesense** (GPL-3, fully open-source) provide self-hosted search APIs with typo tolerance, faceting, and ranking rules—positioned as open-source alternatives to Algolia [citation:1]. **Hasura GraphQL Engine** is open source under Apache 2.0, providing instant GraphQL APIs over PostgreSQL, MongoDB, ClickHouse, and MS SQL Server [citation:6]. **Supabase** provides auto-generated REST and GraphQL APIs over Postgres, though its default table exposure behavior is changing in 2026 [citation:7]. The gap versus SaaS is **managed operations and zero-config scaling**—Algolia's hosted service handles infrastructure, performance, and reliability as part of the subscription [citation:2], while self-hosted engines require you to provision and operate the cluster.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📋 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global enterprise search, search-as-a-service, and query API market is estimated at **$6.5B+ in 2026** and growing rapidly with AI-native hybrid and vector search adoption. The sector is **moderately fragmented**: Elastic and Algolia hold strong positions in full-text and hosted search, while specialized GraphQL engines (Hasura, Apollo, Supabase) and vector search APIs (Pinecone, Weaviate) compete across distinct developer workflows rather than a single winner-take-all market.

## ☁️ SaaS/Hosted Platforms

| Platform | Focus / Query Model | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[Elasticsearch (Elastic Cloud)](https://www.elastic.co/)** | Managed Elasticsearch with Query DSL | `$99/mo` (Standard, 120 GB storage / 2 zones) | `14-day free trial (no CC required)` | `$1.3B+ ARR (NYSE: ESTC)` | Most feature-complete JSON Query DSL with managed ops |
| **[Algolia](https://www.algolia.com/)** | Hosted search & discovery API | `$0.50 / 1,000 requests` & `$0.40 / 1,000 records` (Grow) | `10,000 requests/mo & 100,000 records free` | `$2.25B valuation` | Instant global search with zero infra management |
| **[Supabase](https://supabase.com/)** | Auto-generated REST & GraphQL over Postgres | `$25/mo` (Pro plan) | `Free tier (500 MB DB, 50,000 MAUs, 2 projects)` | `$2.0B valuation` | Instant Postgres REST/GraphQL APIs with auth & storage |
| **[Pinecone](https://www.pinecone.io/)** | Serverless vector DB with metadata filter API | `$50/mo` minimum (Standard serverless) | `Starter free tier (2 GB storage, 2M write units/mo)` | `$750M valuation` | Serverless vector search with simple API parameters |
| **[Weaviate Cloud](https://weaviate.io/)** | Managed vector DB with GraphQL & REST | `$45/mo` (Flex plan) + `$0.12/GiB` storage | `14-day free sandbox` | `$200M+ valuation` | Hybrid search (BM25 + vector) with GraphQL/REST |
| **[Coveo](https://www.coveo.com/)** | AI-powered enterprise search (QPM) | `$1,000+/mo` (Pro, 100K QPM, 100K items) | `30-day free trial / developer sandbox` | `$130M+ ARR (TSX: CVO)` | Enterprise search across Salesforce, ServiceNow & SAP |
| **[Hasura Cloud](https://hasura.io/)** | Instant GraphQL APIs over databases | `$99/mo` (Professional) | `Free tier (1 GB data pass-through/mo, 60 req/min)` | `$100M+ valuation` | Instant GraphQL over Postgres, MongoDB & ClickHouse |
| **[GraphQL Apollo](https://www.apollographql.com/)** | GraphQL platform, SDKs & federation | `$49/mo` (GraphOS Team) | `Free Developer plan (up to 10M ops/mo)` | `$50M+ est. ARR` | Flexible data fetching across federated services |
| **[Meilisearch Cloud](https://www.meilisearch.com/cloud)** | Resource-based hosted search API | `$15.11/mo` (XS, 1 GB RAM) + `$0.165/GiB` disk (32 GiB min) | `14-day free trial` | `$30M+ est. valuation` | Algolia-like search with no per-search charges |
| **[Typesense Cloud](https://cloud.typesense.org/)** | Dedicated typo-tolerant search clusters | `$0.02/node-hr (~$14.60/mo)` burst; `$0.12/node-hr (~$87.60/mo)` 4 GB | `720 free node-hours on 0.5 GB burst node` | `$10M+ est. ARR (bootstrapped)` | Predictable node-hour pricing with no record limits |

## 🛠️ Open-Source GitHub Projects

- **[Supabase (open source)](https://github.com/supabase/supabase)** [![GitHub_Stars](https://img.shields.io/github/stars/supabase/supabase?style=social&color=white)](https://github.com/supabase/supabase/stargazers)  
  **Open-source Firebase alternative with auto-generated REST/GraphQL APIs**—Data API exposes tables via PostgREST and pg_graphql [citation:7]. **2026 change**: new tables require **explicit Postgres GRANT** to be reachable via Data API [citation:7]. **Best for**: teams wanting instant APIs over Postgres with full data ownership—accepting the explicit-grant model for table exposure [citation:7].

- **[Elasticsearch (open source)](https://github.com/elastic/elasticsearch)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/elasticsearch?style=social&color=white)](https://github.com/elastic/elasticsearch/stargazers)  
  **Distributed search and analytics engine**—**AGPLv3 / SSPL / ELv2** licensing [citation:1]. **Query DSL**: the most comprehensive JSON-based search query language—full-text (`match`, `multi_match`, `query_string`), term-level (`term`, `range`, `exists`), compound (`bool`), joining (`nested`, `has_child`, `has_parent`), function score [citation:1]. **Typo tolerance**: requires explicit fuzzy queries (not default) [citation:1]. **Ranking**: custom ranking via function score queries; orderable ranking rules not supported natively [citation:1]. **Performance benchmark**: **5ms simple query**, **15ms complex**, **20ms faceted**, **25ms at 1M records** [citation:11]. **Best for**: teams needing the most feature-complete search DSL and complex queries—accepting resource intensity, complex setup, and higher operational cost [citation:11].

- **[Meilisearch (open source)](https://github.com/meilisearch/meilisearch)** [![GitHub_Stars](https://img.shields.io/github/stars/meilisearch/meilisearch?style=social&color=white)](https://github.com/meilisearch/meilisearch/stargazers)  
  **Lightning-fast, typo-tolerant search engine**—**MIT for Community Edition**, **BUSL-1.1 for Enterprise Edition** [citation:1]. **Features**: typo tolerance by default, orderable and custom ranking rules, query field weights, faceted search, geo search, filtering with SQL-like syntax, distinct attributes, document joins/hydration, embedding generation (OpenAI, HuggingFace, Ollama, REST embedders), multi-index and federated search [citation:1]. **Performance benchmark**: **3ms simple query**, **10ms complex**, **15ms faceted**, **20ms at 1M records** [citation:11]. **Setup**: simple—lower resource usage than Elasticsearch [citation:11]. **Limitations**: fewer advanced features than Elasticsearch, smaller ecosystem [citation:11]. **Best for**: teams wanting Algolia-like search on-premise with simple setup and low resource usage—accepting moderate scale limits (<10M records recommended) [citation:11].

- **[Hasura GraphQL Engine (open source)](https://github.com/hasura/graphql-engine)** [![GitHub_Stars](https://img.shields.io/github/stars/hasura/graphql-engine?style=social&color=white)](https://github.com/hasura/graphql-engine/stargazers)  
  **Open-source GraphQL Engine (Apache 2.0)**—V3 (DDN) supports PostgreSQL, MongoDB, ClickHouse, MS SQL Server; custom business logic via TypeScript, Python, and Go Connector SDKs [citation:6]. **V2**: current stable version—Apache 2.0 [citation:6]. **Instant GraphQL APIs**: queries, mutations, subscriptions over tracked tables with row/column permissions. **Best for**: teams wanting instant GraphQL APIs over multiple data sources with custom business logic—accepting that V3 is the future direction [citation:6].

- **[Typesense (open source)](https://github.com/typesense/typesense)** [![GitHub_Stars](https://img.shields.io/github/stars/typesense/typesense?style=social&color=white)](https://github.com/typesense/typesense/stargazers)  
  **Fully open-source (GPL-3) typo-tolerant search engine**—no limits on records or operations when self-hosted [citation:1][citation:13]. **Features**: typo tolerance, custom ranking rules, query field weights, faceted search (faceted fields must be searchable; faceting can take seconds when >10M facet values), geo search, filtering, distinct attributes, document joins/hydration, embedding generation (built-in ONNX, OpenAI, Azure OpenAI, GCP Vertex AI) [citation:1]. **Performance benchmark**: **3ms simple query**, **10ms complex**, **15ms faceted**, **20ms at 1M records** [citation:11]. **Upgrade path**: documents automatically reindexed on upgrade [citation:1]. **Limitations**: **no federated search** (multi-index returns separate result sets); ranking rule order cannot be changed [citation:1]. **Best for**: teams wanting a fully open-source Algolia alternative with typo tolerance and no per-record limits—accepting no federated search and limited ranking customization [citation:1].

- **[ZincSearch](https://github.com/zincsearch/zincsearch)** [![GitHub_Stars](https://img.shields.io/github/stars/zincsearch/zincsearch?style=social&color=white)](https://github.com/zincsearch/zincsearch/stargazers)  
  **Lightweight, Go-based search engine**—a drop-in alternative to Elasticsearch for log and full-text search with minimal memory footprint. **Best for**: teams wanting Elasticsearch-compatible ingestion and query APIs without JVM overhead.

- **[Tantivy](https://github.com/quickwit-oss/tantivy)** [![GitHub_Stars](https://img.shields.io/github/stars/quickwit-oss/tantivy?style=social&color=white)](https://github.com/quickwit-oss/tantivy/stargazers)  
  **Full-text search engine library in Rust**—inspired by Apache Lucene, powering distributed search engines like Quickwit. **Best for**: Rust developers building custom, high-performance search engines and query DSLs.

- **[OpenSearch](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  **Community-driven, Apache-2.0 search and analytics suite**—forked from Elasticsearch 7.10.2. **Query DSL**: compatible with Elasticsearch Query DSL with SQL and PPL (Piped Processing Language) support. **Best for**: teams wanting Elasticsearch-compatible query DSL without SSPL licensing.

- **[Apache Lucene](https://github.com/apache/lucene)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/lucene?style=social&color=white)](https://github.com/apache/lucene/stargazers)  
  **Java search library**—the indexing and search core beneath Elasticsearch and Solr. **Capabilities**: full-text search, vector search, faceting, highlighting. **Best for**: Java developers wanting to embed search capabilities without a full platform.

- **[Apache Solr](https://github.com/apache/solr)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/solr?style=social&color=white)](https://github.com/apache/solr/stargazers)  
  **Open-source enterprise search platform built on Lucene**—provides faceted search, hit highlighting, and rich document handling. **Best for**: teams wanting a mature search platform with strong administrative UI.

**Frameworks for building custom systems**: For **typo-tolerant search with simple setup**, **Meilisearch** provides MIT-licensed community edition with typo tolerance by default and low resource usage—accepting moderate scale limits [citation:1][citation:11]. For **fully open-source search with no per-record limits**, **Typesense** provides GPL-3 licensed engine with built-in embedding generation—accepting no federated search [citation:1][citation:13]. For **instant GraphQL APIs over databases**, **Hasura** provides Apache 2.0 GraphQL Engine with V3 supporting PostgreSQL, MongoDB, ClickHouse, and MS SQL Server [citation:6]. For **the most feature-complete search query DSL**, **Elasticsearch** provides JSON-based Query DSL with full-text, term-level, compound, joining, and function score queries—accepting resource intensity and operational complexity [citation:1][citation:11]. **No open-source project matches Algolia's hosted service with zero infrastructure management**—Algolia handles infrastructure, performance, and reliability as part of the subscription [citation:2].

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Search DSLs vs. GraphQL vs. vector APIs are distinct**: **Elasticsearch Query DSL** is a JSON-based structured query language for full-text and analytics [citation:1]. **Hasura** and **Apollo** provide **GraphQL**—a typed query language where clients specify exactly what data they need [citation:6]. **Pinecone** and **Weaviate** provide **vector search APIs**—parameter-based retrieval rather than a full query DSL [citation:8][citation:9]. These solve different problems and are not interchangeable.
- **Algolia billing has nuances that affect cost**: **Standard replicas add records** (primary 10K + 2 replicas = 30K records); **three highest-record days are discarded** for reindexing headroom; **bundling up to 50 queries in one request counts as one request**—the largest cost lever [citation:12]. **Debouncing keystrokes** reduces requests in search-as-you-type implementations [citation:12].
- **Meilisearch Cloud RAM is the primary sizing bottleneck**: Meilisearch keeps indexes in memory—choose a tier with enough RAM to hold your index comfortably [citation:4]. **Search volume does not affect compute cost**—you pay for provisioned resources regardless of how many searches you run [citation:4]. **Disk minimum is 32 GiB** at **$0.165/GiB** [citation:4].
- **Typesense Cloud HA multiplies node count**: A highly available cluster runs **3–7 nodes** in its region—node-hour price must be multiplied by node count [citation:3]. **Bandwidth is billed per cluster, per region** at that region's price [citation:3].
- **Supabase's Data API table exposure is changing in 2026**: New tables in `public` schema will **no longer be exposed automatically**—explicit Postgres GRANT required [citation:7]. **Direct Postgres connections (psql, ORM, connection string) are unaffected** [citation:7].
- **Elasticsearch typo tolerance requires explicit fuzzy queries**: Unlike Meilisearch and Typesense where typo tolerance is default, Elasticsearch requires fuzzy queries to be specified [citation:1]. **Ranking rules cannot be ordered** like Meilisearch—custom ranking is via function score queries [citation:1].
- **Hasura V3 is the future direction**: V3 (DDN) supports PostgreSQL, MongoDB, ClickHouse, and MS SQL Server with custom business logic via TypeScript, Python, and Go Connector SDKs [citation:6]. **V2 remains the current stable production path** [citation:6].

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Search-Query-DSL-APIS&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Search-Query-DSL-APIS&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Search Query DSL & APIs**! If you found this curated list helpful, please consider **starring**, **forking**, and **sharing** the repository with fellow developers and search engineers.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)

---

**Made for developers, search engineers, and platform teams evaluating search query DSL and API infrastructure.**  
Let's make query API choices more open, DSL-aware, and honestly scoped.

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Search-Query-DSL-APIS&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Search-Query-DSL-APIS_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Search-Query-DSL-APIS_growth.svg">
  </picture>
</a>
