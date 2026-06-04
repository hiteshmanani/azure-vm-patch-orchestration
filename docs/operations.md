# Operations

This project is designed for shift-based cloud operations, service desk, and platform teams that need predictable patch-window handling.

## What Operators Should Expect

Before patching:

- A pre-patch notification lists VMs in the maintenance run.
- Stopped or deallocated VMs may be started by automation.
- Restore Point Collections and Restore Points are created before patching.
- Failure alerts are sent if parsing, initialization, ARG, ARM, or notification actions fail.

After patching:

- A post-patch notification summarizes patch results.
- The email includes an HTML table and a CSV attachment.
- Failure alerts are sent if result collection or reporting fails.

## Service Desk Runbook

When a maintenance window is scheduled:

1. Confirm the maintenance configuration and expected customer/environment.
2. Confirm the Event Grid subscription is enabled.
3. Confirm queues exist and are reachable.
4. Confirm the Logic App connections are healthy.
5. Confirm notification recipients are correct.
6. Confirm the Logic App managed identities still have queue, ARG, VM, and restore point permissions.

When a pre-patch notification arrives:

1. Review the VM list.
2. Check the list of VMs started by automation.
3. Confirm restore points exist for in-scope VMs where required.
4. Escalate if critical VMs are missing from scope.
5. Record the maintenance configuration, correlation ID, and Logic App run ID if an escalation is opened.

When a post-patch notification arrives:

1. Review failed, pending, excluded, and not-selected updates.
2. Open the CSV attachment if a detailed report is needed.
3. Escalate failed patch results with VM name, maintenance configuration, correlation ID, and Logic App run ID.

When a failure alert arrives:

1. Open the Logic App run history and identify the failed action.
2. Check the original payload in the corresponding log queue.
3. Check whether the source queue still contains the same message.
4. Capture the failure action, error body, correlation ID, and run ID before retrying or escalating.

## Troubleshooting

| Symptom | Likely Cause | Check |
| --- | --- | --- |
| Event Grid cannot deliver to queue | Missing data-plane sender role | Event Grid identity has `Storage Queue Data Message Sender` |
| Logic App cannot read or delete messages | Missing queue data role | Logic App identity has `Storage Queue Data Contributor` |
| Same event runs repeatedly | Source message was not deleted or trigger visibility behavior caused replay | Check delete-message action and `PopReceipt` |
| ARG returns no VMs | Maintenance run scope has no records yet or wrong correlation ID | Check Event Grid payload and ARG query |
| VM start fails | Missing VM permission or VM state issue | Check ARM HTTP action and VM activity log |
| Restore point creation fails | Missing permission or unsupported VM state/configuration | Check restore point ARM action response |
| Teams alert fails | Invalid recipient or connector authorization | Check Teams connection and `teamsFailureRecipient` |
| Email fails | Connector authorization or recipient issue | Check Office 365 connection and contact parameters |

## Testing Checklist

- Send or replay a sanitized pre-maintenance payload into `aum-premaintenance`.
- Confirm the payload is copied to `aum-premaintenance-logs`.
- Confirm the source queue message is deleted after parsing.
- Confirm ARG returns the expected VM scope for the correlation ID.
- Confirm stopped/deallocated VM handling matches the operating procedure.
- Confirm restore points are created for a small non-critical VM set.
- Send or replay a sanitized post-maintenance payload into `aum-postmaintenance`.
- Confirm HTML and CSV reports are generated.
- Confirm failure alerts reach the expected operations recipients.

## Business Context

The source operations case showed repeated patch tickets, manual coordination effort, reporting gaps, and rollback-readiness issues.

![Potential impact from source operations case](../images/potential%20impact.png)

![Business outcome and differentiators](../images/business%20outcome.png)

Use these as context for why the automation exists. The figures and outcomes reflect the source operations case, not a guarantee for every environment. Validate operational impact, effort reduction, cost, and reporting value before making commitments.
