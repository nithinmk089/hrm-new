# Employee-Specific Workflows

This document expands the employee lifecycle into task-level workflows. It complements `COMPANY-EMPLOYEE-WORKFLOWS.md`; where that document gives the lifecycle overview, this document specifies the employee-facing, HR-facing and manager-facing journeys.

## 1. Employee self-service access and profile

**Actors:** Employee, HR Administrator.  
**Preconditions:** Employee is Active (or another policy-approved state), has an active company membership and the relevant self-service permission.

### Main flow
1. Employee signs in and selects the applicable company context.
2. Application loads only the employee record linked to the authenticated global user and active membership.
3. Employee opens My Profile.
4. System displays profile fields according to field-level permissions and privacy policy.
5. Employee edits only self-service-editable fields (for example, personal contact details or emergency contact details).
6. API validates formats, required fields, allowed changes and effective-date rules.
7. Employee reviews and submits the change.
8. System saves the request or applies the change according to the configured approval policy.
9. If approval is required, the request is routed to HR; otherwise the profile is updated immediately.
10. Employee receives confirmation and can view request status.

### Exceptions and controls
- Employee attempts to change employee code, company, department, designation, manager, employment dates or status: reject or route to an authorized HR workflow.
- User has no unique employee mapping: show a controlled profile-unavailable message; never guess by email alone.
- Concurrent HR update: detect version conflict and ask the employee to reload.
- Sensitive data is masked in list views and exposed only with explicit permission.

## 2. Personal information change request

**Actors:** Employee, HR Reviewer.  
**Main flow**
1. Employee selects a supported field and enters the proposed value and reason, where required.
2. System records current value, proposed value, submitter and timestamp.
3. System validates the proposed value and checks for duplicate/conflicting requests.
4. Request enters PendingReview.
5. HR reviews the before/after values and supporting evidence if policy requires it.
6. HR approves or rejects with a reason.
7. On approval, system applies the change transactionally and records the effective date.
8. Employee is notified and the request becomes read-only.

**Rules:** No direct client-side mutation of protected employee fields; rejected requests do not change the employee master; approval and application must be idempotent.

## 3. Employee document submission and verification

**Actors:** Employee, HR Document Reviewer.  
**Preconditions:** Document category is configured and upload is enabled.

### Main flow
1. Employee opens My Documents and selects a permitted document category.
2. Employee uploads a file and enters document metadata (type, issue/expiry date where applicable).
3. API validates file size, extension, MIME type, malware-scan status and employee scope.
4. File is stored in private object storage; database stores metadata and a protected storage reference, not a public URL.
5. Document is marked PendingVerification.
6. HR reviewer opens the document through an authorized, time-limited access mechanism.
7. Reviewer verifies or rejects the document and supplies comments.
8. System updates verification state and records reviewer, timestamp and reason.
9. Employee receives the outcome and can replace a rejected/expired document.

### Controls
- Do not expose storage keys or permanent public links.
- Restrict document categories and access by role.
- Record access to sensitive documents.
- Retention, legal hold and deletion follow approved company policy.

## 4. Leave self-service journey

**Actors:** Employee, Manager, HR.  
**Preconditions:** Employee is eligible for the leave type and has a valid balance/policy.

1. Employee opens Leave and views applicable balances and policy information.
2. Employee selects leave type, date range, partial-day option and reason.
3. System calculates working days using the employee's effective working week, holiday calendar and leave rules.
4. System checks balance, overlapping requests, notice period, blackout dates and supporting-document requirements.
5. Employee reviews the calculated duration and submits.
6. Request is routed to the configured approver chain.
7. Employee tracks Pending, Approved, Rejected, Cancelled or other configured state.
8. On approval, balance reservation/deduction follows the leave accounting design.
9. Employee may withdraw or request cancellation subject to policy and current state.
10. System notifies employee, approvers and relevant calendar integrations.

**Important:** The API recalculates duration and eligibility at submission and approval; it must not trust totals sent by Angular.

## 5. Timesheet self-service journey

**Actors:** Employee, Manager, Timesheet Administrator.  
**Preconditions:** Employee is timesheet-enabled and the period is open.

1. Employee opens the current timesheet period.
2. System loads eligible projects, tasks, cost centres or work categories according to assignment and access scope.
3. Employee enters hours by date and work item, with comments where required.
4. System validates date range, daily/weekly limits, working days, required dimensions and duplicate rows.
5. Employee saves a draft; drafts remain editable.
6. Employee reviews period totals and submits.
7. System validates completeness and transitions the timesheet to PendingApproval.
8. Manager approves, rejects with comments or requests correction.
9. Employee corrects and resubmits when required.
10. Approved timesheets become immutable except through a controlled reopen/correction workflow.

## 6. Employee manager and organization change

**Actors:** HR Administrator, current manager, receiving manager.  
**Main flow**
1. HR initiates a manager/department/office/designation change with effective date and reason.
2. System shows current assignment, proposed assignment, direct reports and pending approval tasks.
3. API validates the target employee and all target organization masters belong to the authorized company and are active for the effective date.
4. API validates manager eligibility and prevents self-reporting and reporting cycles.
5. Where configured, current and receiving managers acknowledge the change.
6. HR confirms the change.
7. System creates an effective-dated employment assignment rather than overwriting history.
8. Approval routing and employee directory reflect the new manager from the effective date.
9. Historical transactions retain the manager and organization context applicable when they were created.
10. Employee and affected managers are notified.

