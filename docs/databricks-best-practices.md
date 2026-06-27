# Azure Databricks Best Practices

## 1. Lakehouse architecture

Organize data by quality and intended use, not merely by storage folders.

- **Bronze:** immutable or replayable source-aligned data with ingestion metadata.
- **Silver:** validated, deduplicated, standardized, and conformed domain data.
- **Gold:** business-ready aggregates and data products optimized for consumers.

Define ownership, contracts, service levels, retention, and access rules for each published table. Avoid forcing every workload through layers that add no business or control value; document justified exceptions.

## 2. Workspace and governance

- Isolate production from development with separate workspaces, accounts/subscriptions, or other boundaries appropriate to risk.
- Use Unity Catalog as the governance plane for catalogs, schemas, tables, volumes, functions, lineage, and permissions.
- Structure catalogs around isolation and governance needs; structure schemas around cohesive domains or products.
- Grant privileges to Microsoft Entra groups, not individual users.
- Use service principals or managed identities for automation and workload identities.
- Apply least privilege, dynamic views/column controls where needed, and governed external locations.
- Classify sensitive data and periodically review permissions, ownership, and unused grants.

## 3. Code and repository practices

- Keep production logic in version-controlled Python packages and SQL files; use notebooks primarily as thin entry points and for exploration.
- Do not import production code from another interactive notebook.
- Package and test shared logic, then install a versioned artifact in jobs.
- Keep workspace paths, catalog names, and storage locations out of business logic.
- Promote the same source commit and artifact across environments.
- Use Databricks Asset Bundles, Terraform, or equivalent infrastructure-as-code automation for jobs and workspace resources.

## 4. Compute

- Use job compute for scheduled production workloads and all-purpose compute for interactive development.
- Apply cluster policies to constrain runtime versions, node types, autoscaling, tags, security mode, and cost.
- Prefer current supported long-term-support runtimes unless a tested feature requires another version.
- Use autoscaling for variable workloads, but set realistic minimums, maximums, and auto-termination.
- Select worker types for the bottleneck: general purpose, memory optimized, compute optimized, or accelerated.
- Use pools or serverless capabilities when they meet security, compatibility, startup, and cost requirements.
- Attribute spend with required tags and review DBU, VM, storage, and network costs together.

## 5. Delta table design

- Use managed tables by default when lifecycle should be governed by the platform; use external tables where independent storage lifecycle is required.
- Choose partitioning only for meaningful pruning at scale; avoid high-cardinality partitions.
- Use liquid clustering or other supported layout optimization based on workload evidence where appropriate.
- Schedule or enable compaction for workloads that generate small files.
- Use constraints and expectations to enforce known invariants.
- Treat table properties, retention, change data feed, and schema evolution as governed configuration.
- Never shorten deleted-file retention without checking concurrent readers, streams, time travel, and recovery requirements.

## 6. Jobs and workflows

- Model workflows as small tasks with explicit inputs, outputs, dependencies, timeouts, retries, and owners.
- Prefer task values or durable control tables for small metadata; pass datasets through tables or storage, not notebook output.
- Use repair/rerun features only when task outputs are idempotent.
- Configure maximum concurrent runs to prevent unsafe overlap.
- Separate backfill compute and parameters from normal scheduled runs.
- Pin production jobs to a known code version rather than a mutable branch.
- Add health rules for excessive runtime, backlog, or streaming latency.

## 7. Security

- Use secret scopes backed by Key Vault only when identity-based access is unavailable.
- Do not expose secrets in notebooks, Spark configuration, widgets, logs, or environment dumps.
- Restrict outbound access and public networking according to the threat model; use private connectivity for dependent Azure services where required.
- Use Unity Catalog external locations and storage credentials instead of distributing storage keys or broad SAS tokens.
- Keep personal access tokens short-lived and avoid them for production automation when stronger identity options exist.
- Enable audit-log delivery and monitor privileged operations, token use, permission changes, and data access.

## 8. Reliability and data quality

- Make batch writes idempotent and streaming sinks restartable from durable checkpoints.
- Capture input versions/files, target Delta versions, run ID, code version, row counts, and quality outcomes.
- Quarantine bad records with enough context to correct and replay them.
- Fail on contract-breaking quality conditions; warn or quarantine only where policy explicitly permits it.
- Design late-data, deletion, correction, and replay behavior before production.
- Use transactional control tables or Delta history rather than ad hoc files for operational state.

## 9. Observability

Centralize job, cluster, audit, query, and data-quality telemetry. A useful operational view includes:

- job and task success rate, duration, queue/startup time, retries, and SLA;
- batch freshness, source/target counts, rejected rows, and reconciliation;
- input bytes, shuffle, spill, skew, file counts, and streaming backlog;
- cluster utilization, DBUs, cloud infrastructure cost, and cost per data product;
- catalog permission changes and sensitive data access.

Correlate these signals with ADF pipeline run IDs and the deployed code version. Alerts should link to an owner and runbook.

## 10. CI/CD and testing

- Run unit tests, formatting, linting, type checks, dependency scans, and secret scans on pull requests.
- Validate bundle or infrastructure plans before deployment.
- Run integration tests in an isolated catalog/schema using representative synthetic data.
- Test permissions, table contracts, merge idempotency, schema evolution, checkpoint recovery, and rollback.
- Deploy with an automation identity, environment approvals, and an auditable release record.
- Perform smoke tests after deployment and keep rollback or forward-fix procedures ready.

## 11. Cost and performance workflow

1. Establish latency, throughput, reliability, and cost targets.
2. Measure a representative production workload.
3. Determine whether delay comes from startup, I/O, shuffle, skew, external systems, or inefficient code.
4. Change code, layout, runtime, or compute based on evidence.
5. Compare total cost and service-level impact, not runtime alone.

The cheapest cluster is not necessarily the cheapest workload: a larger cluster that finishes much sooner may reduce total cost, while excessive autoscaling may add no value.

## 12. Review checklist

- [ ] Unity Catalog governs production data and permissions use Entra groups.
- [ ] Production workloads run versioned package code on policy-controlled job compute.
- [ ] Delta layout, retention, optimization, and schema policy match observed access patterns.
- [ ] Jobs are idempotent, bounded, observable, and protected from unsafe overlap.
- [ ] Secrets and storage keys are replaced by workload identity where supported.
- [ ] Quality checks, lineage, audit logs, operational alerts, and runbooks are available.
- [ ] CI/CD promotes an immutable version and tests both logic and permissions.
- [ ] Cost is attributed and evaluated against data-product service levels.
