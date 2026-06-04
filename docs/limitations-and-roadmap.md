# Limitations and Roadmap

This repo is a reference implementation. It should be reviewed and adapted before production use.

## Current Limitations

- The workflows are Logic Apps Consumption JSON definitions, not a full deployment product.
- Office 365 and Teams connector setup is environment-specific.
- Least-privilege restore point permissions should be validated for each tenant.
- There is no central multi-customer orchestration layer.
- Restore point consistency depends on VM OS, agent health, workload support, and configuration.
- Office 365 and Teams connector actions are notification examples, not a complete communications platform.
- The workflow does not update ITSM tickets directly in this reference implementation.

## Roadmap Ideas

- Add Bicep or Terraform deployment templates.
- Add ITSM integration through an outbox queue instead of embedding ITSM logic in the core workflows.
- Add Log Analytics dashboards for workflow health and patch outcomes.
- Add a custom least-privilege role definition for VM start and restore point operations.
- Add a service desk dashboard for current run status, queue backlog, and failed workflow actions.