### Exceptions
- Manager is inactive or outside permitted scope: reject.
- Pending approvals exist: reassign or retain according to explicit policy; never silently drop them.
- Effective date is in the past: require elevated permission and reason.
- Cross-company move: invoke the transfer workflow and validate both company scopes.

## 7. Employee attendance and work schedule visibility

**Actors:** Employee, HR Administrator.  
**Main flow**
1. Employee opens My Work Schedule.
2. System resolves the employee's effective working-week, office calendar, holidays and approved schedule exceptions.
3. Employee views scheduled workdays, non-working days and applicable holidays.
4. HR changes a schedule through an effective-dated administrative workflow.
5. System displays the date from which the new schedule applies.
6. Leave and timesheet calculations use the applicable schedule version for each date.

**Rule:** A schedule display is informational; any attendance or time calculation must use server-side effective-dated rules.

## 8. Employee asset assignment and return

**Actors:** Employee, HR/Asset Administrator, Manager.  
**Main flow**
1. Authorized administrator selects an active employee and an available asset.
2. System validates asset availability, company ownership and assignment eligibility.
3. Administrator records assignment date, condition, accessories and acknowledgement requirement.
4. Employee acknowledges receipt where enabled.
5. Asset status becomes Assigned and the employee profile shows the assignment.
6. On return, administrator records return date, condition and any issue.
7. System marks the asset Available, UnderMaintenance or Retired according to inspection outcome.
8. Assignment and return events are audited.

**Termination dependency:** Employee offboarding must list all assigned assets and record their disposition before final closure, unless an authorized exception is recorded.

## 9. Employee separation and exit clearance

**Actors:** Employee, Manager, HR, IT/Access Administrator, Asset Administrator, Payroll/Finance where integrated.  
**Preconditions:** Separation is initiated by an authorized HR user or approved resignation process.

1. Employee submits resignation where self-service resignation is enabled, or HR records an employer-initiated separation.
2. System captures proposed last working day, reason category and required notice details.
3. HR reviews and approves the separation according to policy.
4. System creates an exit checklist with tasks for manager, HR, IT, asset custodian and other configured functions.
5. Manager records handover and pending work disposition.
6. Asset custodian records return or approved exception for each asset.
7. IT/access administrator schedules membership suspension/revocation for the effective date.
8. HR resolves outstanding leave, timesheet, approval and employee-document tasks.
9. Payroll/Finance receives the required separation data if integration is enabled.
10. HR completes the exit checklist and confirms the last working day.
11. Employee status transitions to Terminated/Separated according to the approved state model.
12. System revokes company access without disabling unrelated global identity memberships.
13. Historical records remain available to authorized HR/audit users.

### Exceptions
- Incomplete clearance: block final completion or require an authorized, reasoned override.
- Employee is an approver/manager: reassign direct reports and outstanding workflow tasks.
- Separation date changes or withdrawal: use a controlled amendment/reversal; do not delete the original request.
- Employee has an active leave request spanning separation: apply approved policy and preserve an audit trail.

## 10. Rehire or reactivation

**Actors:** HR Administrator, Company Administrator.  
1. HR searches for the prior employee record using approved identifiers.
2. System presents potential matches within authorized scope; HR confirms the correct person.
3. HR selects Rehire/Reactivate and enters new employment dates and assignment.
4. System links to the existing global user where identity continuity is verified; it does not create duplicate global identities.
5. System creates a new effective-dated employment episode/assignment where the data model supports it.
6. HR configures new membership, roles, leave eligibility and timesheet eligibility.
7. System validates that old terminated memberships and access are not accidentally reactivated.
8. HR confirms; system audits and notifies the relevant parties.

## 11. Employee directory and colleague lookup

**Actors:** Employee, Manager, HR.  
1. User opens the employee directory.
2. API applies active company context and permitted organizational visibility.
3. Search supports approved fields and pagination.
4. Results expose only directory-safe fields.
5. Opening a profile rechecks authorization and field-level visibility.
6. Export, bulk download and sensitive-field access require separate permissions and audit events.

## 12. Employee workflow states

Suggested request states (configure per workflow): Draft, Submitted, PendingReview, Approved, Rejected, Withdrawn, Applied, Cancelled, Expired.

Suggested document states: PendingUpload, PendingVerification, Verified, Rejected, Expired, Superseded.

Suggested asset assignment states: Requested, Assigned, ReturnPending, Returned, ExceptionApproved.

These are recommendations, not a mandate to use one universal status column. Each aggregate must define its own valid transitions.

## 13. Cross-cutting acceptance criteria

- Employee identity is resolved through the authenticated user-to-employee mapping; never rely on a browser-supplied employee ID alone for self-service.
- All reads and writes enforce tenant, company, membership and resource-level authorization on the API.
- Employee-visible data is minimized; sensitive fields and documents require explicit permissions.
- Effective-dated changes preserve history and do not rewrite approved historical transactions.
- Every approval, rejection, override, upload, download, assignment and separation action is audited.
- State transitions are transactional, concurrency-safe and idempotent where retries are possible.
- Notifications are sent after commit and can be retried without duplicating business actions.
- All workflows have positive, negative, authorization, concurrency and audit tests.
