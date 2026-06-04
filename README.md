# Azure VM Patch Orchestration

Enterprise-style Azure operations automation for Azure Update Manager patch windows.

## Origin

This project originated from Azure managed services work at Bespin Global MEA, where cloud operations and service desk teams supported recurring Azure VM patch cycles across customer environments. The public version of this repo is sanitized and generalized so the pattern can be reviewed, adapted, and reused without exposing customer, tenant, subscription, or internal operations data.

This is documented as an operations automation project, not as a generic Azure demo.

## Who This Is For

This repo is written for engineers and operations teams who already run, or are planning to run, Azure Update Manager maintenance windows:

- Managed Services Providers supporting Azure customers
- Cloud Operations Center, NOC, and service desk teams
- Enterprise Azure platform teams
- Azure engineers responsible for patch automation
- Technical reviewers evaluating a real Azure operations automation pattern

## The Operations Problem

Azure Update Manager can schedule and run VM patching, but enterprise patch windows usually need more than update installation:

- confirm which VMs are in scope for the maintenance run
- coordinate service desk and cloud operations handoffs
- start stopped or deallocated VMs when required
- prepare a rollback guardrail before patching
- notify customer or operations contacts before the window
- collect patch results after the window
- produce a readable report for follow-up and escalation
- handle failure paths without relying on manual queue watching

When this repeats every month across customers, subscriptions, or maintenance configurations, the manual work becomes easy to miss, hard to audit, and painful to scale.

## What This Project Does

This repo provides a reference implementation for two event-driven workflows:

- **Pre-patch orchestration**: receives the Azure Update Manager pre-maintenance event, discovers the VM scope through Azure Resource Graph, starts stopped/deallocated VMs when required, creates VM restore points, and sends a pre-patch notification.
- **Post-patch reporting**: receives the post-maintenance event, queries Azure Resource Graph for patch installation results, builds HTML and CSV reports, and sends a post-patch notification.

The workflows are provided as sanitized Logic App Consumption JSON definitions in [`workflows/`](workflows/). They are intended as starting artifacts that engineers can import, parameterize, and adapt to their Azure environment.

## Azure Update Manager Context

Azure Update Manager is the Azure service that assesses update compliance and coordinates patch installation for Azure VMs and supported hybrid machines.

![Azure Update Manager overview](images/azure-update-manager.png)

Maintenance configurations can emit events before and after a maintenance window. Those events give automation a reliable point to prepare for patching and report on results.

![Azure Update Manager maintenance event timing](images/azure-update-manager-working.png)

Microsoft documents Azure Update Manager eventing with Event Grid and downstream event handlers. This project uses the same eventing concept, but delivers the events to Azure Storage Queue before Logic Apps process them.

![Azure Update Manager Event Grid concept](images/azure-update-manager-event-grid.png)

## Components Used

| Component | What It Is | How It Is Used Here |
| --- | --- | --- |
| Azure Update Manager | Azure service for update assessment, maintenance configurations, and patch installation. | Emits pre-maintenance and post-maintenance events for the patch window. |
| Event Grid | Azure event routing service. | Routes AUM maintenance events to the correct queue. |
| Azure Storage Queue | Simple Azure queue service for message buffering. | Receives pre/post maintenance events and stores copied original payloads in log queues. |
| Logic Apps Consumption | Serverless workflow service. | Runs the pre-patch and post-patch orchestration steps. |
| Azure Resource Graph | Cross-subscription Azure resource query service using KQL. | Finds VMs in the maintenance run and retrieves patch installation results. |
| ARM REST API | Azure Resource Manager control-plane API. | Starts VMs and creates Restore Point Collection / Restore Point resources. |
| Managed Identity | Azure identity assigned to a resource. | Lets Logic Apps call Azure APIs without secrets in workflow JSON. |
| VM Restore Points | Azure compute rollback snapshot capability. | Creates a pre-patch rollback guardrail for in-scope VMs. |
| Office 365 connector | Logic App connector for email. | Sends pre-patch and post-patch notifications. |
| Microsoft Teams connector | Logic App connector for Teams messages. | Sends failure alerts to an operations recipient. |

## Why These Components

