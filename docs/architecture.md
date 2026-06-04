# Architecture

This project standardizes the operating model around Azure Update Manager maintenance windows. It does not replace Azure Update Manager. It listens to maintenance events and automates the work that operations teams usually perform before and after patching.

## Eventing Pattern

Azure Update Manager maintenance configurations can emit events through Event Grid. Microsoft documents this pattern with Event Grid event handlers such as Functions, webhooks, and runbooks.

![Azure Update Manager Event Grid concept](../images/azure-update-manager-event-grid.png)

This implementation adapts the same event-driven concept by sending maintenance events to Azure Storage Queues before the workflows run:

```text
Azure Update Manager
-> Event Grid system topic / event subscription
-> Azure Storage Queue
-> Logic App Consumption queue trigger
```

The queue becomes the ingestion boundary. The Logic App does not expose an HTTP callback URL for inbound patch events, and operations teams get a simple place to inspect whether the AUM event was delivered.

## Design Evolution

The first implementation path used a Logic App HTTP request trigger. That proved the workflow logic, but it also exposed a callback URL that could be invoked directly if the URL was known. For an enterprise operations pattern, that was the wrong ingress model.

The final design keeps the event-driven behavior but changes the ingress boundary:

```text
Initial: AUM event -> Event Grid -> Logic App HTTP webhook
Final:   AUM event -> Event Grid -> Storage Queue -> Logic App queue trigger
```

This change is the main architecture decision in the project. The queue-based pattern keeps AUM events Azure-native, gives Event Grid a supported destination, and lets Logic Apps poll for work instead of accepting public inbound workflow calls.

## Component Responsibilities

| Component | Responsibility |
| --- | --- |
| Azure Update Manager | Raises pre-maintenance and post-maintenance events for a maintenance configuration. |
| Event Grid | Routes maintenance events to the correct storage queue. |
| Azure Storage Queues | Buffers pre/post patch events and stores copied original payloads in log queues. |
| Logic Apps Consumption | Runs the pre-patch and post-patch orchestration workflows. |
| Azure Resource Graph | Finds VMs in the maintenance run and retrieves patch installation results. |
| ARM REST API | Starts stopped/deallocated VMs and creates restore point resources. |
| Managed Identity | Authenticates Azure Queue, ARG, and ARM operations without secrets in workflow definitions. |
| Office 365 / Teams connectors | Send operational notifications and failure alerts. |

## High-Level Architecture

![High-level solution architecture](../images/high-level-solution-architecture.png)

The design assumes a per-customer or per-environment deployment pattern:

- One pre-patch Logic App
- One post-patch Logic App
- Four queues: main and log queues for pre and post events
- Event Grid subscriptions for the relevant maintenance configuration events
- Managed identities scoped to the target environment

## Azure Update Manager Context

Azure Update Manager assesses and installs updates through Azure-managed and VM-side components. Patch compliance and installation result data is available through Azure Resource Graph.

![Azure Update Manager overview](../images/azure-update-manager.png)

This project uses that ARG data instead of maintaining a separate VM inventory database.

## Key Design Decisions

| Decision | Reason |
| --- | --- |
| Storage Queue instead of Logic App HTTP trigger | Avoids a public inbound workflow endpoint for maintenance events. |
| Storage Queue instead of Service Bus | Storage Queue is sufficient for this event volume and keeps the pattern simple. |
| Logic Apps Consumption | Lower run-rate cost for low-to-moderate patch event volumes than always-on Logic App Standard. |
| Per-customer deployment | Keeps RBAC, queues, event subscriptions, and contacts local to the customer or environment. |
| Restore Points before patching | Provides a VM-level rollback guardrail before the maintenance window starts. |
| Fast-consume queue handling | Copies the original message to a log queue, deletes the source message, then continues heavier work to reduce duplicate trigger runs. |

## Restore Point Notes

The pre-patch workflow creates a Restore Point Collection per VM and a timestamped Restore Point per maintenance run.

Important caveats:

- Restore points are a rollback guardrail, not a substitute for a complete backup and recovery strategy.
- Application-consistent restore points depend on VM OS, agent health, workload support, and configuration.
- Linux workloads without pre/post scripts should be treated cautiously and validated for the required consistency level.
- Restore point retention and cleanup policy should be defined before broad rollout.

## Trust Boundary

The public inbound path stops at Azure Storage Queue. From there, the Logic Apps use managed identity and authorized connector connections to perform outbound Azure and notification actions.

```text
AUM / Event Grid -> Storage Queue boundary -> Logic App -> Azure Resource Graph / ARM / notifications
```

Storage account firewall, private endpoint, connector, and monitoring decisions still depend on the enterprise environment. The queue pattern removes the public Logic App webhook from the design; it does not automatically make every integration private.

## Trade-Offs

The fast-consume pattern prevents the same queue message from retriggering while a long workflow run is still executing. The trade-off is that the source message is deleted before the heavy work completes. Failure scopes compensate by sending alerts, but a production-hardened implementation may add a durable state table, retry queue, or idempotency store keyed by maintenance correlation ID.
