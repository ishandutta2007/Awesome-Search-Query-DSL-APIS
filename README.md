# Awesome-Search-Query-DSL-APIS

## Top Search Query DSL & API Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Structured Query Languages, GraphQL Engines & Self-Hosted Search APIs*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Search Query DSL & APIs**. These tools provide the query interface over search indexes and databases—JSON-based query DSLs like Elasticsearch Query DSL, GraphQL engines like Hasura and Apollo, and RESTful search APIs like Algolia and Meilisearch—so applications can filter, rank, and retrieve data without hand-rolling query parsers.

**Examples** include Elasticsearch Query DSL, Algolia, Typesense Cloud, Meilisearch Cloud, GraphQL Apollo, Hasura, Supabase, Pinecone, Weaviate Cloud, Coveo, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the search-engine and GraphQL-engine layers**. **Meilisearch** (MIT for Community Edition, BUSL-1.1 for Enterprise) and **Typesense** (GPL-3, fully open-source) provide self-hosted search APIs with typo tolerance, faceting, and ranking rules—positioned as open-source alternatives to Algolia [citation:1]. **Hasura GraphQL Engine** is open source under Apache 2.0, providing instant GraphQL APIs over PostgreSQL, MongoDB, ClickHouse, and MS SQL Server [citation:6]. **Supabase** provides auto-generated REST and GraphQL APIs over Postgres, though its default table exposure behavior is changing in 2026 [citation:7]. The gap versus SaaS is **managed operations and zero-config scaling**—Algolia's hosted service handles infrastructure, performance, and reliability as part of the subscription [citation:2], while self-hosted engines require you to provision and operate the cluster.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Algolia](https://www.algolia.com/)**  
  **Hosted search and discovery API with usage-based pricing**—tied to **search requests** and **records stored**, not per-seat [citation:2]. **Build tier**: free capacity for experimentation. **Grow and Grow Plus**: on-demand plans include **10,000 queries/month and 100,000 records free**, then pay-as-you-go [citation:2]. **Grow billing**: **$0.50 per 1,000 search requests** beyond free allowance; **$0.40 per 1,000 records** beyond 100,000 [citation:12]. **Critical billing nuances**: **standard replicas add records** (primary 10K + 2 replicas = 30K records); **three highest-record days are discarded** for reindexing headroom; **bundling up to 50 queries in one request counts as one request**—the largest cost lever [citation:12]. **Advanced A/B testing** available at all pricing levels [citation:2]. **Best for**: teams wanting instant global search with zero infrastructure management—accepting that costs scale with requests and records, and data leaves your infrastructure [citation:11].

