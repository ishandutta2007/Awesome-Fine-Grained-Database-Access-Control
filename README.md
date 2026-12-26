# Awesome-Fine-Grained-Database-Access-Control

## Top Fine-Grained Database Access Control Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Database Row-Level Security (RLS) & Column-Level Permissions, Dynamic Data Masking & PII Redaction, Identity-Aware Database Access Proxies, Just-in-Time (JIT) Privileged Credentials & Policy-as-Code Enforcement*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Fine-Grained Database Access Control**. These database-native security policies, identity-aware proxies, dynamic masking extensions, and authorization engines govern database queries at runtime—enforcing row-level tenant isolation, column-level PII masking, short-lived certificate authentication, Just-in-Time (JIT) approval workflows, and granular query auditing across PostgreSQL, MySQL, Oracle, SQL Server, MongoDB, and analytical warehouses.



**Examples** include Oracle Virtual Private Database (VPD & Data Safe), Cyral, Satori, Immuta, Privacera, Okera (Databricks Unity Catalog), StrongDM, Supabase RLS (Row-Level Security), Permit.io, and Cerbos Cloud (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, database-native RLS & dynamic masking extensions (PostgreSQL Row-Level Security, PostgreSQL Anonymizer, pgAudit, pg_tle, Supavisor), zero-trust database access proxies & PAM gateways (Teleport, Hoop.dev, Boundary, ProxySQL, PgBouncer), lakehouse & distributed SQL row/column security (Apache Ranger, Lakekeeper/Apache Polaris, Cube), and policy-as-code authorization engines (Open Policy Agent, OpenFGA, SpiceDB, Cerbos, Cedar) — ideal for DBAs, database security architects, platform engineers, and backend developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[PostgreSQL Row-Level Security (`RLS`) & Column-Level `GRANT` (`postgres/postgres`)](https://github.com)**  

  Flagship database-native fine-grained security engine enforcing `CREATE POLICY` row filtering (`USING` / `WITH CHECK`) and column-level `SELECT`/`UPDATE` privileges directly inside PostgreSQL for every SQL query.



- **[PostgreSQL Anonymizer (`dalibo/postgresql_anonymizer`)](https://github.com)**  

  Industry-standard open-source PostgreSQL extension developed by Dalibo providing **Dynamic Data Masking** (`SECURITY LABEL FOR anon`), static anonymization, and synthetic PII generation per database role.



- **[Teleport (`gravitational/teleport`)](https://github.com)**  

  Premier open-source Zero-Trust Infrastructure Access and Privileged Access Management (PAM) platform (StrongDM/Cyral alternative) issuing short-lived mTLS database certificates, Slack JIT access approvals, and full SQL query audit logs.



- **[Hoop.dev (`hoophq/hoop`)](https://github.com)**  

  Modern, developer-first open-source database and server access gateway featuring Zero-Trust SSO/MFA, AI-assisted PII data masking on query results, peer-review approvals, and session recording.



- **[HashiCorp Boundary (`hashicorp/boundary`)](https://github.com)**  

  Open-source identity-based privileged access management service orchestrating session-based, dynamic-credential database connections via OpenBao/Vault without exposing network ports or static passwords.



- **[Supavisor (`supabase/supavisor`) & PostgREST (`PostgREST/postgrest`)](https://github.com)**  

  High-concurrency open-source PostgreSQL connection pooler and REST API server automatically decoding bearer JWT claims into session variables (`request.jwt.claims`) to drive PostgreSQL RLS policies.



- **[Apache Ranger (`apache/ranger`)](https://github.com)**  

  Enterprise-grade open-source data security framework enforcing centralized row-level filtering, dynamic column masking, and tag-based access policies across Trino, Presto, Spark, Hive, and Kafka.



- **[pgAudit (`pgaudit/pgaudit`)](https://github.com)**  

  Essential open-source PostgreSQL extension providing granular session and object-level SQL audit logging (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `DDL`) required for SOX, PCI-DSS, HIPAA, and GDPR compliance.



- **[Open Policy Agent (`open-policy-agent/opa`) & Rego SQL Filter Compilation](https://github.com)**  

  CNCF graduated policy-as-code engine supporting **Partial Evaluation**, which compiles Rego ABAC policies directly into SQL `WHERE` clauses (`Prisma` / `SQLAlchemy` / `PostgreSQL`) for pushdown row filtering.



- **[Cerbos (`cerbos/cerbos`)](https://github.com)**  

  Self-hosted open-source authorization engine written in Go featuring a **Query Plan API** that translates YAML attribute/role policies into abstract syntax trees for database-level row filtering.



- **[OpenFGA (`openfga/openfga`) & SpiceDB (`authzed/spicedb`)](https://github.com)**  

  Leading CNCF and Zanzibar-inspired Relationship-Based Access Control (ReBAC) servers resolving complex organizational hierarchies and shared-record permissions before or alongside database queries.



- **[Cedar (`cedar-policy/cedar`)](https://github.com)**  

  Fast, formally verified open-source authorization policy language and evaluation engine created by AWS in Rust for expressive, analyzable RBAC and ABAC permission rules.



- **[OpenBao (`openbao/openbao` - Database Secrets & Transform Engines)](https://github.com)**  

  Open-source secrets management and encryption-as-a-service platform dynamically generating short-lived, auto-expiring PostgreSQL/MySQL/MongoDB credentials per user session alongside column-level Format-Preserving Encryption (FPE).



- **[Cube (`cube-js/cube`)](https://github.com)**  

  Leading open-source universal semantic layer enforcing dynamic row-level security (`queryRewrite`) and member-level visibility rules across analytical SQL warehouses and BI dashboards.



- **[Apache Polaris (`apache/polaris`) & Lakekeeper (`lakekeeper/lakekeeper`)](https://github.com)**  

  Open-source Apache Iceberg REST catalogs written in Java and Rust implementing fine-grained table/namespace RBAC, credential vending, and OpenFGA integration for analytical lakehouse databases.



- **[ProxySQL (`sysown/proxysql`)](https://github.com)**  

  High-performance open-source protocol-aware proxy for MySQL/MariaDB featuring regex-based query rules, query rewriting, firewall blocking, and per-user connection routing.



- **[Spicedb/Zanzibar-style Postgres Extensions & `pg_tle` (`aws/pg_tle`)](https://github.com)**  

  Open-source PostgreSQL Trusted Language Extensions enabling teams to deploy custom security hooks, password checks, and fine-grained policy functions safely in managed or self-hosted Postgres.



- **[Microsoft Presidio (`microsoft/presidio`)](https://github.com)**  

  Open-source PII detection and anonymization SDK scanning database exports, CDC streams, and query outputs to redact SSNs, credit cards, phone numbers, and names in real time.
