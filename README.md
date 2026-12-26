# Awesome-Fine-Grained-Database-Access-Control

# Top Fine-Grained Database Access Control Ecosystem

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

- **[Oracle Virtual Private Database (VPD) & Oracle Data Safe](https://oracle.com)**  
  Database-enforced fine-grained access control dynamically appending `WHERE` security predicates to SQL queries alongside automated sensitive-data discovery, column masking, and activity auditing.

- **[Cyral](https://cyral.com)**  
  Cloud-native data security proxy intercepting database and warehouse connections to enforce SSO/MFA, row/column masking, query-level access policies, and real-time data activity monitoring.

- **[Satori](https://satoricyber.com)**  
  Agentless Data Security Posture Management (DSPM) and Universal Data Access Service enforcing dynamic masking, row-level filtering, and Just-in-Time (JIT) access across databases and warehouses without code changes.

- **[Immuta](https://immuta.com)**  
  Automated Data Security Platform enforcing dynamic attribute-based access control (ABAC), row-level filtering, column masking, and differential privacy across Snowflake, Databricks, BigQuery, and Redshift.

- **[Privacera](https://privacera.com)**  
  Cloud data security and governance platform (built by the creators of Apache Ranger) providing centralized row/column-level permissions, PII discovery, and encryption across cloud databases and data lakes.

- **[Okera (by Databricks / Unity Catalog)](https://databricks.com)**  
  Universal data authorization and fine-grained governance layer enforcing attribute-based row and column security policies across analytical lakes, SQL endpoints, and AI workloads.

- **[StrongDM](https://strongdm.com)**  
  Zero-Trust Privileged Access Management (PAM) and infrastructure access platform managing SSO/MFA authentication, temporary database credentials, and full SQL query session replay.

- **[Supabase (PostgreSQL Row-Level Security & Vault)](https://supabase.com)**  
  Managed PostgreSQL and Backend-as-a-Service platform making declarative SQL `CREATE POLICY` Row-Level Security, JWT claim propagation, and encrypted column secrets first-class primitives.

- **[Permit.io](https://permit.io)**  
  Full-stack Authorization-as-a-Service platform uniting RBAC, ABAC, and ReBAC policy modeling with a no-code UI, GitOps policy sync (OPA/Cedar), and low-latency edge PDPs.

- **[Cerbos Cloud](https://cerbos.dev)**  
  Managed control plane for the open-source Cerbos authorization engine offering collaborative YAML policy authoring, CI/CD testing, audit logs, and globally distributed policy decision points.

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
