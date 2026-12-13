# GRIZL Fabric Observability

Public, sanitized Microsoft Fabric observability package for building an agentic incident-evidence loop on top of structured application telemetry.

This repo packages the Fabric side of the GRIZL observability architecture: Eventstream/Eventhouse ingestion, KQL logical views, Real-Time Dashboard queries, Activator/Reflex alert queries, Eventhouse-native anomaly signals, and Fabric Data Agent scaffolding for natural-language incident evidence retrieval over `RawLogs`. It is designed to pair with an external application/orchestrator service that receives Fabric alerts, asks Fabric Data Agent for evidence, creates GitHub issues, and assigns GitHub Copilot Coding Agent only when remediation is safe, scoped, and code-actionable.

```text
Application + frontend + deployment + forwarder telemetry
  -> cloud logging sink / Pub/Sub
  -> log forwarder
  -> Fabric Eventstream
  -> Eventhouse RawLogs
  -> KQL views + anomaly functions
  -> Activator / Reflex
  -> external incident webhook
  -> Fabric Data Agent MCP evidence query
  -> GitHub issue + optional Copilot Coding Agent handoff
```

This repository contains only the public/shareable Fabric package:

| Path | Purpose |
|---|---|
| `fabric/` | Fabric provisioning helpers, config templates, manifests, and dry-run-safe scripts |
| `kql/` | Eventhouse KQL views, dashboard queries, Activator alert queries, and anomaly-signal functions |
| `docs/fabric-incident-orchestrator.md` | Reference architecture for wiring Fabric Activator alerts to Fabric Data Agent evidence, GitHub issues, and Copilot remediation |

No tenant secrets, Event Hubs connection strings, Fabric tokens, GitHub tokens, or live tenant IDs are included. Replace placeholder values such as `<FABRIC_TENANT_ID>`, `<FABRIC_WORKSPACE_ID>`, and `<FABRIC_EVENTHUB_NAME>` with values from your own tenant.

## Architecture

### Telemetry path

```mermaid
flowchart TB
    app["Apps and services<br/>structured logs"]
    logging["Cloud logging sink"]
    forwarder["Log forwarder<br/>Cloud Run or worker"]
    eventstream["Fabric Eventstream<br/>Event Hubs-compatible source"]
    rawlogs["Eventhouse KQL database<br/>RawLogs"]
    views["Logical KQL views<br/>HttpRequests, ApplicationErrors,<br/>Deployments, ForwarderHealth"]

    app --> logging --> forwarder --> eventstream --> rawlogs --> views

    classDef fabric fill:#eef6ff,stroke:#3b82f6,color:#111827;
    classDef external fill:#f8fafc,stroke:#64748b,color:#111827;
    class eventstream,rawlogs,views fabric;
    class app,logging,forwarder external;
```

### Detection, evidence, and response path

```mermaid
flowchart TB
    views["Logical KQL views"]
    dashboard["Real-Time Dashboard<br/>operator triage"]
    signals["KQL anomaly signals<br/>series_decompose_anomalies()"]
    activator["Fabric Activator / Reflex<br/>alert trigger"]
    webhook["Incident webhook<br/>external orchestrator"]
    dataagent["Fabric Data Agent MCP<br/>read-only evidence over RawLogs/KQL"]
    kusto["Direct Kusto fallback<br/>deterministic RawLogs evidence"]
    issue["GitHub issue<br/>evidence + anomaly fields"]
    copilot["Optional Copilot remediation<br/>policy gated"]

    views --> dashboard
    views --> signals --> activator --> webhook
    webhook --> dataagent --> issue
    webhook --> kusto --> issue
    issue --> copilot

    classDef fabric fill:#eef6ff,stroke:#3b82f6,color:#111827;
    classDef external fill:#f8fafc,stroke:#64748b,color:#111827;
    class views,dashboard,signals,activator,dataagent,kusto fabric;
    class webhook,issue,copilot external;
```

## What is included

The KQL artifacts assume a `RawLogs` Eventhouse table populated from structured application logs. The package provides:

- logical RawLogs views: `HttpRequests()`, `ApplicationErrors()`, `FrontendTelemetry()`, `Deployments()`, `ForwarderHealth()`
- dashboard tile queries for operational triage
- Activator/Reflex alert queries
- KQL-only anomaly signals using Eventhouse-native `series_decompose_anomalies()`
- Fabric Data Agent provisioning/staging scaffolding for evidence Q&A over `RawLogs` and selected KQL functions
- a reference external incident-orchestrator contract for alert normalization, GitHub issue creation, direct Kusto fallback evidence, and policy-gated Copilot assignment

The anomaly-signal layer intentionally covers high-value production signals only:

