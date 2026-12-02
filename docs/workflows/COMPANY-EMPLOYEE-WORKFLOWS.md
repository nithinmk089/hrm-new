# Company and Employee Workflows

## 1. Company setup and activation

**Actors:** Platform Administrator, Company Administrator.  
**Preconditions:** Tenant exists and actor has company-management permission.

### Main flow
1. Administrator creates a company under the authorized tenant.
2. Enters legal/display name, company code, contact details, time zone, locale and status.
3. System validates tenant ownership and company-code uniqueness within the agreed boundary.
4. System creates the company and default configuration.
5. Administrator configures working week, holiday calendar and required organization masters.
6. Administrator assigns company administrators and HR users.
7. Company is activated after mandatory configuration checks pass.

### Exceptions
- Duplicate code: reject.
- Missing mandatory configuration: company remains Draft/SetupPending.
- Deactivation: block new operational transactions where required, but retain historical records and audit data.

## 2. Organization master maintenance

**Actors:** Company Administrator, HR Administrator.

### Department workflow
1. User opens Departments and selects Add.
2. Enters department code, name, optional parent department, effective dates and status.
3. API verifies permission, company scope, uniqueness and valid parent.
4. API prevents invalid hierarchy cycles.
5. Record is saved and audited.
6. Department becomes available for employee mapping according to its effective status.

### Office workflow
1. User creates an office with code, name, address, time zone and status.
2. API validates uniqueness and company ownership.
3. Office is saved and audited.
4. Office can be assigned to employees only when active and effective.

### Designation workflow
1. User creates designation code/name and optional grade/category.
2. API validates company scope and uniqueness.
3. Designation is saved and audited.
4. Historical employee records retain their prior designation association when a designation is retired.

### Common master rules
- Referenced masters should be deactivated rather than deleted.
- Do not allow assignment to inactive or out-of-effective-date masters.
- Company scope must be checked for both the master and the target employee.
- Search/list endpoints must be paged and filtered server-side.

## 3. Working-week configuration

**Actors:** Company Administrator, HR Administrator.

### Main flow
1. Administrator selects the company and, where supported, office or employee group.
2. Configures working days, non-working days and expected daily hours.
3. Sets effective-from date and optional end date.
4. System validates at least one valid working day and valid hour ranges.
5. System checks overlapping effective configurations.
6. Administrator reviews impact and saves.
7. Configuration is used for future leave and timesheet calculations.

### Change control
- Changes apply from the configured effective date.
- Existing approved leave and timesheet records must not be recalculated silently.
- If historical recalculation is required, use a controlled correction process with audit.

## 4. Holiday calendar management

**Actors:** Company Administrator, HR Administrator.

### Main flow
1. Administrator selects a company holiday calendar and applicable scope.
2. Adds holiday name, date, category and optional applicability.
3. System validates date, duplicate holiday and scope.
4. Administrator publishes the calendar.
5. Employees and managers can view applicable holidays.
6. Leave and timesheet calculations consume the applicable calendar version.

### Alternate flows
- Duplicate holiday: warn or reject according to policy.
- Holiday correction after requests exist: preserve the original calculation snapshot and run a controlled impact assessment.
- Office-specific holiday: only employees in the applicable office/group receive the holiday.

## 5. Employee onboarding

**Actors:** HR Administrator, Company Administrator, employee, identity provider.  
**Preconditions:** Company and required organization masters are active.

### Main flow
1. HR opens Employees and chooses Add Employee.
2. Enters mandatory personal and employment details.
3. Selects company, employee code, joining date, department, office and designation.
4. Selects reporting manager where applicable.
5. API validates company scope, required fields, employee-code uniqueness and effective dates.
6. API validates each selected master belongs to the same authorized company.
7. API validates reporting-manager eligibility and prevents self-reporting/cycles.
8. Employee record is created in Pending/Preboarding or Active state according to configured onboarding policy.
9. HR optionally links an existing global user or initiates an invitation.
10. User membership and employee mapping are created through the access workflow.
11. HR assigns applicable leave setup and timesheet eligibility.
12. System records audit events and sends onboarding notification.

### Alternate flows
- Duplicate employee code: reject without partial employee creation.
- Manager not valid for company/date: reject.
- No login required: employee record may exist without a user account.
- Existing user: link identity; do not duplicate it.
- Invitation fails: employee record remains; access invitation can be retried idempotently.

## 6. Employee update and transfer

**Actors:** HR Administrator, Company Administrator.

### Main flow
1. HR opens employee details.
2. Selects Edit or Change Employment Details.
3. Updates permitted fields or initiates a dated transfer.
4. API checks permissions, employee ownership and concurrency version.
5. API validates organization mappings and effective dates.
6. System stores the new values or an effective-dated employment change.
7. System records before/after audit information for sensitive fields.
8. Relevant downstream modules use the new values from the correct effective date.

### Transfer considerations
- Define whether transfer is within a company, between companies in one tenant, or between tenants.
- Cross-company transfer must validate both source and destination authority.
- Historical leave/timesheet ownership must remain intact.
- Define how balances, open requests, manager approvals and user memberships are handled before enabling cross-company transfer.
- Never change a historical transaction's company context by simply overwriting the employee's current company.

## 7. Employee deactivation and termination

**Actors:** HR Administrator, Company Administrator.

### Main flow
1. HR initiates deactivation/termination with reason and effective date.
2. System displays outstanding leave requests, timesheets, assets and approvals.
3. HR resolves or explicitly records handling for outstanding items.
4. System validates effective date and required approvals.
5. Employee status is changed.
6. Access membership is suspended/revoked through the access workflow.
7. Future operational transactions are blocked after the effective date.
8. Historical records remain available to authorized users.
9. Audit and notification events are recorded.

### Exceptions
- Outstanding approval tasks: reassign to an authorized manager or HR queue before closure.
- Active leave spanning termination date: apply approved policy and record adjustment.
- Employee is a manager: require reassignment of direct reports and approval queues.
- Termination reversal: use a controlled reactivation workflow, not direct database edits.

## 8. Employee search and profile access

- Employee list is filtered by authorized company and permitted organization scope.
- Sensitive profile fields are returned only when the caller has the relevant permission.
- Search is paginated and server-side.
- Opening an employee detail revalidates resource access.
- Export requires a separate permission and is audited.
- The UI must not preload employee choices before a required company context is selected.
- When company context changes, dependent employee/department/office/designation options must be cleared and reloaded.

## 9. Key employee state model

Suggested states: Draft, Preboarding, Active, OnLeave (optional derived state), Suspended, Terminated, Inactive.

Do not treat every display label as a persisted state. Define allowed transitions explicitly:
- Draft -> Preboarding or Active
- Preboarding -> Active or Cancelled
- Active -> Suspended or Terminated
- Suspended -> Active or Terminated
- Terminated -> Reactivated only through an authorized rehire/reactivation workflow

Final status names and transition policy must be approved by HR.