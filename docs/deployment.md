# Deployment

This guide describes how to adapt the reference implementation into an Azure environment. The repo provides ready-to-import Logic App workflow JSON definitions, but it does not provide a full one-click deployment package.

Use the JSON files as starting artifacts, then configure names, parameters, connector connections, RBAC, queues, and Event Grid subscriptions for the target customer or environment.

The intended deployment model is one pre-patch and one post-patch workflow per customer or environment. That keeps queues, identities, permissions, maintenance configurations, and notification recipients local to the environment being patched.

## Workflow Artifacts

The Logic App Consumption workflow definitions are stored here:

| Workflow | JSON Definition | Purpose |
| --- | --- | --- |
| `la-prepatch-<env>-<nn>` | [`../workflows/la-prepatch-p-01.json`](../workflows/la-prepatch-p-01.json) | Handles AUM `PreMaintenanceEvent`. |
| `la-postpatch-<env>-<nn>` | [`../workflows/la-postpatch-p-01.json`](../workflows/la-postpatch-p-01.json) | Handles AUM `PostMaintenanceEvent`. |

After import, review every parameter, connector reference, managed identity setting, and notification action before testing.

These workflow definitions preserve the implemented queue-trigger pattern:

```text
AUM maintenance event -> Event Grid -> Storage Queue -> Logic App queue trigger
```

Do not convert these workflows back to public HTTP request triggers unless the ingress model is intentionally redesigned and reviewed.

## Naming Standards

| Service | Naming Rule | Example |
| --- | --- | --- |
| Resource group | `rg-<customer-name>-patch` | `rg-contoso-patch` |
| Storage account | `sabg<customer-name>-aum<env><nn>` logical pattern; normalize to Azure's lowercase alphanumeric storage account rules | `sabgcontosoaump01` |
| Storage queues | `aum-premaintenance`, `aum-postmaintenance`, `aum-*-logs` | `aum-premaintenance-logs` |
| Logic Apps | `la-prepatch-<env>-<nn>`, `la-postpatch-<env>-<nn>` | `la-prepatch-p-01` |
| Restore Point | `{vmName}-Patch-RestorePoint-<yyyy-MM-ddTHH-mm-ss>` | `vm01-Patch-RestorePoint-2026-06-04T22-00-00` |
| Restore Point Collection | `{vmName}-patch-rpc` | `vm01-patch-rpc` |
| Event subscriptions | `egs-bg-<customer-name>-aum-prepatch-<mc-name>`, `egs-bg-<customer-name>-aum-postpatch-<mc-name>` | `egs-bg-contoso-aum-prepatch-prodweekend` |
| Event Grid system topic | `egst-bg-<customer-name>-aum-<mc-name>` | `egst-bg-contoso-aum-prodweekend` |

Treat these as a baseline. Align the final names with the organization's Azure naming standard if one already exists.

For storage accounts, Azure allows only lowercase letters and numbers. If the enterprise naming standard uses visual separators, remove those separators for the actual Azure resource name.

## Prerequisites

- Azure Update Manager maintenance configuration for the target VM scope.
- Resource group for the patch orchestration resources.
- Storage account with Azure Queue Storage enabled.
- Four queues for event ingestion and payload logging.
- Logic Apps Consumption resources for pre-patch and post-patch workflows.
- System-assigned managed identity enabled on both Logic Apps.
- Event Grid delivery identity that can send to queue storage.
- Office 365 and Teams connector connections, if email and Teams notifications are used.

## Deployment Inputs

Decide these values before importing the workflow JSON:

| Input | Why It Matters |
| --- | --- |
| Customer or environment name | Used in resource names and notification text. |
| Azure region | Logic Apps, storage account, and API connections should be region-aligned where possible. |
| Maintenance configuration name | Used to create Event Grid subscriptions for the relevant AUM events. |
| Target subscription scope | Used by ARG queries and managed identity RBAC. |
| Notification recipients | Used by Office 365 and Teams connector actions. |
| Storage account name | Used by queue triggers and queue actions. |
| Whether Teams alerts are required | Determines whether Teams connector actions should be authorized or removed. |

## Queues

Create four queues:

| Queue | Purpose |
| --- | --- |
| `aum-premaintenance` | Receives pre-maintenance events. |
| `aum-premaintenance-logs` | Stores copied original pre-maintenance payloads. |
| `aum-postmaintenance` | Receives post-maintenance events. |
| `aum-postmaintenance-logs` | Stores copied original post-maintenance payloads. |

The main queues are consumed by Logic App queue triggers. The log queues keep a copy of the original Event Grid payload for troubleshooting and audit review.

## Importing the Logic App JSON

Use the JSON definitions in [`../workflows/`](../workflows/) to create or update the Logic App workflow definitions.

Before enabling the workflows:

