# Custom Role and Permission Workflows

This document defines how administrators create, review, assign, change, test and retire custom roles. It extends the role-administration overview in `PLATFORM-AND-ACCESS-WORKFLOWS.md`.

## 1. Concepts and scope

- **Permission:** Atomic capability such as `employee.read`, `employee.update`, `leave.approve` or `timesheet.export`.
- **Role:** Named, versioned collection of permissions intended for a job responsibility.
- **Assignment:** Grant of a role to a user within a defined tenant/company scope and, where supported, an effective date range.
- **Custom role:** Administrator-defined role built from permissions the administrator is authorized to delegate.
- **System role:** Platform-managed role whose protected definition cannot be edited or deleted by company administrators.

A role grants capabilities; it does not by itself bypass tenant/company membership, resource ownership, record-level rules, approval separation-of-duties or field-level privacy controls.

## 2. Create a custom role

**Actors:** Company Administrator, Security Administrator.  
**Preconditions:** Actor has `role.create` and permission-delegation authority in the target scope.

### Main flow
1. Administrator opens Settings → Security → Roles.
2. Administrator selects the tenant/company scope where the role will be available.
3. Administrator chooses Create Custom Role.
4. Administrator enters role name, unique code, description and optional business purpose.
5. System loads only assignable permissions within the administrator's delegation boundary.
6. Administrator selects permissions grouped by module and capability.
7. System displays a human-readable permission summary, including sensitive capabilities such as export, employee data access, approvals and administration.
8. System validates role code uniqueness, scope, protected permissions and delegation limits.
9. System checks for incompatible permission combinations defined by security policy.
10. Administrator reviews and confirms.
11. API creates the role and its permission mappings transactionally as version 1.
12. System audits creator, scope, permission set and timestamp.
13. Role becomes Available for assignment only after successful commit.

### Validation and exceptions
- Duplicate role code within the defined scope: reject.
- No permissions selected: allow only if policy explicitly supports a placeholder role; otherwise reject.
- Platform-only permission requested by company administrator: reject.
- Permission outside administrator's own delegation boundary: reject; do not silently omit it.
- Conflicting permissions (for example, requester and approver for the same controlled process): warn or block according to separation-of-duties policy.
- Save failure: no partial role or permission mappings.

## 3. Permission catalogue and change workflow

**Actors:** Platform Security Administrator, Product/Module Administrator.

1. Authorized administrator proposes a new permission code.
2. Proposal includes module, action, resource scope, description, risk classification and API policy usage.
3. Security/design review confirms least-privilege semantics and whether the permission is platform-, tenant- or company-scoped.
4. Development adds the permission to the canonical permission catalogue and enforces it in API policies/handlers.
5. Deployment migrates or seeds the permission definition idempotently.
6. Existing custom roles are not automatically granted the new permission.
7. Administrators are informed that the new permission is available for deliberate assignment.
8. Tests verify both allowed and denied API paths.

**Rule:** A permission must not appear as assignable until the backend actually enforces it. Hiding a menu item is not enforcement.

## 4. Edit a custom role

**Actors:** Role Administrator.  
**Preconditions:** Role is custom, active and within the actor's administration scope.

1. Administrator opens the role and selects Edit.
2. System displays current role version, assigned users/count and current permission set.
3. Administrator changes name/description and/or permissions.
4. System validates delegation limits, protected permissions and separation-of-duties constraints.
5. System shows a before/after diff and impact summary, including users who will gain or lose capabilities.
6. Administrator confirms the change and provides a reason for high-risk permission changes.
7. API saves a new role version and permission mappings transactionally.
8. System invalidates or refreshes relevant authorization caches.
9. Subsequent API authorization checks use the latest effective role version according to the consistency policy.
10. Audit log stores old/new permission sets, actor, reason and role version.

### Rules
- Do not overwrite historical audit evidence.
- Do not allow administrators to grant permissions they cannot delegate.
- Removing a permission takes effect within the documented cache/token propagation window; sensitive permissions should be checked server-side on every request.
- If the role is system-managed, use the controlled platform role update process.

## 5. Assign a custom role to a user

**Actors:** Company Administrator, User Access Administrator.

1. Administrator selects a user and the target tenant/company membership.
2. System verifies the user and membership are active and in the same authorized scope.
3. Administrator selects one or more assignable roles.
4. System displays effective permissions resulting from all roles and direct grants, including overlap and conflicts.
5. Administrator enters optional effective-from/effective-to dates and assignment reason.
6. API validates delegation authority, scope, dates, membership state and duplicate active assignment.
7. Administrator confirms.
8. System creates the role assignment and audits the change.
9. User is notified where configured.
10. Authorization reflects the assignment on the next permitted evaluation.

