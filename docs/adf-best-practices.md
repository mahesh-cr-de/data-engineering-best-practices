# Azure Data Factory Best Practices

## 1. Define ADF's role

Use Azure Data Factory (ADF) for orchestration, movement, dependency management, and control flow. Keep substantial business transformations in an appropriate compute engine such as Azure Databricks or SQL. This keeps pipelines understandable and transformation logic testable.

## 2. Factory and environment strategy

- Use separate development, test, and production environments with isolated identities and data boundaries.
- Deploy a single versioned factory definition through CI/CD; do not make production edits in the portal.
- Parameterize environment-specific resource names, endpoints, integration runtimes, and Key Vault references.
- Prefer Bicep or Terraform for infrastructure and permissions.
- Apply naming and tagging standards for ownership, environment, data classification, and cost allocation.
- Protect production with approvals, branch policies, and least-privileged deployment identities.

## 3. Reusable pipeline design

- Build small pipelines with one responsibility and compose them using Execute Pipeline.
- Use metadata-driven ingestion when many sources follow the same operational pattern.
- Store dataset configuration in a governed control table rather than cloning pipelines.
- Pass values through parameters; use variables only for mutable pipeline state and avoid unsafe mutation in parallel loops.
- Keep expressions short. Move complex rules into tested code or a metadata layer.
- Use consistent naming, annotations, descriptions, folder hierarchy, and ownership metadata.

A useful control table may contain:

| Field | Purpose |
|---|---|
| `source_name` | Stable dataset identifier |
| `source_type` | SQL, REST, file, and so on |
| `source_object` | Table, endpoint, or path |
| `target_path` | Governed landing location |
| `load_type` | Full, watermark, CDC |
| `watermark_column` | Incremental cursor |
| `schema_version` | Expected contract version |
| `enabled` | Operational switch |
| `owner` | Accountable support contact |

## 4. Incremental ingestion

- Prefer source-native change tracking or CDC where available.
- For watermark loads, read the previous committed watermark, establish an upper bound, copy that closed interval, validate the target, then commit the new watermark.
- Do not advance state before the data write and validation succeed.
- Make reruns safe using deterministic paths, staging plus atomic promotion, or target upserts.
- Persist run history, lower/upper bounds, source counts, target counts, and status.
- Design backfills as bounded runs that do not overwrite current state accidentally.

## 5. Copy activity and integration runtime

- Select only required columns and push filters to the source.
- Partition large copies on a suitable indexed key and tune parallelism against source, network, runtime, and sink limits.
- Use self-hosted integration runtime only when private/on-premises connectivity requires it; deploy it for high availability and monitor capacity.
- Use Azure integration runtime with managed virtual network and private endpoints where appropriate.
- Stage data only when it materially improves reliability, compatibility, or performance.
- Set explicit timeouts and validate performance with representative volume.

## 6. Security

- Use managed identities or workload identities for linked services whenever supported.
- Reference secrets from Azure Key Vault; never place secret values in parameters, global parameters, logs, or source control.
- Use private endpoints, managed virtual networks, firewalls, and disabled public access according to the threat model.
- Grant identities minimum data-plane and control-plane permissions.
- Separate authoring, deployment, and runtime identities.
- Enable diagnostic logs and audit changes to factories, linked services, triggers, and permissions.
- Treat pipeline output as potentially sensitive because activity responses can expose data.

## 7. Reliability and failure handling

- Set retries only for transient failures and pair them with appropriate intervals and activity timeouts.
- Route failures to a standard handler that records context and sends an actionable alert.
- Preserve the original failure; notification failure must not hide it.
- Use dependency conditions deliberately: success, failure, completion, and skip have different meanings.
- Avoid deeply nested activities and large ForEach bodies; delegate work to child pipelines.
- Limit concurrency to protect source and destination systems.
- Define trigger overlap behavior and ensure workloads remain correct if duplicate events occur.

Every alert should identify the factory, pipeline, run ID, activity, environment, dataset, error category, and a link to the runbook or monitoring view.

## 8. Monitoring and operations

- Send diagnostics to a centralized Log Analytics workspace and retain them according to operational and audit needs.
- Correlate ADF run IDs with Databricks job run IDs and downstream batch IDs.
- Monitor success rate, duration, queue time, data volume, throughput, retries, integration runtime utilization, and freshness SLA.
- Alert on service-level impact and repeated failure patterns, not every harmless retry.
- Maintain runbooks for source unavailability, credential failure, schema drift, partial writes, backlog, and backfill.
- Review disabled triggers and stale pipelines regularly.

## 9. CI/CD

Recommended flow:

1. Developers work in feature branches connected to the development factory.
2. Pull requests validate naming, JSON/templates, references, security policy, and deployment artifacts.
3. A versioned artifact is created once.
4. The same artifact is promoted through test and production with environment parameters.
5. Deployment safely handles triggers, smoke tests critical connections, and records the release version.

Include rollback procedures for both factory definitions and incompatible data/schema changes. Deployment rollback alone cannot undo data mutations.

## 10. Review checklist

- [ ] Pipeline logic is reusable and configuration is externalized.
- [ ] Incremental state advances only after successful validation.
- [ ] Reruns, duplicate triggers, and partial failures are safe.
- [ ] Linked services use managed identity and Key Vault where possible.
- [ ] Network paths and integration runtimes meet security and availability needs.
- [ ] Concurrency, retry, and timeout values protect dependent systems.
- [ ] Central logs, correlation IDs, alerts, and runbooks are in place.
- [ ] Production is deployed through tested, versioned automation.