1. Replace placeholder subscription, resource group, and connection resource IDs.
2. Confirm the Logic App location matches the API connection resources.
3. Enable system-assigned managed identity on each Logic App.
4. Authorize the Azure Queues, Office 365, and Teams connector connections.
5. Update customer/environment parameters.
6. Confirm the embedded ARG queries still match the target AUM schema and reporting needs.
7. Disable or adapt Teams/Office actions if those connectors are not used in the environment.

## Connector Configuration

The workflow JSON contains connector references, but connector authorization is environment-specific.

| Connector | Required For | Configuration Notes |
| --- | --- | --- |
| Azure Queues | Queue trigger, log queue write, source queue delete | Prefer Managed Identity where supported by the connector and tenant policy. |
| Office 365 Outlook | Pre-patch and post-patch email notifications | Authorize with an approved operations mailbox or service account. |
| Microsoft Teams | Failure alerts | Configure `teamsFailureRecipient` for the approved chat or channel target. |

If an environment does not use Office 365 or Teams, remove or replace those actions before enabling the workflow. Do not leave connector actions half-configured, because failures there can make a successful Azure operation look like a failed workflow run.

## Logic App Parameters

| Parameter | Purpose | Example |
| --- | --- | --- |
| `customerName` | Display name used in notifications. | `Contoso` |
| `primaryContact1` | Primary notification recipient. | `<primary-contact@example.com>` |
| `primaryContact2` | Secondary notification recipient. | `<secondary-contact@example.com>` |
| `storageAccountName` | Storage account containing the queues. | `<storage-account-name>` |
| `preMaintenanceMainQueue` | Pre-maintenance source queue. | `aum-premaintenance` |
| `preMaintenanceLogsQueue` | Pre-maintenance log queue. | `aum-premaintenance-logs` |
| `postMaintenanceMainQueue` | Post-maintenance source queue. | `aum-postmaintenance` |
| `postMaintenanceLogsQueue` | Post-maintenance log queue. | `aum-postmaintenance-logs` |
| `teamsFailureRecipient` | Teams chat/channel recipient used by the Teams connector action. | `<teams-chat-or-channel-id>` |

Keep customer-specific values as parameters. Do not hardcode tenant IDs, subscription IDs, real email addresses, Teams IDs, or connection secrets in workflow definitions.

## RBAC Before Testing

Assign permissions before the first test run:

| Principal | Scope | Required Access |
| --- | --- | --- |
| Event Grid delivery identity | Destination queues or storage account | `Storage Queue Data Message Sender` |
| Pre-patch Logic App managed identity | Storage account or queues | `Storage Queue Data Contributor` |
| Post-patch Logic App managed identity | Storage account or queues | `Storage Queue Data Contributor` |
| Pre-patch Logic App managed identity | Target subscription(s) | `Reader` for ARG visibility |
| Post-patch Logic App managed identity | Target subscription(s) | `Reader` for ARG visibility |
| Pre-patch Logic App managed identity | Target VMs/resource groups | VM start permission, commonly `Virtual Machine Contributor` or a custom role |
| Pre-patch Logic App managed identity | Restore point resource scope | Permission to create Restore Point Collections and Restore Points |

Prefer least-privilege custom roles where the enterprise Azure governance model requires them.

The Event Grid sender role is data-plane access. Management-plane roles such as `Contributor` or `Storage Account Contributor` are not enough for queue message delivery.

## Event Subscriptions

Configure Event Grid delivery from the AUM maintenance event source to the queues:

| Event | Destination |
| --- | --- |
| `Microsoft.Maintenance.PreMaintenanceEvent` | `aum-premaintenance` |
| `Microsoft.Maintenance.PostMaintenanceEvent` | `aum-postmaintenance` |

Use separate event subscriptions for pre-patch and post-patch routing. This keeps failures and filters easier to inspect.

## Deployment Order

1. Create or identify the AUM maintenance configuration.
2. Create the resource group.
3. Create the storage account and four queues.
4. Create the pre-patch and post-patch Logic Apps.
5. Import the workflow JSON definitions.
6. Enable managed identity on both Logic Apps.
7. Create and authorize API connections for Azure Queues, Office 365, and Teams.
8. Assign RBAC to the Logic App managed identities.
9. Assign queue sender permission to the Event Grid delivery identity.
10. Create Event Grid subscriptions for pre and post events.
11. Run a controlled test maintenance window.
12. Confirm queue ingestion, Logic App runs, restore point creation, notifications, and post-patch reporting.

For the first rollout, use a small maintenance configuration with non-critical VMs. Confirm the end-to-end event path before onboarding broader patch scopes.

## Validation Checklist

- Queue messages arrive for both pre-maintenance and post-maintenance events.
- The original payload is copied into the corresponding log queue.
- The source queue message is deleted after parsing.
- ARG returns the expected VM scope for the pre-patch workflow.
- Stopped or deallocated VM behavior matches the operating procedure.
- Restore Point Collections and Restore Points are created where supported.
- Post-patch ARG results include expected installed, failed, pending, excluded, or not-selected records.
- Email and Teams notifications reach the intended operations recipients.
- Failure scopes send alerts with enough context to investigate.
