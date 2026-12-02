# Timesheet Management Workflows

## 1. Timesheet policy and period configuration

**Actors:** Company Administrator, HR Administrator.

### Main flow
1. Administrator selects company and eligible employee group.
2. Defines period cadence (weekly, biweekly or monthly as approved), start/end boundaries and submission deadline.
3. Defines working days, expected hours, daily maximums and required entry rules.
4. Defines whether non-working days and holidays require zero entries or are omitted.
5. Defines correction/reopen and late-submission rules.
6. System validates period boundaries and overlapping configuration.
7. Administrator publishes configuration with an effective date.
8. Configuration changes apply to future periods unless a controlled correction is approved.

## 2. Timesheet period generation

**Actor:** Scheduled job or authorized administrator.

1. Process identifies active employees eligible for timesheets.
2. Resolves applicable company, working-week and timesheet policy.
3. Generates one period record per employee and period key, or uses a shared period with employee entries according to the approved schema.
4. Unique constraints prevent duplicate employee-period records.
5. Period is opened and employee is notified.
6. Job summary records created, skipped and failed items.
7. Rerun is idempotent.

## 3. Employee enters and saves timesheet

**Actor:** Employee.

### Main flow
1. Employee opens My Timesheets.
2. API returns periods available to the authenticated employee.
3. Employee selects an open period.
4. UI displays applicable dates, working days, holidays and expected hours.
5. Employee enters daily hours and optional description/project/work category where configured.
6. UI performs immediate usability validation.
7. Employee saves draft.
8. API revalidates period state, employee eligibility, date range, numeric precision and allowed hours.
9. Entries are saved transactionally.
10. Employee can reopen and edit the draft before submission.

### Rules
- Employee identity is derived from the authenticated context and employee mapping.
- Client-supplied employee ID is never trusted without ownership validation.
- Hours use decimal precision, not floating-point arithmetic.
- Only dates within the period are accepted.
- Duplicate daily entries are prevented or merged according to the data model.
- A closed or approved period cannot be edited through the draft endpoint.

## 4. Employee submits timesheet

1. Employee reviews period totals and missing-entry warnings.
2. Employee selects Submit.
3. API validates employee ownership, period status, completeness, daily and period hour limits, required descriptions and submission deadline.
4. API checks no conflicting submission already exists.
5. API changes status to Submitted and creates approval task(s) in one transaction.
6. System records submission timestamp and version.
7. Notification is queued after commit.
8. Timesheet becomes read-only to the employee unless returned or reopened.

## 5. Manager reviews and approves

**Actor:** Assigned Manager or authorized delegate.

### Main flow
1. Manager opens team timesheet queue.
2. API returns only employees and periods within the manager's authorized scope.
3. Manager reviews daily entries, totals, exceptions and employee comments.
4. Manager chooses Approve or Return/Reject according to configured policy.
5. Manager enters comments where required.
6. API verifies task assignment, current status and concurrency version.
7. API records the decision and audit history.
8. On approval, timesheet becomes Approved and read-only.
9. Notification is queued after commit.

### Alternate flows
- Return for correction: status becomes Returned; employee may edit and resubmit.
- Reject: status becomes Rejected; define whether a new submission or reopen is required.
- Manager unavailable: authorized administrator reassigns the task with an audit reason.
- Already processed: reject duplicate decision with a conflict response.

## 6. Reopen and correction

**Actors:** HR Administrator, authorized Manager.

1. Authorized user selects an approved/rejected timesheet and requests reopen.
2. User enters reason and, if required, obtains secondary approval.
3. API verifies permission, period policy and current version.
4. System records reopen event and changes status to Reopened/Returned.
5. Employee corrects entries and resubmits.
6. New approval decision is appended to history; previous approval is retained.
7. Any downstream export/payroll integration is notified of the correction where applicable.

Never overwrite approved history without recording who reopened it, why and what changed.

## 7. Late submission and period closure

1. Scheduled process identifies periods past deadline.
2. System applies configured behavior: reminder, late flag, block submission or HR exception.
3. HR can grant an exception only with appropriate permission and reason.
4. Period closure prevents normal edits/submissions.
5. Any post-close change uses a controlled reopen workflow.
6. Closure run is auditable and idempotent.

## 8. Timesheet state model

Suggested states:
- Open
- Draft
- Submitted
- Returned
- Approved
- Rejected
- Reopened
- Closed

Typical transitions:
- Open -> Draft -> Submitted
- Submitted -> Approved / Returned / Rejected
- Returned -> Draft -> Submitted
- Approved -> Reopened only through controlled authorization
- Open/Approved -> Closed according to period policy

Exact state names and whether Draft is a period or entry status must align with the chosen persistence model.

## 9. Reporting and export

- Employee sees own period totals and history.
- Manager sees team status and exceptions within authorized scope.
- HR sees company-level completion and overdue summaries.
- Export requires a dedicated permission and is audited.
- Reports must respect tenant/company scope and effective employee mappings.
- Define whether approved totals are immutable snapshots or recalculated from approved entries; preserve historical reproducibility.

## 10. Required tests

Cover period boundary dates, leap years, time zones, non-working days, holidays, zero-hour days, maximum hours, decimal precision, duplicate generation, concurrent edits, duplicate submission, manager reassignment, reopen, late submission, cross-company access and export authorization.