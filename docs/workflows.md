# Workflows

The repo contains two Logic App Consumption workflow definitions:

- [`../workflows/la-prepatch-p-01.json`](../workflows/la-prepatch-p-01.json)
- [`../workflows/la-postpatch-p-01.json`](../workflows/la-postpatch-p-01.json)

Both workflows use the Azure Queues connector trigger, parse the Event Grid payload from `MessageText`, copy the original message to a log queue, delete the source queue message, and then perform the operational work.

That early copy-and-delete behavior is intentional. It reduces repeated trigger runs while a long patch-preparation or reporting workflow is still executing. The trade-off is documented in [Limitations and Roadmap](limitations-and-roadmap.md).

## Maintenance Event Timing

Azure Update Manager emits pre-maintenance and post-maintenance events around the patch window.

![Azure Update Manager maintenance event timing](../images/azure-update-manager-working.png)

The pre-maintenance event is used for preparation. The post-maintenance event is used for reporting.

## Pre-Patch Flow

![Pre-patch workflow](../images/pre-patch-flow.svg)

Detailed workflow visual:

<img src="../images/Pre-Patch Automation - visual selection (4).png" alt="Detailed pre-patch workflow">

Sequence:

1. Azure Update Manager raises `PreMaintenanceEvent`.
2. Event Grid delivers the event to `aum-premaintenance`.
3. The pre-patch Logic App polls the queue.
4. The workflow stores and parses `MessageText`.
5. The original payload is copied to `aum-premaintenance-logs`.
6. The source queue message is deleted using `MessageId` and `PopReceipt`.
7. Azure Resource Graph returns VMs associated with the maintenance correlation ID.
8. If no VMs are returned, the workflow sends an empty-scope notification and exits successfully.
9. For each VM, the workflow checks power state.
10. Stopped or deallocated VMs are started through ARM REST.
11. The workflow creates or updates a Restore Point Collection.
12. The workflow creates a timestamped Restore Point.
13. The workflow builds VM tables and sends the pre-patch notification.

Failure scopes send email and Teams alerts. Early parsing and initialization failure paths also log and delete the original queue message to avoid replay loops.

Operational output:

- VM list for the maintenance run
- VMs started by automation
- restore point creation activity
- pre-patch notification or failure alert

## Post-Patch Flow

![Post-patch workflow](../images/post-patch-flow.svg)

Sequence:

1. Azure Update Manager raises `PostMaintenanceEvent`.
2. Event Grid delivers the event to `aum-postmaintenance`.
3. The post-patch Logic App polls the queue.
4. The workflow stores and parses `MessageText`.
5. The original payload is copied to `aum-postmaintenance-logs`.
6. The source queue message is deleted using `MessageId` and `PopReceipt`.
7. Azure Resource Graph queries patch installation result resources for the maintenance correlation ID.
8. If no records are returned, the workflow sends an empty-result notification and exits successfully.
9. If records are returned, the workflow builds CSV and HTML tables.
10. The workflow sends the post-patch notification with an inline HTML report and CSV attachment.

Failure handling mirrors the pre-patch workflow: notification, queue message logging, and source-message deletion where required.

Operational output:

- patch status by VM
- installed, failed, pending, excluded, and not-selected patch lists where available
- inline HTML report
- CSV attachment for customer or service desk follow-up

## KQL

The KQL used by the workflows is also available as standalone reference files:

- [Pre-patch VM scope query](../queries/prepatch-vm-scope.kql)
- [Post-patch results query](../queries/postpatch-results.kql)

## Event Payloads

Sample sanitized Event Grid payloads are available here:

- [Pre-maintenance event](../samples/pre-maintenance-event.json)
- [Post-maintenance event](../samples/post-maintenance-event.json)