### Exceptions
- User has no active membership in the target company: reject.
- Role belongs to another tenant/company scope: reject.
- Assignment would violate an enforced separation-of-duties rule: block or route for authorized exception.
- Assignment already exists: update only through an explicit edit/renewal operation; avoid duplicate active rows.

## 6. Change or remove a role assignment

1. Administrator opens the user's access summary.
2. System shows current roles, scope, effective dates and derived permissions.
3. Administrator selects change, suspend or revoke.
4. System validates that the actor can manage the assignment and that administrative continuity is preserved.
5. Administrator provides a reason for sensitive changes.
6. API updates the assignment state/effective dates.
7. Authorization caches are invalidated or refreshed.
8. System audits before/after state and notifies the user where appropriate.

Removing a company-scoped role must not remove unrelated memberships or roles in other companies. Do not delete historical assignment records if they are needed for audit.

## 7. Role retirement and replacement

**Actors:** Security Administrator, Company Administrator.

1. Administrator selects a custom role and chooses Retire.
2. System displays active assignments and identifies users who would lose access.
3. Administrator selects a replacement role for each affected group or confirms a controlled no-role outcome.
4. System validates replacement scope and permission impact.
5. Administrator confirms retirement with a reason and effective date.
6. System prevents new assignments to the retired role.
7. Existing assignments are migrated/revoked through explicit audited operations.
8. Role is marked Retired; historical assignments and audit events remain queryable.
9. Reports identify any user left without required access.

**Rule:** Do not hard-delete a role that has historical assignments or audit references.

## 8. Permission preview and access simulation

**Actors:** Role Administrator, Security Administrator.

1. Administrator selects a user, role or proposed permission set.
2. System calculates effective permissions within a selected tenant/company context.
3. System identifies the source of each permission (role, direct grant or inherited/system assignment).
4. System shows denied capabilities and conflicts where supported.
5. Optional “simulate” evaluates representative resource scopes without executing mutations.
6. Simulation results are advisory; actual API authorization remains authoritative.
7. Access preview is audited when it exposes sensitive access information.

## 9. Emergency access and break-glass role

**Actors:** Authorized Security Administrator, incident responder.

1. Incident responder records incident/ticket reference and business justification.
2. Authorized administrator grants a predefined, tightly scoped emergency role for a short approved duration.
3. System requires strong authentication and, where supported, second-person approval.
4. Assignment is time-bound and prominently flagged.
5. System records all actions performed under the emergency assignment.
6. Assignment expires automatically or is revoked at incident closure.
7. Security reviews the activity and records findings.

Emergency access must not be implemented as an unlogged permanent custom role or a shared administrator account.

## 10. Authorization evaluation rules

For every API request:
1. Authenticate the caller.
2. Resolve the global user and active membership.
3. Resolve tenant/company/resource scope from trusted server-side context.
4. Load effective permissions from active role assignments and approved direct grants.
5. Apply endpoint policy and resource-level authorization.
6. Apply field-level and separation-of-duties constraints.
7. Execute only if all required checks pass.
8. Audit sensitive decisions and mutations according to policy.

A client-side permission list is for user experience only. It must never be the authorization authority.

## 11. Suggested role lifecycle

Suggested states: Draft, Active, Retired. Suggested assignment states: Pending, Active, Suspended, Revoked, Expired.

- Draft → Active after validation and confirmation.
- Active → Retired through the retirement workflow.
- Pending → Active after effective date/approval.
- Active → Suspended, Revoked or Expired through controlled assignment operations.
- Retired roles cannot receive new assignments.

Use separate state models for role definitions and role assignments.

## 12. Audit and security requirements

Record at minimum:
- Role ID, role code, scope and role version.
- Permission codes added/removed and before/after snapshots.
- Assignment ID, user ID, membership ID and effective dates.
- Actor, reason, approval/incident reference and UTC timestamp.
- Request/correlation ID and outcome.
- Authorization cache invalidation or propagation event where applicable.

Never log credentials, tokens or secrets. Restrict who can view access reports and audit details.

## 13. Required QA scenarios

- Create a custom role with valid permissions.
- Reject duplicate role code and out-of-scope permissions.
- Prevent privilege escalation beyond the administrator's delegation boundary.
- Verify UI hiding does not replace API authorization.
- Edit a role and confirm permission changes take effect within the documented window.
- Assign roles only to valid memberships in the correct scope.
- Verify one company assignment does not affect another company membership.
- Retire an in-use role without losing audit history.
- Enforce last-administrator and separation-of-duties safeguards.
- Verify emergency access expires and all actions are traceable.
- Test concurrent edits, retries, failed transactions and notification delivery failure.
