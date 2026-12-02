# Leave Management Workflows

## 1. Leave policy and leave type configuration

**Actors:** HR Administrator, Company Administrator.

### Main flow
1. Administrator selects company and creates or edits a leave type.
2. Defines code, display name, unit (day/hour), paid/unpaid classification and active dates.
3. Defines policy rules: eligibility, entitlement, accrual, carry-forward, maximum balance, negative balance allowance, notice period, attachment requirement and applicable employee groups as supported.
4. Defines calculation rules for weekends, holidays, half-days and partial days.
5. System validates rule combinations and effective-date overlap.
6. Administrator previews sample calculations.
7. Policy is saved and published.
8. System records policy version and audit event.

### Rules
- Do not change historical transactions retroactively without a controlled recalculation.
- Every leave request must be evaluated against the applicable policy version.
- Policy changes must have effective dates and an impact assessment.

## 2. Leave balance provisioning

**Actors:** HR Administrator, authorized automation/job.

### Manual provisioning flow
1. HR selects company, leave type, employee or eligible employee group, and balance period.
2. System loads only eligible active employees within the authorized company.
3. HR enters entitlement/opening balance or selects a configured provisioning rule.
4. API validates employee eligibility, policy version, period, duplicate provisioning and configured limits.
5. System previews all proposed balance movements.
6. HR confirms.
7. System creates provisioning transactions and updates/rebuilds the balance projection within a database transaction.
8. System records actor, source, period and reason.
9. Employee balance view reflects the committed result.

### Automated accrual flow
1. Scheduled process identifies eligible employees and policies for the accrual date.
2. Process uses an idempotent period key to prevent duplicate accrual.
3. Each employee's eligibility and effective policy are evaluated.
4. Accrual ledger entries are created transactionally.
5. Failures are isolated and reported for retry; successful employees are not duplicated on rerun.
6. HR receives a run summary.

### Adjustment flow
- HR selects employee, leave type, amount, reason and effective date.
- System shows current balance and proposed effect.
- API validates permission, scope, limits and reason.
- Adjustment is posted as a new ledger movement; prior entries are not overwritten.
- High-impact adjustments may require a second approver according to policy.

## 3. Employee applies for leave

**Actor:** Employee.  
**Preconditions:** Employee is active/eligible, leave type is available and the employee has a valid membership.

### Main flow
1. Employee opens Leave and selects Apply.
2. Selects leave type, start/end dates, full/half-day or partial-day option and reason.
3. UI requests a server-side preview of duration, holidays, non-working days and available balance.
4. Employee reviews the preview and submits.
5. API resolves employee identity and company from authorized context; it does not trust employee/company IDs from the browser.
6. API validates policy eligibility, dates, overlap, notice period, attachment requirements and balance.
7. API creates a Pending request and approval task(s).
8. API commits request and workflow state transactionally.
9. Notification is queued after commit.
10. Employee sees request reference and current status.

### Validation rules
- Start date must not violate policy.
- End date must be on or after start date.
- Partial-day options must follow configured rules.
- Overlapping pending/approved requests are rejected unless policy permits them.
- Duration is calculated on the server using the applicable calendar and policy.
- Balance is checked using a concurrency-safe reservation or posting strategy.
- Attachments are validated for type, size and access if required.

## 4. Manager reviews leave request

**Actor:** Assigned Manager or authorized delegate.

### Main flow
1. Manager opens the approval queue.
2. System returns only tasks assigned to the manager or accessible through an authorized delegation.
3. Manager opens request and views relevant employee, dates, duration, reason and balance information permitted by policy.
4. Manager chooses Approve, Reject or Return for Correction if that action is supported.
5. Manager provides a comment/reason where required.
6. API revalidates task assignment, current request state, permission and concurrency version.
7. API records decision and changes workflow state transactionally.
8. For final approval, the system posts the leave balance movement/reservation according to the agreed accounting model.
9. Notification is queued after commit.
10. Employee and HR views reflect the new status.

### Alternate flows
- Manager no longer has authority: reject the action and route task for reassignment.
- Request already processed: return a conflict response; do not process twice.
- Manager rejects: request becomes Rejected; no leave debit is posted.
- Return for correction: request returns to an editable state and employee receives comments.
- Multi-level approval: completion of one stage creates the next stage; final approval alone triggers final posting.

## 5. Leave cancellation or withdrawal

**Actor:** Employee or authorized HR user.

### Main flow
1. User opens an existing request.
2. System checks whether cancellation is allowed for its current state and date.
3. User supplies cancellation reason.
4. API validates ownership/permission, policy and concurrency.
5. Pending request is withdrawn without a balance debit.
6. Approved future leave is cancelled through an authorized cancellation transition and corresponding balance reversal.
7. Past or partially consumed leave follows a controlled HR adjustment process.
8. System records cancellation and reversal as separate audit/ledger events.
9. Notifications are queued.

### Rules
- Never delete an approved leave request to simulate cancellation.
- Reversal entries must reference the original transaction.
- Cancellation after leave start may require HR approval or be disallowed by policy.

## 6. Leave balance inquiry

1. Employee opens My Leave Balance.
2. API resolves employee and company context.
3. API returns balances by leave type, period and relevant status.
4. UI distinguishes available, pending/reserved, consumed and projected amounts according to the chosen accounting model.
5. Manager/HR team views are limited to permitted employee scope.
6. Balance details can be traced to ledger transactions by authorized HR users.

## 7. Leave year rollover and carry-forward

**Actor:** Scheduled job and HR Administrator.

1. Identify employees and leave policies at the leave-year boundary.
2. Calculate closing balance from ledger movements.
3. Apply carry-forward cap, expiry and rounding rules.
4. Create carry-forward ledger entries with source period and policy version.
5. Mark expired amounts through explicit expiry movements.
6. Validate totals and reconcile opening/closing figures.
7. Publish a run report for HR review.
8. Reruns must be idempotent and must not duplicate entries.

## 8. Leave request state model

Suggested states:
- Draft
- PendingApproval
- ReturnedForCorrection
- Approved
- Rejected
- Withdrawn
- Cancelled
- PartiallyCancelled (only if partial cancellation is supported)

Typical transitions:
- Draft -> PendingApproval
- PendingApproval -> Approved / Rejected / ReturnedForCorrection / Withdrawn
- ReturnedForCorrection -> PendingApproval / Withdrawn
- Approved -> Cancelled or PartiallyCancelled under policy
- Rejected -> no direct transition; a new request is created

The implementation must define whether approval reserves balance and whether final consumption occurs on approval, on leave date or through attendance integration. Choose one ledger model and use it consistently.

## 9. Required audit and tests

Audit submission, approval, rejection, return, withdrawal, cancellation, provisioning, accrual, carry-forward and manual adjustment. Tests must cover overlapping requests, insufficient balance, policy boundaries, weekends/holidays, half-days, duplicate accrual runs, concurrent approvals, manager scope, cross-company access and cancellation reversals.