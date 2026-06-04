# Data Contracts and KQL

This file explains the event payloads and Azure Resource Graph queries used by the Logic App workflows.

The short version:

```text
AUM event payload -> Logic App parses MessageText -> CorrelationId -> ARG/KQL lookup -> VM scope or patch report
```

## Event Grid Payloads

Azure Update Manager emits maintenance events through Event Grid. In this design, Event Grid delivers the event to Azure Storage Queue, and the Logic App reads the queue message body from `MessageText`.

The payload is the contract between Azure Update Manager and the workflow. It tells the workflow which maintenance run occurred and gives it enough context to query Azure Resource Graph.

Because Event Grid is delivering to Storage Queue, the Logic App first receives a queue message wrapper. The workflow then parses `MessageText`, which contains the AUM Event Grid event JSON.

| Event | Sample |
| --- | --- |
| `Microsoft.Maintenance.PreMaintenanceEvent` | [samples/pre-maintenance-event.json](samples/pre-maintenance-event.json) |
| `Microsoft.Maintenance.PostMaintenanceEvent` | [samples/post-maintenance-event.json](samples/post-maintenance-event.json) |

Representative shape:

```json
{
  "eventType": "Microsoft.Maintenance.PreMaintenanceEvent",
  "subject": "/subscriptions/<subscription-id>/resourceGroups/<resource-group-name>/providers/Microsoft.Maintenance/maintenanceConfigurations/<maintenance-configuration-name>",
  "data": {
    "CorrelationId": "<maintenance-run-correlation-id>",
    "ResourceSubscriptionIds": [
      "<subscription-id>"
    ],
    "StartDateTime": "2026-06-04T22:00:00Z",
    "EndDateTime": "2026-06-05T02:00:00Z"
  }
}
```

## Fields Used by the Workflows

| Field | Used For |
| --- | --- |
| `eventType` | Confirms whether the message is a pre-maintenance or post-maintenance event. |
| `subject` | Stores the maintenance configuration name in the workflow variable currently named `maintenenceConfig`. |
| `data.CorrelationId` | Connects the Logic App run to the AUM maintenance run. This is the main lookup key. |
| `data.ResourceSubscriptionIds` | Provides the ARG subscription scope for the query. |
| `data.StartDateTime` | Used in pre-patch and empty-scope notifications. |
| `data.EndDateTime` | Used in post-patch notifications. |
| `data.Status` | Used by the post-patch workflow where available. |

The `maintenenceConfig` spelling is preserved where it reflects the current workflow implementation. Rename it only if all dependent Logic App expressions are updated together.

## How the Logic Apps Use the Payload

| Workflow Step | Payload Data Used |
| --- | --- |
| Parse event | `MessageText` from the queue trigger. |
| Set run identity | `data.CorrelationId`. |
| Scope ARG query | `data.ResourceSubscriptionIds`. |
| Label notifications | `subject`, `data.StartDateTime`, `data.EndDateTime`, and `data.Status`. |
| Troubleshoot failures | Original payload copied to the matching log queue. |

## Why Azure Resource Graph

The workflows do not maintain their own VM inventory or patch results database. Azure Resource Graph already indexes Azure resources and patch result resources across subscription scope. That makes it useful for this solution because the workflow can query the current run context on demand.

This is useful in patch operations because VM membership and patch result records can change from run to run. ARG lets the workflow query the run as Azure sees it instead of relying on a static spreadsheet, ticket description, or manually maintained VM list.

## Pre-Patch VM Scope Query

Full query: [queries/prepatch-vm-scope.kql](queries/prepatch-vm-scope.kql)

The pre-patch query uses the maintenance run correlation ID to find machines participating in the run, then enriches them with VM details needed by the workflow.

Conceptually:

```kusto
maintenanceresources
| where properties.correlationId == "<correlation-id>"
| project vmResourceId = tostring(properties.resourceId), maintenanceRunId = properties.correlationId
| join kind=leftouter (
    resources
    | where type =~ "microsoft.compute/virtualmachines"
    | project vmResourceId = id, vmName = name, resourceGroup, location, powerState = properties.extended.instanceView.powerState.displayStatus
  ) on vmResourceId
```

The workflow uses the result to:

- list VMs included in the maintenance run
- check VM power state
- start stopped or deallocated VMs where required
- build pre-patch notification tables
- create restore point resources against the correct VM/resource group/location

## Post-Patch Results Query

Full query: [queries/postpatch-results.kql](queries/postpatch-results.kql)

The post-patch query reads patch installation result resources for the maintenance run and shapes them into report rows.

Conceptually:

```kusto
patchinstallationresources
| where properties.maintenanceRunId == "<correlation-id>"
| project vmResourceId = tostring(properties.resourceId), status = tostring(properties.status)
| join kind=leftouter (
    patchinstallationresources
    | where type has "softwarepatches"
    | project vmResourceId = tostring(properties.resourceId), patchName = tostring(properties.patchName), patchState = tostring(properties.patchState)
  ) on vmResourceId
| summarize by vmResourceId, status, patchName, patchState
```

The workflow uses the result to:

- build the post-patch HTML report
- generate the CSV attachment
- identify failed, pending, excluded, not-selected, or installed patch records
- give service desk teams a report tied to the maintenance run instead of a manual portal export

## Public Repo Notes

- Keep subscription IDs, customer names, tenant IDs, and contact details as placeholders in public examples.
- Keep runtime values such as correlation IDs generic in samples.
- Do not commit Logic App callback URLs, connection strings, tokens, or Teams chat IDs.
