<p align="center">
  <img src="assets/banner.svg" alt="Awesome Fine-Grained Database Access Control Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Fine-Grained-Database-Access-Control/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Fine-Grained-Database-Access-Control/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Fine-Grained-Database-Access-Control?style=flat-square&color=yellow" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Fine-Grained Database Access Control

> **Curated directory of SaaS platforms, commercial tools, and open-source GitHub projects for Fine-Grained Database Access Control, Row-Level Security (RLS), Dynamic Data Masking (DDM), Identity-Aware Database Proxies, Just-in-Time (JIT) Privileged Access, and Policy-as-Code Authorization.**

**Last updated: December 2026**

This repository tracks the leading **SaaS/commercial platforms** and **open-source projects** for **Fine-Grained Database Access Control**. These database-native security policies, identity-aware proxies, dynamic masking engines, and authorization frameworks govern database queries at runtime—enforcing row-level tenant isolation, column-level PII redaction, short-lived mTLS/certificate authentication, Just-in-Time (JIT) approval workflows, and granular SQL/NoSQL query auditing across PostgreSQL, MySQL, Oracle, SQL Server, MongoDB, and analytical data warehouses (Snowflake, Databricks, BigQuery, Redshift).

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS / Hosted Platforms](#-saas--hosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **database security market** is estimated at **$9.6B–$10.0B in 2026** (growing at ~12.5% CAGR), with the specialized **data masking** segment accounting for **$1.3B–$1.5B**. The sector is **moderately to highly fragmented**—rather than a winner-take-all market, enterprises typically combine legacy database giants (Oracle, IBM, Imperva) with specialized cloud-native DSPM, zero-trust PAM proxies, and policy-as-code authorization engines.

---

## 🏢 SaaS / Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle VPD & Data Safe](https://oracle.com)** | Database-enforced fine-grained access control dynamically appending `WHERE` security predicates to SQL queries alongside sensitive-data discovery, column masking, and auditing. | Included at no extra cost with eligible OCI paid DBs; overages billed per target DB. | Free tier up to 1M audit records/month and 1,000 work requests/month per target DB. | ~$370B Market Cap ($67.36B FY26 Revenue) |
| **[Okera (Databricks Unity Catalog)](https://databricks.com)** | Universal data authorization and fine-grained governance layer enforcing attribute-based row and column security policies across analytical lakes, SQL endpoints, and AI workloads. | Core governance included free with Databricks workspaces (starts at ~$0.07/DBU compute). | Databricks Community Edition (free forever, non-production) or 14-day cloud free trial. | $236B Valuation ($8B+ Revenue Run-Rate) |
| **[Supabase (RLS & Vault)](https://supabase.com)** | Managed PostgreSQL and BaaS platform making declarative SQL `CREATE POLICY` Row-Level Security, JWT claim propagation, and encrypted column secrets first-class primitives. | Pro Plan starts at $25/month per organization + usage-based overages. | Free forever: 2 active projects, 500 MB DB, 50k MAUs, 1 GB storage, 5 GB egress (pauses after 1 week inactivity). | ~$10.5B–$11B Valuation ($170M–$400M Est. ARR) |
| **[Immuta](https://immuta.com)** | Automated Data Security Platform enforcing dynamic ABAC, row-level filtering, column masking, and differential privacy across Snowflake, Databricks, BigQuery, and Redshift. | Enterprise quote-based (typically ~$50,000+/year depending on data volume and platforms). | No free-forever tier; sales-led Proof of Concept (PoC) / trial available on request. | $1B Valuation (~$113M Est. Revenue) |
| **[StrongDM](https://strongdm.com)** | Zero-Trust Privileged Access Management (PAM) and infrastructure access platform managing SSO/MFA authentication, temporary database credentials, and full SQL query session replay. | Starts at $50/user/month (annual commitment, typically 10–20 seat minimum). | 14-day free trial (or custom enterprise PoC via sales). | $270M Valuation ($16M–$38M Est. ARR; acquired by Delinea) |
| **[Privacera](https://privacera.com)** | Cloud data security and governance platform (by the creators of Apache Ranger) providing centralized row/column-level permissions, PII discovery, and encryption. | Enterprise quote-based (scales by integrated data sources and deployment size). | No free-forever tier; sales-led free trial / PoC available on request. | ~$260M Est. Valuation ($22.7M–$38.5M Est. ARR) |
| **[Cyral](https://cyral.com)** | Cloud-native data security proxy intercepting database and warehouse connections to enforce SSO/MFA, row/column masking, query-level access policies, and activity monitoring. | Historically started at ~$50/identity or repository/month; enterprise tiers custom. | Free risk assessment / trial available via Varonis integration. | ~$25M Acquisition by Varonis ($3M–$9M Pre-acq. Est. Revenue) |
| **[Satori](https://satoricyber.com)** | Agentless DSPM and Universal Data Access Service enforcing dynamic masking, row-level filtering, and Just-in-Time (JIT) access across databases and warehouses. | Enterprise subscription (~$95,000 average ACV; scales by data sources). | No public self-serve free trial; sales-led PoC/demo via website or AWS Marketplace. | $25.25M Total Funding (Acquired by Commvault in Jul 2025) |
| **[Permit.io](https://permit.io)** | Full-stack Authorization-as-a-Service platform uniting RBAC, ABAC, and ReBAC policy modeling with a no-code UI, GitOps policy sync (OPA/Cedar), and edge PDPs. | Startup tier starts at $150/month (up to 10,000 MAUs). | Free forever: up to 1,000 MAUs, 20 tenants, 3 environments, unlimited PDPs. | $14M Total Funding (~$1.5M Est. ARR) |
| **[Cerbos Cloud](https://cerbos.dev)** | Managed control plane for the open-source Cerbos authorization engine offering collaborative YAML policy authoring, CI/CD testing, audit logs, and distributed PDPs. | Development tier starts at $25/month (100 MAPs, ~$0.25/additional MAP); Production from $933/month. | Free forever (PoC): up to 100 MAPs, 1 workspace, 2 developers, 2 PDPs, 1-week audit logs. | ~$11M–$15.3M Total Funding (Seed/Early Stage) |

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending):*

- **[PostgREST (`PostgREST/postgrest`)](https://github.com/PostgREST/postgrest)** [![GitHub_Stars](https://img.shields.io/github/stars/PostgREST/postgrest?style=social&color=white)](https://github.com/PostgREST/postgrest/stargazers)  
  Standalone web server turning PostgreSQL databases directly into a RESTful API, automatically decoding bearer JWT claims into session variables (`request.jwt.claims`) to drive PostgreSQL Row-Level Security (RLS).

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub_Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Universal semantic layer enforcing dynamic row-level security (`queryRewrite`) and member-level visibility rules across analytical SQL warehouses and BI dashboards.

- **[Teleport (`gravitational/teleport`)](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Zero-Trust Infrastructure Access and Privileged Access Management (PAM) platform issuing short-lived mTLS database certificates, Slack JIT access approvals, and full SQL query audit logs.

- **[Casbin (`casbin/casbin`)](https://github.com/casbin/casbin)** [![GitHub_Stars](https://img.shields.io/github/stars/casbin/casbin?style=social&color=white)](https://github.com/casbin/casbin/stargazers)  
  Powerful, efficient authorization library supporting ACL, RBAC, ABAC, and ReBAC models across Go, Python, Node.js, Java, and Rust, with adapters for SQL/ORM row-level filtering.

- **[Microsoft Presidio (`microsoft/presidio`)](https://github.com/microsoft/presidio)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  PII detection and anonymization SDK scanning database exports, CDC streams, and query outputs to redact SSNs, credit cards, phone numbers, and names in real time.

- **[Open Policy Agent (`open-policy-agent/opa`)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF graduated policy-as-code engine supporting **Partial Evaluation**, which compiles Rego ABAC policies directly into SQL `WHERE` clauses (`Prisma` / `SQLAlchemy` / `PostgreSQL`) for pushdown row filtering.

- **[OpenBao (`openbao/openbao`)](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Open-source secrets management and encryption-as-a-service platform dynamically generating short-lived, auto-expiring PostgreSQL/MySQL/MongoDB credentials alongside column-level Format-Preserving Encryption (FPE).

- **[SpiceDB (`authzed/spicedb`)](https://github.com/authzed/spicedb)** [![GitHub_Stars](https://img.shields.io/github/stars/authzed/spicedb?style=social&color=white)](https://github.com/authzed/spicedb/stargazers)  
  Google Zanzibar-inspired Relationship-Based Access Control (ReBAC) database resolving complex organizational hierarchies and shared-record permissions before or alongside database queries.

- **[ProxySQL (`sysown/proxysql`)](https://github.com/sysown/proxysql)** [![GitHub_Stars](https://img.shields.io/github/stars/sysown/proxysql?style=social&color=white)](https://github.com/sysown/proxysql/stargazers)  
  High-performance protocol-aware proxy for MySQL/MariaDB featuring regex-based query rules, query rewriting, firewall blocking, and per-user connection routing.

- **[OpenFGA (`openfga/openfga`)](https://github.com/openfga/openfga)** [![GitHub_Stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers)  
  CNCF Zanzibar-inspired fine-grained authorization system designed for high-throughput ReBAC permission checks and relationship-based data filtering.

- **[Ory Keto (`ory/keto`)](https://github.com/ory/keto)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/keto?style=social&color=white)](https://github.com/ory/keto/stargazers)  
  Open-source Google Zanzibar-based permission server providing low-latency gRPC/REST APIs for fine-grained ReBAC access control.

- **[Cerbos (`cerbos/cerbos`)](https://github.com/cerbos/cerbos)** [![GitHub_Stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers)  
  Self-hosted authorization engine written in Go featuring a **Query Plan API** that translates YAML attribute/role policies into abstract syntax trees for database-level row filtering.

- **[PgBouncer (`pgbouncer/pgbouncer`)](https://github.com/pgbouncer/pgbouncer)** [![GitHub_Stars](https://img.shields.io/github/stars/pgbouncer/pgbouncer?style=social&color=white)](https://github.com/pgbouncer/pgbouncer/stargazers)  
  Lightweight connection pooler for PostgreSQL supporting per-user authentication, `auth_query` credential lookups, and transaction-level session isolation.

- **[HashiCorp Boundary (`hashicorp/boundary`)](https://github.com/hashicorp/boundary)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers)  
  Identity-based privileged access management service orchestrating session-based, dynamic-credential database connections without exposing network ports or static passwords.

- **[Supavisor (`supabase/supavisor`)](https://github.com/supabase/supavisor)** [![GitHub_Stars](https://img.shields.io/github/stars/supabase/supavisor?style=social&color=white)](https://github.com/supabase/supavisor/stargazers)  
  Cloud-native, multi-tenant PostgreSQL connection pooler built in Elixir for high-concurrency serverless and RLS-backed applications.

- **[Apache Polaris (`apache/polaris`)](https://github.com/apache/polaris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Open-source Apache Iceberg REST catalog implementing fine-grained table/namespace RBAC and credential vending for analytical lakehouse databases.

- **[Cedar (`cedar-policy/cedar`)](https://github.com/cedar-policy/cedar)** [![GitHub_Stars](https://img.shields.io/github/stars/cedar-policy/cedar?style=social&color=white)](https://github.com/cedar-policy/cedar/stargazers)  
  Fast, formally verified authorization policy language and evaluation engine created by AWS in Rust for expressive, analyzable RBAC and ABAC permission rules.

- **[pgAudit (`pgaudit/pgaudit`)](https://github.com/pgaudit/pgaudit)** [![GitHub_Stars](https://img.shields.io/github/stars/pgaudit/pgaudit?style=social&color=white)](https://github.com/pgaudit/pgaudit/stargazers)  
  Essential PostgreSQL extension providing granular session and object-level SQL audit logging (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `DDL`) required for SOX, PCI-DSS, HIPAA, and GDPR compliance.

- **[Lakekeeper (`lakekeeper/lakekeeper`)](https://github.com/lakekeeper/lakekeeper)** [![GitHub_Stars](https://img.shields.io/github/stars/lakekeeper/lakekeeper?style=social&color=white)](https://github.com/lakekeeper/lakekeeper/stargazers)  
  Apache Iceberg REST catalog written in Rust featuring built-in OpenFGA integration for fine-grained lakehouse access control.

- **[Apache Ranger (`apache/ranger`)](https://github.com/apache/ranger)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Enterprise-grade data security framework enforcing centralized row-level filtering, dynamic column masking, and tag-based access policies across Trino, Presto, Spark, Hive, and Kafka.

- **[Hoop.dev (`hoophq/hoop`)](https://github.com/hoophq/hoop)** [![GitHub_Stars](https://img.shields.io/github/stars/hoophq/hoop?style=social&color=white)](https://github.com/hoophq/hoop/stargazers)  
  Developer-first database and server access gateway featuring Zero-Trust SSO/MFA, AI-assisted PII data masking on query results, peer-review approvals, and session recording.

- **[pg_tle (`aws/pg_tle`)](https://github.com/aws/pg_tle)** [![GitHub_Stars](https://img.shields.io/github/stars/aws/pg_tle?style=social&color=white)](https://github.com/aws/pg_tle/stargazers)  
  PostgreSQL Trusted Language Extensions enabling teams to deploy custom security hooks, password checks, and fine-grained policy functions safely in managed or self-hosted Postgres.

- **[PostgreSQL Row-Level Security (`postgres/postgres`)](https://github.com/postgres/postgres)** [![GitHub_Stars](https://img.shields.io/github/stars/postgres/postgres?style=social&color=white)](https://github.com/postgres/postgres/stargazers)  
  Flagship database-native fine-grained security engine enforcing `CREATE POLICY` row filtering (`USING` / `WITH CHECK`) and column-level `SELECT`/`UPDATE` privileges directly inside PostgreSQL.

- **[PostgreSQL Anonymizer (`dalibo/postgresql_anonymizer`)](https://gitlab.com/dalibo/postgresql_anonymizer)**  
  Industry-standard open-source PostgreSQL extension developed by Dalibo providing **Dynamic Data Masking** (`SECURITY LABEL FOR anon`), static anonymization, and synthetic PII generation per database role.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update entries. Keep descriptions factual, include official links, and follow the existing formatting.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Fine-Grained-Database-Access-Control&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Fine-Grained-Database-Access-Control&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Fine-Grained Database Access Control**! If you found this curated list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize or contribute
- 📢 **Share** it with your team and community
- ☕ **Buy me a coffee / Sponsor** on the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Fine-Grained-Database-Access-Control&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Fine-Grained-Database-Access-Control_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Fine-Grained-Database-Access-Control_growth.svg">
  </picture>
</a>