| Function | Signal |
|---|---|
| `BackendHttpErrorRateAnomalies()` | backend 5xx/error-rate anomalies by service and route |
| `RouteLatencyAnomalies()` | route p95 latency anomalies when `durationMs` is available |
| `ErrorSignatureSpikeAnomalies()` | repeated application error-signature spikes |
| `ForwarderFreshnessDropAnomalies()` | drops in forwarder freshness/healthy event volume |
| `ForwarderDropFailureAnomalies()` | skipped-message/retry/nack/failure spikes |
| `PostDeploymentRegressionAnomalies()` | post-deployment regressions by `deploymentSha` |
| `GrizlRecentAnomalySignals()` | union query suitable for a single Activator trigger |

## Cross-platform comparison

The companion repos [grizl-databricks-observability](https://github.com/Metafiziks/grizl-databricks-observability) and [grizl-snowflake-observability](https://github.com/Metafiziks/grizl-snowflake-observability) implement the same pattern on their own platforms.

| Layer | Fabric (this repo) | Databricks | Snowflake |
|---|---|---|---|
| Ingestion (from Cloud Logging → Pub/Sub) | Log forwarder → Fabric Eventstream | Cloud Storage export subscription → Auto Loader | Cloud Storage export subscription → Snowpipe `AUTO_INGEST`, with a scheduled `COPY INTO` task as fallback |
| Log table | `RawLogs` in Eventhouse | `grizl.observability.raw_logs` (Delta, Unity Catalog) | `GRIZL.OBSERVABILITY.RAW_LOGS` |
| Logical views | KQL functions (`HttpRequests()`, …) | SQL views (`http_requests`, …) | SQL views (`HTTP_REQUESTS`, …) |
| Anomaly detection | `series_decompose_anomalies()` | SQL z-score views | SQL z-score views over Dynamic Tables; optional Cortex ML `ANOMALY_DETECTION` |
| Alert trigger | Activator / Reflex | Workflow (5-min cron); SQL Alert queries for simple thresholds | Snowflake Alert (5-min) + stored procedure |
| GitHub issue created by | External orchestrator, via webhook | The Workflow notebook, calling the GitHub API | External orchestrator, via webhook |
| Evidence agent | Fabric Data Agent (MCP) | Genie (AI/BI), natural language → SQL | Cortex Agents: Cortex Analyst (natural language → SQL) + Cortex Search |
| Postmortem / runbook search | Not included | Not included | Cortex Search over `GRIZL.KNOWLEDGE.ARTICLES` (you supply the content) |
| Evidence fallback | Direct Kusto query | Spark SQL on a SQL warehouse | Snowflake SQL REST API |
| Dashboard | Real-Time Dashboard | Databricks SQL Dashboard | Snowsight |
| Service authentication | Entra M2M client credentials | Databricks OAuth M2M (service principal) | Key-pair JWT / OAuth M2M |

## Quick start

1. Copy the config template and fill in tenant-specific non-secret values:

   ```bash
   cp fabric/config/grizl.fabric.env.example fabric/config/grizl.fabric.env
   ```

2. Run local checks:

   ```bash
   npm run fabric:check
   ```

3. Dry-run the anomaly-signal Kusto management command:

   ```bash
   npm run fabric:kusto:anomaly-signals:dry-run
   ```

4. Apply KQL after reviewing the output and authenticating with an authorized Azure/Fabric identity:

   ```bash
   npm --prefix fabric run kusto:anomaly-signals
   ```

See `fabric/README.md` for provisioning/Data Agent staging details and `docs/fabric-incident-orchestrator.md` for the incident-enrichment and Copilot handoff flow.

## Fabric Data Agent role

Fabric Data Agent is the read-only evidence layer. It is configured over the Eventhouse KQL database so an external orchestrator can ask incident-specific questions such as:

- Which deployment SHA correlates with this new 5xx spike?
- Which route, page, or error signature is driving the anomaly?
- Did forwarder health degrade before the alert fired?
- What validation KQL should an operator or Copilot-authored PR use after remediation?

Data Agent does not create issues or execute remediation. The external orchestrator owns webhook authentication, repository mapping, GitHub issue creation, remediation policy, and Copilot Coding Agent assignment. Direct Kusto fallback remains part of the reference design so incident issues still get deterministic RawLogs evidence if the Data Agent runtime cannot access its datasource.

## What is intentionally excluded

- No tenant-specific Fabric item definitions with live IDs.
- No Fabric tokens, Event Hubs connection strings, GitHub tokens, service-principal secrets, or webhook secrets.
- No fake MLflow/model-registry workflow. The ML-observability layer here is KQL anomaly scoring over operational telemetry because that adds real incident value without inventing a model lifecycle.

## Security notes

- Do not commit `fabric/config/grizl.fabric.env`.
- Do not commit Event Hubs-compatible connection strings or SAS keys.
- Keep Fabric service-principal secrets, webhook secrets, and GitHub tokens in your secret manager.
- `fabric/scripts/check.sh` scans `fabric/` for Event Hubs connection-string material as a local guardrail.

## License

The code is released under the [MIT License](LICENSE). The Metafizik name and logo, and the articles and images under `marketing/`, are copyright Metafiziks and are not covered by that license.
