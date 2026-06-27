# Python Best Practices for Data Engineering

## 1. Project structure

Build installable packages rather than collections of notebooks or loose scripts.

```text
project/
├── pyproject.toml
├── src/data_product/
│   ├── __init__.py
│   ├── config.py
│   ├── domain/
│   ├── adapters/
│   └── jobs/
├── tests/
│   ├── unit/
│   └── integration/
└── deploy/
```

- Put reusable logic under `src/`; keep entry points thin.
- Separate domain transformations from storage, Spark, HTTP, and Azure SDK adapters.
- Declare dependencies and supported Python versions in `pyproject.toml`.
- Pin direct and transitive dependencies with a lock file; update them through reviewed automation.
- Build one immutable artifact and promote it through environments.

## 2. Code design

- Keep functions small, typed, deterministic, and free of hidden global state.
- Prefer composition and plain functions over deep class hierarchies.
- Use `pathlib.Path`, timezone-aware UTC datetimes, and explicit text encodings.
- Use `Decimal` for exact financial arithmetic; do not use binary floats for money.
- Represent domain configuration with typed dataclasses or a validated settings model.
- Do not use mutable default arguments or broad `except Exception` blocks that suppress failure.
- Close files, sessions, cursors, and clients with context managers.

```python
from dataclasses import dataclass
from datetime import datetime, timezone

@dataclass(frozen=True)
class LoadRequest:
    source: str
    effective_at: datetime

request = LoadRequest(source="orders", effective_at=datetime.now(timezone.utc))
```

## 3. Configuration and secrets

- Supply environment-specific values at runtime; never branch on environment names in business logic.
- Use managed identity with `DefaultAzureCredential` for Azure services.
- Store secrets in Azure Key Vault and never log, commit, or place them in pipeline parameters.
- Validate configuration at process start and fail with a precise error.
- Use a clear precedence order: safe defaults, configuration file, environment variables, command-line override.

```python
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient

credential = DefaultAzureCredential()
client = SecretClient(vault_url=vault_url, credential=credential)
secret = client.get_secret("source-api-key").value
```

Prefer identity-based access over retrieving secrets whenever the target service supports it.

## 4. Error handling and resilience

- Catch only errors that can be enriched, translated, retried, or compensated.
- Preserve the original traceback with `raise ... from exc`.
- Classify failures as transient, permanent, data-quality, or programming errors.
- Retry only transient operations, using exponential backoff, jitter, a maximum attempt count, and timeouts.
- Ensure writes are idempotent with business keys, checkpoints, merge semantics, or atomic promotion.
- Quarantine invalid records with a reason; do not silently discard them.
- Never retry authentication, validation, or deterministic code errors without a state change.

## 5. Logging and observability

Use the standard `logging` API and emit structured events to the platform collector.

```python
import logging

logger = logging.getLogger(__name__)

def run(job_name: str, run_id: str) -> None:
    logger.info("job_started", extra={"job_name": job_name, "run_id": run_id})
    try:
        execute_job()
    except Exception:
        logger.exception("job_failed", extra={"job_name": job_name, "run_id": run_id})
        raise
```

- Include `run_id`, pipeline/job name, environment, source, target, duration, row counts, and status.
- Do not log secrets, tokens, connection strings, or sensitive row values.
- Emit metrics for freshness, volume, rejected records, latency, retries, and cost-relevant usage.
- Use correlation identifiers across ADF, Databricks, and downstream services.

## 6. Data handling

- Define schemas explicitly and validate inputs at trust boundaries.
- Normalize time to UTC in storage; retain source timezone when it has business meaning.
- Make null, duplicate, late-arriving, and malformed-record policies explicit.
- Push set-based work to the query or Spark engine; avoid loading large datasets into Python memory.
- Stream or paginate large API responses and database extracts.
- Avoid row-by-row remote calls; batch requests where APIs permit it.
- Use parameterized queries, never string interpolation for SQL values.

## 7. Testing and quality gates

- Unit-test pure transformations without Azure resources.
- Use contract tests for schemas and external interfaces.
- Use integration tests against isolated, short-lived resources or faithful local substitutes.
- Test empty input, duplicates, nulls, schema drift, late data, retry behavior, and reruns.
- Keep test data small, representative, deterministic, and free of production personal data.
- Enforce formatting, linting, static typing, dependency scanning, secret scanning, and tests in CI.
- Set coverage expectations around critical logic; do not treat a coverage percentage as proof of quality.

## 8. Performance

- Profile before optimizing and capture a repeatable baseline.
- Reuse Azure SDK and HTTP clients rather than reconnecting for every item.
- Set connect/read timeouts on all network calls.
- Use bounded concurrency and respect service throttling.
- Select only required columns and filter close to the source.
- Prefer efficient columnar interchange formats such as Parquet for analytical data.

## 9. Delivery checklist

- [ ] Package builds reproducibly from `pyproject.toml` and a lock file.
- [ ] Public interfaces are typed and configuration is validated.
- [ ] Managed identity and Key Vault replace embedded credentials.
- [ ] Writes and retries are safe under reruns.
- [ ] Logs and metrics correlate with the orchestrator run.
- [ ] Tests cover failure modes and data edge cases.
- [ ] CI scans code, dependencies, artifacts, and secrets.
- [ ] Artifact version and source commit are visible at runtime.