- **[Typesense Cloud](https://cloud.typesense.org/)**  
  **Dedicated search clusters with transparent node-hour pricing**—no limits on records or operations [citation:13]. **Pricing**: **4 GB RAM / 2 vCPU node at $0.12/node-hour** (~$87.60/month for one node); **0.5 GB / 2 vCPU burst node at $0.02/node-hour** after 720 free node-hours [citation:3]. **Bandwidth**: **$0.09/GB** (Oregon), **$0.10–$0.12/GB** in other regions [citation:3]. **HA clusters**: **3–7 nodes** in region; Search Delivery Network adds nodes per region [citation:3]. **Switching from Algolia**: free consulting call for >$1,000/month spend; free 1-year prioritized support + migration consulting for >$2,000/month spend; free 1-year enterprise support + private Slack for >$3,000/month spend [citation:13]. **Best for**: teams wanting dedicated search clusters with predictable node-hour pricing and no per-record charges—accepting that HA multiplies node count [citation:3].

- **[Meilisearch Cloud](https://www.meilisearch.com/cloud)**  
  **Resource-based hourly pricing with no per-search charges**—billed per project by the hour [citation:4]. **Compute tiers**: **XS (0.5 vCPU, 1 GB RAM) at $0.0207/hour** (~$15.11/month); **S (1 vCPU, 2 GB) at $0.0407/hour** (~$29.71/month); **M (2 vCPU, 4 GB) at $0.0807/hour** (~$58.91/month); **L (2 vCPU, 8 GB) at $0.1607/hour** (~$117.31/month); **XL (4 vCPU, 16 GB, dedicated cores) at $0.3602/hour** (~$262.95/month) [citation:14]. **Disk**: **$0.165/GiB**, **32 GiB minimum** [citation:4]. **Outbound bandwidth**: **$0.15/GB** [citation:4]. **Disk performance upgrades**: High **$52/month** (5K IOPS), Extra **$168/month** (10K IOPS), Max **$380/month** (15K IOPS) [citation:4]. **14-day free trial** [citation:14]. **RAM is the primary sizing bottleneck**—Meilisearch keeps indexes in memory [citation:4]. **Best for**: teams wanting Algolia-like search with predictable resource-based pricing and on-premise option—accepting that RAM sizing is critical and search volume does not affect compute cost [citation:4][citation:11].

- **[Coveo](https://www.coveo.com/)**  
  **AI-powered enterprise search with QPM-based licensing**—pricing tied to **Queries per Month (QPM)**, recommendations, and items [citation:10]. **Pro plan**: **100K QPM**, **100,000 items** max **1M** [citation:10]. **Enterprise plan**: **300K QPM** (max **60M**), **1,000,000 items** (max **60M**), **1,500 users** (max **60M**), **300,000 recommendations** [citation:10]. **Salesforce and ServiceNow offerings**: Enterprise-only SKUs with native connectors [citation:10]. **Best for**: enterprises needing AI-powered search across Salesforce, ServiceNow, and SAP with QPM-based licensing—accepting enterprise-only pricing for advanced integrations [citation:10].

- **[Elasticsearch (Elastic Cloud)](https://www.elastic.co/)**  
  **Managed Elasticsearch with Query DSL**—the benchmark for structured JSON-based search queries. **Query DSL**: full-text queries (`match`, `multi_match`, `query_string`), term-level queries (`term`, `range`, `exists`), compound queries (`bool` with `must`/`should`/`filter`/`must_not`), joining queries (`nested`, `has_child`, `has_parent`), and function score queries [citation:1]. **Elastic Cloud pricing**: Standard **$99/month** (120 GB storage/2 zones), Gold **$114/month**, Platinum **$131/month** (99.95% SLA), Enterprise **$184/month** (searchable snapshots, ES|QL federation) . **Best for**: teams wanting the most feature-complete search DSL with managed operations—accepting higher cost and complexity than Algolia or Meilisearch [citation:11].

- **[GraphQL Apollo](https://www.apollographql.com/)**  
  **GraphQL platform with client SDKs, server, and federation**—provides a typed query language where clients specify exactly what data they need . **GraphQL characteristics**: single endpoint, type system, introspection, no built-in caching, always returns HTTP 200 even on errors [citation:15]. **Best for**: teams wanting flexible data fetching across multiple services with a mature GraphQL ecosystem—accepting that GraphQL is not a full query language like SQL (no transitive closure) and caching is complex [citation:15].

- **[Hasura Cloud](https://hasura.io/)**  
  **Managed GraphQL Engine with instant APIs over databases**—V3 (DDN) supports PostgreSQL, MongoDB, ClickHouse, and MS SQL Server; custom business logic via TypeScript, Python, and Go Connector SDKs [citation:6]. **V2**: current stable GraphQL Engine—Apache 2.0 open source [citation:6]. **Best for**: teams wanting instant GraphQL APIs over multiple data sources with custom business logic—accepting that V3 is the future direction and V2 remains the stable production path [citation:6].

- **[Supabase](https://supabase.com/)**  
  **Auto-generated REST and GraphQL APIs over Postgres**—**Data API** exposes tables via PostgREST and pg_graphql [citation:7]. **Critical 2026 change**: new tables in `public` schema will **no longer be exposed automatically**—starting May 30, 2026, the opt-out becomes default for new projects; October 30, 2026 for existing projects [citation:7]. **Explicit Postgres GRANT required** for new tables to be reachable via Data API [citation:7]. **Direct Postgres connections (psql, ORM, connection string) are unaffected** [citation:7]. **Best for**: teams wanting instant REST/GraphQL APIs over Postgres—accepting the new explicit-grant model for table exposure [citation:7].

- **[Pinecone](https://www.pinecone.io/)**  
  **Serverless vector database with metadata filtering API**—query language is API parameters (`topK`, `filter`, `includeMetadata`, `includeValues`) rather than a DSL. **Performance benchmark**: **4.2ms P50**, **18.5ms P99**, **99.2% recall@10**, **3,800 QPS at 10M vectors** [citation:8]. **Best for**: teams wanting serverless vector search with simple API parameters—accepting that it is not a general-purpose search DSL platform [citation:8].

- **[Weaviate Cloud](https://weaviate.io/)**  
  **Managed vector database with GraphQL and REST APIs**—**hybrid search** (BM25 + vector) available on all plans [citation:9]. **Pricing**: **Flex from $45/month** (unlimited objects, 7-day backup retention, HA/replication); **Premium (Shared)** contact sales (30-day backup, 4-hour SLA); **Premium (Dedicated)** contact sales (45-day backup, HIPAA, 1-hour SLA) [citation:9]. **Vector dimensions**: from **$0.00465/1M** (Flex), **$0.003875/1M** (Plus/Premium Shared), **$0.002718/1M** (Premium Dedicated) [citation:9]. **Storage**: from **$0.12/GiB** (Flex), **$0.10/GiB** (Plus/Premium Shared), **$0.33/GiB** (Premium Dedicated) [citation:9]. **Performance benchmark**: **5.8ms P50**, **24.1ms P99**, **97.8% recall@10**, **2,700 QPS at 10M vectors** [citation:8]. **Best for**: teams wanting hybrid search with GraphQL/REST APIs—accepting that vector dimension and storage pricing scale with dataset size [citation:9].

## Open-Source GitHub Projects

- **[Meilisearch (open source)](https://github.com/meilisearch/meilisearch)**  
  **Lightning-fast, typo-tolerant search engine**—**MIT for Community Edition**, **BUSL-1.1 for Enterprise Edition** [citation:1]. **Features**: typo tolerance by default, orderable and custom ranking rules, query field weights, faceted search, geo search, filtering with SQL-like syntax, distinct attributes, document joins/hydration, embedding generation (OpenAI, HuggingFace, Ollama, REST embedders), multi-index and federated search [citation:1]. **Performance benchmark**: **3ms simple query**, **10ms complex**, **15ms faceted**, **20ms at 1M records** [citation:11]. **Setup**: simple—lower resource usage than Elasticsearch [citation:11]. **Limitations**: fewer advanced features than Elasticsearch, smaller ecosystem [citation:11]. **Best for**: teams wanting Algolia-like search on-premise with simple setup and low resource usage—accepting moderate scale limits (<10M records recommended) [citation:11].

- **[Typesense (open source)](https://github.com/typesense/typesense)**  
  **Fully open-source (GPL-3) typo-tolerant search engine**—no limits on records or operations when self-hosted [citation:1][citation:13]. **Features**: typo tolerance, custom ranking rules, query field weights, faceted search (faceted fields must be searchable; faceting can take seconds when >10M facet values), geo search, filtering, distinct attributes, document joins/hydration, embedding generation (built-in ONNX, OpenAI, Azure OpenAI, GCP Vertex AI) [citation:1]. **Performance benchmark**: **3ms simple query**, **10ms complex**, **15ms faceted**, **20ms at 1M records** [citation:11]. **Upgrade path**: documents automatically reindexed on upgrade [citation:1]. **Limitations**: **no federated search** (multi-index returns separate result sets); ranking rule order cannot be changed [citation:1]. **Best for**: teams wanting a fully open-source Algolia alternative with typo tolerance and no per-record limits—accepting no federated search and limited ranking customization [citation:1].

- **[Hasura GraphQL Engine (open source)](https://github.com/hasura/graphql-engine)**  
  **Open-source GraphQL Engine (Apache 2.0)**—V3 (DDN) supports PostgreSQL, MongoDB, ClickHouse, MS SQL Server; custom business logic via TypeScript, Python, and Go Connector SDKs [citation:6]. **V2**: current stable version—Apache 2.0 [citation:6]. **Instant GraphQL APIs**: queries, mutations, subscriptions over tracked tables with row/column permissions. **Best for**: teams wanting instant GraphQL APIs over multiple data sources with custom business logic—accepting that V3 is the future direction [citation:6].

- **[Supabase (open source)](https://github.com/supabase/supabase)**  
  **Open-source Firebase alternative with auto-generated REST/GraphQL APIs**—Data API exposes tables via PostgREST and pg_graphql [citation:7]. **2026 change**: new tables require **explicit Postgres GRANT** to be reachable via Data API [citation:7]. **Best for**: teams wanting instant APIs over Postgres with full data ownership—accepting the explicit-grant model for table exposure [citation:7].

- **[Elasticsearch (open source)](https://github.com/elastic/elasticsearch)**  
  **Distributed search and analytics engine**—**AGPLv3 / SSPL / ELv2** licensing [citation:1]. **Query DSL**: the most comprehensive JSON-based search query language—full-text (`match`, `multi_match`, `query_string`), term-level (`term`, `range`, `exists`), compound (`bool`), joining (`nested`, `has_child`, `has_parent`), function score [citation:1]. **Typo tolerance**: requires explicit fuzzy queries (not default) [citation:1]. **Ranking**: custom ranking via function score queries; orderable ranking rules not supported natively [citation:1]. **Performance benchmark**: **5ms simple query**, **15ms complex**, **20ms faceted**, **25ms at 1M records** [citation:11]. **Best for**: teams needing the most feature-complete search DSL and complex queries—accepting resource intensity, complex setup, and higher operational cost [citation:11].

- **[Apache Lucene](https://github.com/apache/lucene)**  
  **Java search library**—the indexing and search core beneath Elasticsearch and Solr. **Capabilities**: full-text search, vector search, faceting, highlighting. **Best for**: Java developers wanting to embed search capabilities without a full platform.

### Additional Strong Open-Source Options

- **OpenSearch** — Community-driven, Apache-2.0 search and analytics suite—forked from Elasticsearch 7.10.2. **Query DSL**: compatible with Elasticsearch Query DSL with SQL and PPL (Piped Processing Language) support. **Best for**: teams wanting Elasticsearch-compatible query DSL without SSPL licensing.
- **Apache Solr** — Open-source search platform built on Lucene—provides faceted search, hit highlighting, and rich document handling. **Best for**: teams wanting a mature search platform with strong administrative UI.

**Frameworks for building custom systems**: For **typo-tolerant search with simple setup**, **Meilisearch** provides MIT-licensed community edition with typo tolerance by default and low resource usage—accepting moderate scale limits [citation:1][citation:11]. For **fully open-source search with no per-record limits**, **Typesense** provides GPL-3 licensed engine with built-in embedding generation—accepting no federated search [citation:1][citation:13]. For **instant GraphQL APIs over databases**, **Hasura** provides Apache 2.0 GraphQL Engine with V3 supporting PostgreSQL, MongoDB, ClickHouse, and MS SQL Server [citation:6]. For **the most feature-complete search query DSL**, **Elasticsearch** provides JSON-based Query DSL with full-text, term-level, compound, joining, and function score queries—accepting resource intensity and operational complexity [citation:1][citation:11]. **No open-source project matches Algolia's hosted service with zero infrastructure management**—Algolia handles infrastructure, performance, and reliability as part of the subscription [citation:2].

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Search DSLs vs. GraphQL vs. vector APIs are distinct**: **Elasticsearch Query DSL** is a JSON-based structured query language for full-text and analytics [citation:1]. **Hasura** and **Apollo** provide **GraphQL**—a typed query language where clients specify exactly what data they need [citation:6]. **Pinecone** and **Weaviate** provide **vector search APIs**—parameter-based retrieval rather than a full query DSL [citation:8][citation:9]. These solve different problems and are not interchangeable.
- **Algolia billing has nuances that affect cost**: **Standard replicas add records** (primary 10K + 2 replicas = 30K records); **three highest-record days are discarded** for reindexing headroom; **bundling up to 50 queries in one request counts as one request**—the largest cost lever [citation:12]. **Debouncing keystrokes** reduces requests in search-as-you-type implementations [citation:12].
- **Meilisearch Cloud RAM is the primary sizing bottleneck**: Meilisearch keeps indexes in memory—choose a tier with enough RAM to hold your index comfortably [citation:4]. **Search volume does not affect compute cost**—you pay for provisioned resources regardless of how many searches you run [citation:4]. **Disk minimum is 32 GiB** at **$0.165/GiB** [citation:4].
- **Typesense Cloud HA multiplies node count**: A highly available cluster runs **3–7 nodes** in its region—node-hour price must be multiplied by node count [citation:3]. **Bandwidth is billed per cluster, per region** at that region's price [citation:3].
- **Supabase's Data API table exposure is changing in 2026**: New tables in `public` schema will **no longer be exposed automatically**—explicit Postgres GRANT required [citation:7]. **Direct Postgres connections (psql, ORM, connection string) are unaffected** [citation:7].
- **Elasticsearch typo tolerance requires explicit fuzzy queries**: Unlike Meilisearch and Typesense where typo tolerance is default, Elasticsearch requires fuzzy queries to be specified [citation:1]. **Ranking rules cannot be ordered** like Meilisearch—custom ranking is via function score queries [citation:1].
- **Hasura V3 is the future direction**: V3 (DDN) supports PostgreSQL, MongoDB, ClickHouse, and MS SQL Server with custom business logic via TypeScript, Python, and Go Connector SDKs [citation:6]. **V2 remains the current stable production path** [citation:6].

---

**Made for developers, search engineers, and platform teams evaluating search query DSL and API infrastructure.**  
Let's make query API choices more open, DSL-aware, and honestly scoped.