| Design Choice | Reason |
| --- | --- |
| Use AUM events instead of a fixed schedule inside Logic Apps | Keeps automation tied to the actual maintenance configuration lifecycle. |
| Route through Event Grid | Uses Azure-native event delivery from the maintenance event source. |
| Deliver to Storage Queue before Logic Apps | Avoids exposing a public Logic App HTTP webhook URL for inbound patch events. |
| Keep a copy of the original queue message | Preserves the source payload for troubleshooting after the main message is deleted. |
| Use Azure Resource Graph | Avoids maintaining a separate VM inventory or reporting database for patch runs. |
| Use Managed Identity for Azure operations | Keeps secrets out of workflow definitions and supports Azure RBAC. |
| Keep pre-patch and post-patch workflows separate | Makes timing, permissions, failures, and notifications easier to operate. |

## Architecture Pattern

The core ingestion pattern is:

```text
Azure Update Manager maintenance event
-> Event Grid
-> Azure Storage Queue
-> Logic App queue trigger
```

![High-level solution architecture](images/high-level-solution-architecture.png)

The queue is the handoff point between event delivery and workflow execution. Event Grid delivers the AUM event to queue storage, and the Logic App polls the queue using the Azure Queues connector.

## Workflows

Pre-patch workflow:

```text
AUM PreMaintenanceEvent
-> Event Grid
-> Storage Queue: aum-premaintenance
-> Logic App: la-prepatch-p-01
-> Log and delete original queue message
-> Query Azure Resource Graph for VMs in the run
-> Start stopped/deallocated VMs
-> Create Restore Point Collection and Restore Point
-> Send pre-patch notification
```

Post-patch workflow:

```text
AUM PostMaintenanceEvent
-> Event Grid
-> Storage Queue: aum-postmaintenance
-> Logic App: la-postpatch-p-01
-> Log and delete original queue message
-> Query Azure Resource Graph for patch results
-> Build HTML and CSV reports
-> Send post-patch notification
```

## Event Payloads and KQL

An Event Grid payload is the message emitted for a maintenance event. In this solution, the payload tells the workflow which maintenance run occurred, which subscriptions are relevant, the maintenance timing, and the correlation ID used to look up related Azure data.

```text
Event payload -> CorrelationId -> Azure Resource Graph query -> VM scope or patch report
```

KQL is used through Azure Resource Graph. The pre-patch query uses the maintenance correlation ID to discover the VMs in scope and enrich them with VM metadata. The post-patch query uses the same run context to retrieve patch installation results and build the report.

See [Data Contracts and KQL](KQL%20and%20Schema.md) for the sample event payloads, fields, and query behavior.

## Repository Map

```text
.
|-- README.md
|-- KQL and Schema.md
|-- workflows/
|   |-- la-prepatch-p-01.json
|   `-- la-postpatch-p-01.json
|-- docs/
|   |-- architecture.md
|   |-- workflows.md
|   |-- deployment.md
|   |-- security-rbac.md
|   |-- operations.md
|   `-- limitations-and-roadmap.md
|-- images/
|-- queries/
|-- source-material/
`-- samples/
```

The sanitized PDF and PowerPoint files in `source-material/` are supporting source material from the original project documentation.

## Getting Started

1. Read the [architecture](docs/architecture.md) to understand the queue-based eventing pattern.
2. Review the workflow behavior in [workflows](docs/workflows.md).
3. Import or adapt the Logic App JSON definitions from [`workflows/`](workflows/).
4. Configure queues, Event Grid subscriptions, connector connections, parameters, and RBAC using the [deployment guide](docs/deployment.md).
5. Use the [operations guide](docs/operations.md) for service desk checks and troubleshooting.

## Business Context

The source operations case showed repeated patch tickets, manual coordination effort, and a measurable automation opportunity.

![Business outcome and differentiators](images/business%20outcome.png)

![Potential impact from source operations case](images/potential%20impact.png)

These visuals reflect the original operations case. Teams adopting this pattern should validate effort reduction, cost, reporting value, and operational benefit in their own environment.

## Read Next

- [Architecture](docs/architecture.md)
- [Workflows](docs/workflows.md)
- [Deployment](docs/deployment.md)
- [Security and RBAC](docs/security-rbac.md)
- [Operations](docs/operations.md)
- [Limitations and Roadmap](docs/limitations-and-roadmap.md)

## Status

This is a reference implementation, not a packaged product. Review and adapt workflow definitions, RBAC assignments, connector permissions, notification payloads, storage networking, and monitoring before using it in production.
