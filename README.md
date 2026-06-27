# Azure Data Engineering Best Practices

Opinionated, production-focused standards for building secure, reliable, observable, and cost-efficient data platforms on Azure.

## Practice guides

| Area | Guide | Primary concerns |
|---|---|---|
| Python | [Python best practices](docs/python-best-practices.md) | Packaging, configuration, quality, testing, logging |
| PySpark | [PySpark best practices](docs/pyspark-best-practices.md) | DataFrames, partitions, joins, Delta Lake, testing |
| Azure Data Factory | [ADF best practices](docs/adf-best-practices.md) | Orchestration, metadata-driven design, security, CI/CD |
| Azure Databricks | [Databricks best practices](docs/databricks-best-practices.md) | Lakehouse architecture, governance, compute, operations |

## Architecture principles

1. **Security by default** — use Microsoft Entra ID, managed identities, Azure Key Vault, private networking, least privilege, and centralized governance.
2. **Data products, not file drops** — assign owners, contracts, quality expectations, service levels, and lifecycle policies to every curated dataset.
3. **Idempotent processing** — rerunning the same workload with the same inputs must not duplicate or corrupt data.
4. **Layered lakehouse** — retain source fidelity in bronze, validate and standardize in silver, and publish business-ready data in gold.
5. **Metadata-driven orchestration** — keep reusable pipeline logic separate from dataset-specific configuration.
6. **Observability as a feature** — emit structured logs, run identifiers, lineage, data-quality metrics, and actionable alerts.
7. **Everything as code** — version code, infrastructure, configuration, permissions, tests, and deployment definitions.
8. **Cost is an architecture metric** — measure cost per pipeline, data product, and workload; optimize only with evidence.

## Reference flow

```text
Sources -> ADF ingestion/orchestration -> ADLS Gen2 bronze
       -> Databricks + PySpark -> Delta silver -> Delta gold
       -> SQL, BI, ML, APIs, and downstream data products

Cross-cutting: Entra ID | Key Vault | Unity Catalog | Azure Monitor
               CI/CD    | lineage   | quality       | FinOps
```

## Definition of done

A production data workload is complete only when it has:

- an accountable owner and documented data contract;
- repeatable infrastructure and deployment automation;
- no embedded secrets or environment-specific identifiers;
- unit, integration, and data-quality tests;
- restart, retry, timeout, and backfill behavior;
- structured telemetry, operational dashboards, and alerts;
- lineage, access controls, retention, and classification;
- a runbook covering common failures and recovery;
- measured performance and an agreed cost/service-level target.

These guides are guardrails, not substitutes for engineering judgment. Record justified exceptions as architecture decisions and revisit them periodically.
