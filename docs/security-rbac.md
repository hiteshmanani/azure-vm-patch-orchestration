# Security and RBAC

This project avoids public inbound Logic App webhooks for patch events. Event Grid delivers events to Azure Storage Queue, and Logic Apps poll the queues.

That does not mean every integration is private. Email, Teams, ITSM, or CRM integrations are outbound connector integrations and should be reviewed separately.

The security model is mainly about three controls:

- queue-based ingestion instead of public workflow callbacks
- managed identity for Azure resource operations
- explicit RBAC for queue, ARG, VM, and restore point actions

## Runtime Identity

Use Managed Identity for Azure resource operations:

- Azure Queue reads, writes, and deletes
- Azure Resource Graph queries
- ARM REST calls to start VMs
- ARM REST calls to create restore point resources

Office 365 and Teams actions use their connector authorization model.

## Trust Boundary

The design removes the public Logic App webhook from the inbound event path:

```text
AUM event -> Event Grid -> Storage Queue -> Logic App polling trigger
```

The public inbound workflow callback is not part of the final pattern. Storage networking, API connector authorization, monitoring exports, email, Teams, ITSM, and CRM integrations still need their own security review.

## RBAC Reference

| Principal | Scope | Role / Permission |
| --- | --- | --- |
| Event Grid delivery identity | Destination queue or storage account | `Storage Queue Data Message Sender` |
| Pre-patch Logic App managed identity | Storage account or queues | `Storage Queue Data Contributor` |
| Post-patch Logic App managed identity | Storage account or queues | `Storage Queue Data Contributor` |
| Pre-patch Logic App managed identity | Target subscription(s) | `Reader` for Azure Resource Graph visibility |
| Post-patch Logic App managed identity | Target subscription(s) | `Reader` for Azure Resource Graph visibility |
| Pre-patch Logic App managed identity | Target VMs or resource groups | VM start permission, commonly via `Virtual Machine Contributor` or a custom role |
| Pre-patch Logic App managed identity | Target restore point scope | Permission to create Restore Point Collections and Restore Points |

Validate least-privilege roles against your Azure governance model before production use.

The post-patch workflow should not need VM start or restore point creation permissions unless future behavior is added to power off VMs or change VM state after patching.

## Public Repo Safety

Do not commit:

- Tenant IDs
- Real subscription IDs
- Customer names unless intentionally public
- Real email addresses
- Teams chat or channel IDs
- API keys, tokens, secrets, or connection strings
- Logic App callback URLs
- Internal Jira, SharePoint, or incident links

Use placeholders such as:

```text
<subscription-id>
<resource-group-name>
<storage-account-name>
<logic-app-name>
<primary-contact@example.com>
<teams-chat-or-channel-id>
```

## Storage Networking

The queue-based design removes public inbound Logic App webhooks. Storage account networking still needs environment-specific review.

Common options include:

- selected networks with trusted Microsoft services allowed
- private endpoints
- organization-specific network restrictions

Do not describe the deployment as fully private unless storage, connector, monitoring, and outbound integration paths have all been reviewed.

## Monitoring and Audit Notes

- Keep Logic App run history retention aligned with operational audit needs.
- Keep log queues protected with the same care as the main queues because they store original Event Grid payloads.
- Do not put customer-sensitive notes or incident details into notification templates.
- If reports are forwarded into ITSM, CRM, or dashboards, treat that as a separate data-sharing path.
