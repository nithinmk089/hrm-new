# Cross-Module and Operational Workflows

## 1. Employee onboarding orchestration

**Actors:** HR Administrator, Employee module, Identity module, Leave module, Timesheet module.

1. HR creates the employee record.
2. Employee module validates company and organization mappings.
3. HR links or invites the global user through the Identity workflow.
4. Identity module creates/validates membership and role assignments.
5. Employee module links the user identity to the employee record.
6. HR confirms leave eligibility and requests initial balance provisioning.
7. Timesheet eligibility and period setup are applied according to company policy.
8. Notifications are queued after each successful committed workflow.
9. Onboarding status dashboard shows completed, pending and failed steps.

**Consistency:** Do not attempt one giant distributed transaction. Use explicit onboarding status/checklist and retryable, idempotent module operations. A failure in invitation delivery must not erase the employee record.

## 2. Employee termination orchestration

1. HR initiates termination with effective date and reason.
2. Employee module loads outstanding approvals, leave requests, timesheets and assigned assets where those modules exist.
3. HR resolves/reassigns open approval tasks.
4. Leave module handles future approved leave and outstanding requests according to policy.
5. Timesheet module closes or transfers pending periods according to policy.
6. Asset workflow records return/transfer actions if asset assignment is implemented.
7. Identity module revokes company membership at the effective time.
8. Employee status is updated and historical records retained.
9. Final audit and notification events are recorded.

## 3. Notification lifecycle

1. Business use case validates and commits its transaction.
2. Application records a notification/outbox event in the same transaction where reliable delivery is required.
3. Background worker reads pending events.
4. Worker resolves recipient and approved template.
5. Provider sends the notification.
6. Worker records success/provider reference.
7. Transient failure is retried with bounded exponential backoff.
8. Permanent failure is dead-lettered or surfaced for operator review.
9. Duplicate delivery is minimized using event/message identifiers and idempotent processing.

**Rules:** Notifications are not the source of truth for workflow state. Never include unnecessary sensitive employee details in email or push content.

## 4. Audit event lifecycle

1. Sensitive use case identifies the actor, tenant/company, target entity and action.
2. Audit record is written in the same transaction for critical state changes where possible.
3. Audit payload contains only approved before/after data.
4. Audit store restricts update/delete to controlled retention operations.
5. Authorized auditor searches by entity, actor, date and action within permitted scope.
6. Export and privileged audit access are themselves audited.

## 5. Error handling and recovery

### User/business validation failure
- Return field-level validation or a stable business error code.
- Do not write partial business state.
- Provide actionable but non-sensitive UI feedback.

### Authorization failure
- Stop processing before data mutation.
- Return 401 or 403 according to authentication state.
- Record security telemetry without exposing protected resource details.

### Concurrency conflict
- Detect stale rowversion/ETag or equivalent.
- Return conflict response.
- Ask user to refresh and reconcile; never silently overwrite another user's changes.

### External dependency failure
- Apply timeout and cancellation.
- Retry only safe/idempotent operations.
- Preserve committed business state.
- Surface integration status for support.

### Database or transaction failure
- Roll back the transaction.
- Return sanitized error with correlation ID.
- Capture protected diagnostics and alert when thresholds are exceeded.

## 6. Data correction and master-data retirement

1. User requests correction or retirement of a referenced master.
2. API validates permission and checks dependent records.
3. System shows impact (active employees, pending requests, future periods).
4. User chooses a supported migration/reassignment plan.
5. System applies effective-dated changes or deactivates the master.
6. Historical transactions retain the original reference/snapshot as required.
7. Audit event records reason and impact.

Hard deletion is not the normal lifecycle for referenced HR records.

## 7. File/document upload (when enabled)

1. User requests an upload for an authorized entity.
2. API validates entity access, file size, allowed extension and declared content type.
3. File is scanned/validated according to the security policy.
4. File is stored in private object storage with a non-guessable key.
5. Metadata and entity association are persisted.
6. Downloads require a fresh authorization check and short-lived access mechanism.
7. Retention/deletion follows the relevant HR data policy.
8. File access and deletion are audited.

Never trust filename or MIME type alone. Do not expose private storage containers publicly.

## 8. Scheduled job operations

For accrual, period generation, reminders, rollover and cleanup jobs:
- Use a unique execution key and idempotent processing.
- Record start/end, triggering identity, parameters, counts and failure summary.
- Process bounded batches.
- Isolate per-employee failures where safe.
- Provide retry and reconciliation operations.
- Prevent concurrent duplicate runs using a lock/lease or database uniqueness.
- Use UTC scheduling with explicit business-date conversion.
- Do not silently skip failed records.

## 9. Deployment and database migration workflow

1. CI restores, builds, tests and scans source.
2. Build immutable artifacts once.
3. Review migration scripts and compatibility impact.
4. Back up production data and verify recovery readiness for high-risk changes.
5. Deploy backward-compatible application/database changes in the approved order.
6. Apply migration through a controlled identity and logged pipeline step.
7. Run health checks and smoke tests.
8. Monitor errors, latency and critical workflows.
9. Promote the same artifact through environments.
10. If verification fails, execute the documented rollback/forward-fix plan.

Destructive changes require explicit approval and a tested recovery plan. Do not assume every database migration can be reversed safely.

## 10. Production incident workflow

1. Alert or user report is received.
2. Support creates an incident with severity, affected service and start time.
3. On-call engineer uses correlation IDs and telemetry to identify scope.
4. Contain the issue while protecting employee data.
5. Communicate impact and workaround to stakeholders.
6. Restore service using rollback, failover or forward fix.
7. Validate critical sign-in, employee, leave and timesheet journeys.
8. Close incident after monitoring confirms stability.
9. Complete root-cause analysis and corrective actions for material incidents.

## 11. Backup and recovery workflow

- Configure automated backups and retention according to approved RPO/RTO.
- Monitor backup success and alert on failure.
- Perform periodic restore drills in an isolated environment.
- Validate database consistency and application connectivity after restore.
- Document recovery steps, owners, credentials handling and escalation.
- Record restore-test evidence and remediation items.

## 12. Cross-module invariants

1. Identity is global; membership grants scoped access.
2. Employee records are business records, not authentication identities.
3. Company/tenant ownership is validated at every module boundary.
4. Leave and timesheet history must survive employee status changes.
5. Approval decisions are immutable events in the workflow history.
6. Notifications do not determine business status.
7. Master-data changes must not silently rewrite historical outcomes.
8. Retries must be idempotent for scheduled and integration workflows.
9. All privileged exceptions require an explicit permission, reason and audit trail.
