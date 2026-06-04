# Limitations and Roadmap

This repo is a reference implementation. It should be reviewed and adapted before production use.

## Current Limitations

- The workflows are Logic Apps Consumption JSON definitions, not a full deployment product.
- Office 365 and Teams connector setup is environment-specific.
- Least-privilege restore point permissions should be validated for each tenant.
- The fast-consume queue pattern deletes the source message before heavy work completes.
- There is no durable idempotency store keyed by maintenance correlation ID.
- There is no central multi-customer orchestration layer.
- Storage networking is environment-specific and must be reviewed.
- Post-patch reporting depends on Azure Resource Graph patch result availability.
- Restore point consistency depends on VM OS, agent health, workload support, and configuration.
- Office 365 and Teams connector actions are notification examples, not a complete communications platform.
- The workflow does not update ITSM tickets directly in this reference implementation.

## Roadmap Ideas

- Add Bicep or Terraform deployment templates.
- Add a durable state table for run tracking and idempotency.
- Add a retry or quarantine queue for failed heavy-work stages.
- Add ITSM integration through an outbox queue instead of embedding ITSM logic in the core workflows.
- Add Log Analytics dashboards for workflow health and patch outcomes.
- Add standardized notification templates.
- Add a custom least-privilege role definition for VM start and restore point operations.
- Add restore point retention and cleanup automation.
- Add a service desk dashboard for current run status, queue backlog, and failed workflow actions.

## Extension Pattern

Keep the core patch workflow focused:

```text
AUM event -> Event Grid -> Queue -> Logic App -> Azure operations/reporting
```

For ITSM, CRM, dashboards, or customer-specific integrations, prefer publishing a clean event or report artifact to a separate queue, table, or storage location. That keeps the base workflow reusable across customers.
