# HRMS Workflow Documentation

This folder defines end-to-end business and operational workflows for the HRMS platform. It complements `../HRMS-PROJECT-BLUEPRINT.md` and module-level technical specifications.

## Workflow catalogue

| Document | Coverage |
|---|---|
| [Platform and access workflows](./PLATFORM-AND-ACCESS-WORKFLOWS.md) | Tenant/company onboarding, identity, membership, roles, permissions, login context and access revocation |
| [Company and employee workflows](./COMPANY-EMPLOYEE-WORKFLOWS.md) | Company setup, organization masters, working week, holidays, employee lifecycle and user mapping |
| [Employee-specific workflows](./EMPLOYEE-SPECIFIC-WORKFLOWS.md) | Employee self-service, profile changes, documents, leave, timesheets, manager changes, schedules, assets, exit clearance and rehire |
| [Custom role and permission workflows](./CUSTOM-ROLE-AND-PERMISSION-WORKFLOWS.md) | Custom role creation, permission catalogue, role edits, assignment, revocation, retirement, access simulation and emergency access |
| [Leave management workflows](./LEAVE-MANAGEMENT-WORKFLOWS.md) | Policy setup, balance provisioning, leave application, approval, cancellation, adjustment and reconciliation |
| [Timesheet workflows](./TIMESHEET-WORKFLOWS.md) | Period configuration, entry, submission, approval, rejection, correction and reporting |
| [Cross-module and operational workflows](./CROSS-MODULE-AND-OPERATIONS-WORKFLOWS.md) | Notifications, audit, exceptions, data lifecycle, support and release operations |

## Workflow notation

- **Actor:** person or system initiating an action.
- **Precondition:** state that must be true before the action.
- **Main flow:** expected successful path.
- **Alternate / exception flow:** supported variation or failure.
- **State transition:** allowed change to the business object's lifecycle.
- **Audit:** events that must be recorded.
- **Authorization:** permission and resource-scope checks required.

## Global workflow rules

1. The API is authoritative. UI visibility and route guards are not security controls.
2. Every tenant/company-owned operation resolves and validates the active membership on the server.
3. Every state transition is validated against the current persisted state; clients cannot directly set protected status fields.
4. Multi-record business changes execute transactionally.
5. Notifications are emitted after the business transaction commits; delivery failure does not roll back a committed business action.
6. Approved historical transactions remain traceable when master data or policies change.
7. Every workflow has explicit validation, failure feedback, audit and concurrency behavior.
8. All dates and timestamps follow the documented business time-zone policy; instants are persisted in UTC.

## Standard status and audit conventions

Use module-specific status enums rather than one universal status column. Status values in these documents are recommended business states; exact enum names and transitions must be aligned with the module implementation.

For each workflow, record at minimum:
- Actor/user ID and tenant/company context.
- Entity type and identifier.
- Action and previous/new state when applicable.
- UTC timestamp and correlation/request ID.
- Reason/comment for sensitive overrides, rejection, cancellation or adjustment.

## How to use these documents

Product owners should validate business rules and alternate flows. Architects should map the workflows to module boundaries and transactions. Developers should implement server-side validation and state transitions. QA should convert each main and exception path into test cases. Any deviation should be captured in an Architecture Decision Record or module specification.