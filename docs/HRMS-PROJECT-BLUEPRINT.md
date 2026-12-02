# HRMS Project Blueprint

**Product:** Human Resource Management System (HRMS)  
**Repository:** `nithinmk089/hrm-new`  
**Document type:** Master product, architecture and delivery blueprint  
**Status:** Baseline for V1 delivery; detailed module specifications and implementation decisions are maintained in their respective documents  
**Last updated:** 2026-12-02

---

## 1. Purpose and document authority

This document defines the product vision, scope, functional capabilities, architecture, engineering standards, security model, data principles, delivery roadmap, quality gates and operational expectations for the HRMS platform.

It is the top-level reference for product owners, architects, developers, QA engineers, DevOps engineers and AI coding agents working in this repository. It does not replace detailed module specifications, database standards, API contracts, security runbooks or phase implementation plans. Those documents should extend this blueprint without silently contradicting it.

### 1.1 Product vision

Build a secure, configurable, multi-company HR management platform that centralizes employee lifecycle administration and day-to-day HR operations. The platform should reduce manual HR work, improve data accuracy, provide traceable approvals and give employees, managers and HR administrators role-appropriate experiences.

### 1.2 Product objectives

1. Maintain a reliable employee and organization master.
2. Digitize leave requests, approvals, balances and provisioning.
3. Capture employee timesheets and support review and approval.
4. Provide configurable company, department, office, designation, holiday, asset and policy masters.
5. Enforce tenant/company data boundaries and least-privilege access.
6. Provide auditable business actions and operational visibility.
7. Establish a maintainable foundation for additional HR capabilities without unnecessary distributed-system complexity.
8. Deliver a responsive web application with an API-first backend and documented contracts.

### 1.3 Product principles

- **Security and privacy by default:** protect employee and company data at every layer.
- **Configuration over hardcoding:** company-specific rules should be configurable where practical.
- **Explicit ownership:** each module owns its domain rules and data changes.
- **Traceability:** important changes, approvals and administrative actions must be attributable.
- **Consistency:** common API, validation, error, logging and UI patterns across modules.
- **Incremental delivery:** ship useful, tested capabilities in coherent phases.
- **Operational simplicity:** prefer a modular monolith until scale, team ownership or deployment needs justify service extraction.

---

## 2. Product scope

### 2.1 V1 scope

The V1 release is centered on the following capabilities.

| Domain | V1 capabilities |
|---|---|
| Identity and access | User identity, authentication integration, tenant membership, roles, permissions, session/token lifecycle as applicable |
| Company and organization | Companies, departments, offices, designations, working week, holidays and organizational mappings |
| Employee management | Employee profiles, employment details, reporting relationships, employee status and company assignment |
| Leave management | Leave types, policies, leave requests, approval workflow, balances, provisioning and holiday-aware calculations |
| Timesheet management | Timesheet periods, daily entries, submission, review, approval and status tracking |
| Asset masters | Asset types and asset master records; assignment/lifecycle workflows may be phased according to the approved backlog |
| Audit and operations | Audit history, application error logging, health checks, diagnostics and administrative traceability |

### 2.2 V1 company master data

Company administration includes:

- Companies and tenant/company settings.
- Departments and department hierarchy where required.
- Offices and office locations.
- Designations and job-title master data.
- Working-week configuration.
- Holiday calendars and applicable company/office mappings.
- Leave types and leave policies.
- Asset types and assets.
- Employee-to-company, employee-to-office, employee-to-department and employee-to-designation mappings.
- User-to-employee mapping and role/permission administration.

### 2.3 Out of scope for initial V1 unless explicitly promoted

The following are future capability areas, not assumptions of the initial V1 release:

- Payroll processing, statutory payroll calculations and payslip generation.
- Recruitment and applicant tracking.
- Performance management and appraisal cycles.
- Learning management and training delivery.
- Travel and expense management.
- Procurement and vendor management.
- Advanced workforce planning and analytics.
- Native mobile applications.

These areas may be added through separately approved phases. The platform should avoid blocking their future integration, but V1 should not implement speculative abstractions for them.

### 2.4 User personas

| Persona | Primary responsibilities |
|---|---|
| Platform administrator | Platform-level configuration, tenant onboarding and operational administration |
| Company administrator | Company settings, organization masters, working week, holidays and access administration |
| HR administrator | Employee records, leave setup, balance provisioning and HR operations |
| Manager | Team visibility, timesheet and leave review, approval and exception handling |
| Employee | View own profile and balances, submit leave requests and timesheets, track request status |
| Auditor / read-only user | Review permitted records and audit trails without modifying business data |
| Support / operations engineer | Diagnose application health and technical failures under controlled access |

Actual permissions must be defined by permission codes and policy rules, not by trusting a UI role name alone.

---

## 3. Functional domain blueprint

### 3.1 Identity, authentication and authorization

**Responsibilities**
- Establish a stable global user identity.
- Associate users with one or more tenant/company memberships.
- Map users to employee records where applicable.
- Resolve effective roles and permissions for the active company context.
- Protect APIs and frontend routes according to authorization policies.

**Core capabilities**
- Sign-in through the selected Microsoft Entra ID OIDC/JWT integration.
- Validate issuer, audience, signature, expiry and relevant claims.
- Resolve tenant membership and company context on the server.
- Support role and permission assignment.
- Support account activation/deactivation and access revocation.
- Record security-sensitive actions.
- Define logout and token/session handling according to the selected identity flow.

**Design rules**
- Never accept a client-supplied TenantId or CompanyId as proof of authorization.
- Resolve the user's permitted context from validated identity and persisted membership.
- A user may have multiple memberships; the active context must be validated on every request.
- Separate global identity from tenant-specific membership.
- Use policy-based authorization and permission checks at API boundaries and in application use cases.
- Do not store plaintext passwords or long-lived secrets in application tables or source control. If local credential authentication is enabled for a specific deployment, use a reviewed password-hashing implementation and secure recovery flow.

### 3.2 Company and organization management

**Responsibilities**
- Maintain company configuration and organizational reference data.
- Define organizational structure and employee mappings.
- Provide reusable master data to employee, leave and timesheet modules.

**Core entities**
- Company
- Department
- Office
- Designation
- WorkingWeek / WorkingDay
- HolidayCalendar / Holiday
- CompanyPolicy
- AssetType
- Asset
- Company-specific configuration and mappings

**Business rules**
- Every company-owned record must be scoped to its owning tenant/company.
- Prevent duplicate active master records according to defined business keys.
- Prefer deactivation/soft retirement over destructive deletion when records are referenced by historical transactions.
- Validate that employee mappings point to active records within the same permitted company.
- Changes to working week and holiday calendars must not silently rewrite already approved historical timesheets or leave transactions.
- Effective dates should be used where a configuration change affects future business calculations.

### 3.3 Employee management

**Responsibilities**
- Maintain employee identity and employment information.
- Connect employees to organization structure and user accounts.
- Provide employee data to leave and timesheet workflows.

**Core capabilities**
- Create, view, update and deactivate employee records.
- Maintain employee code and company-scoped uniqueness.
- Capture joining date, employment status and relevant employment dates.
- Map department, office, designation and reporting manager.
- Link an employee to a login identity when required.
- Support employee search, filtering, paging and detail views.
- Restrict sensitive employee fields based on permissions.

**Business rules**
- Employee records are company-owned and tenant-scoped.
- Employee code uniqueness is enforced within the agreed company boundary.
- Reporting manager must be a valid employee in an allowed organizational context; prevent invalid self-reporting and cycles where hierarchy rules require it.
- Deactivation must not erase historical leave, timesheet or audit records.
- Employee changes must be validated against effective dates and downstream references.
- Do not expose personal or sensitive fields in list endpoints unless required and authorized.

### 3.4 Leave management

**Responsibilities**
- Configure leave categories and rules.
- Calculate and maintain employee leave balances.
- Process leave requests through approval workflows.
- Preserve a complete history of requests, decisions and balance movements.

**Core capabilities**
- Configure leave types and leave policies.
- Configure eligibility, entitlement, carry-forward, accrual, maximum balance and applicable units where supported by approved policy.
- Assign/provision leave balances to employees.
- Submit, edit or cancel requests according to request state and policy.
- Validate available balance and applicable holidays/non-working days.
- Route requests to the configured approver(s).
- Approve, reject or return requests with comments where supported.
- Display employee balance, request history and team approval queue.
- Maintain balance transaction history.

**Business rules**
- Leave calculations must use a single documented calendar/time-zone policy.
- Define whether weekends, company holidays, half-days and partial-day leave count for each leave type.
- Prevent overlapping active leave requests unless policy explicitly allows it.
- Prevent unauthorized approval of one's own request unless an explicit delegated policy permits it.
- Approval and cancellation must be transactional with balance ledger updates.
- Never rely only on a mutable balance number; maintain a traceable balance transaction/ledger or equivalent auditable movement history.
- Approved historical requests must remain explainable even when a policy changes.
- Balance provisioning must validate employee, company, leave type, effective period and configured maximums.
- Enforce configured limits at both UI and API/domain levels.

### 3.5 Timesheet management

**Responsibilities**
- Capture work time against defined periods.
- Support submission, review, approval and correction.
- Provide reliable status and audit history.

**Core capabilities**
- Configure timesheet periods and applicable working days.
- Enter daily hours and optional work descriptions or work classifications.
- Save drafts and submit a timesheet.
- Validate required entries and configured hour limits.
- Route submitted timesheets to the appropriate manager.
- Approve, reject or return timesheets according to workflow.
- View employee and manager timesheet dashboards.
- Track status and changes.

**Business rules**
- Define the authoritative business time zone and date boundaries.
- Store timestamps in UTC; store business-only dates as SQL `date`.
- Validate daily/period totals against configurable rules.
- Approved timesheets must not be silently edited; use a controlled reopen/correction workflow.
- Prevent duplicate submissions for the same employee and period.
- Validate that the employee is active and mapped to the selected company for the relevant period.
- Apply working-week and holiday configuration consistently.

### 3.6 Approval workflow

V1 workflows may be implemented within the owning module, but should follow consistent concepts:

- Request/transaction state.
- Current approver or approval stage.
- Submitter and submission timestamp.
- Decision, decision-maker, timestamp and comments.
- Delegation or reassignment only where explicitly authorized.
- Notification event/outbox record where asynchronous notifications are introduced.
- Complete state-transition history.

A state transition must be validated by the application/domain layer. The frontend must not be the authority for workflow state.

### 3.7 Audit and application error logging

**Audit log requirements**
- Record actor, action, entity type, entity identifier, tenant/company context, timestamp and correlation/request identifier.
- Capture relevant before/after values where appropriate and lawful.
- Record authentication, access administration, employee changes, leave decisions, balance adjustments and timesheet approvals.
- Protect audit records from ordinary business-user modification.
- Avoid logging passwords, access tokens, secrets or unnecessary sensitive personal data.

**Application error logging**
- Capture structured exception details, request/correlation ID, endpoint and safe contextual metadata.
- Return sanitized error details to clients.
- Keep stack traces and internal diagnostics in protected server-side telemetry.
- Define retention, access and deletion policies for operational logs.

---

## 4. Architecture blueprint

### 4.1 Architectural style

Use a **Modular Monolith** organized around business capabilities, applying Clean Architecture and Domain-Driven Design principles where they provide clear value.

This means:
- One primary deployable backend application for V1.
- Explicit module boundaries and module-owned application logic.
- Shared infrastructure only for genuinely cross-cutting concerns.
- No direct dependency from domain logic on database, web framework or cloud SDKs.
- No cross-module writes that bypass the owning module's application/domain rules.
- Clear contracts for interactions between modules.

Microservices, service mesh and a distributed API gateway are not V1 requirements. Revisit service extraction only when there is evidence of independent scaling, deployment, ownership or fault-isolation needs.

### 4.2 Logical architecture

```text
Angular Web Application
        |
        | HTTPS / REST / JSON
        v
ASP.NET Core Web API (.NET 10)
        |
        +-- Authentication & Authorization
        +-- API / Presentation layer
        |
        +-- Application use cases
        |     +-- Identity & Access
        |     +-- Company & Organization
        |     +-- Employee
        |     +-- Leave
        |     +-- Timesheet
        |
        +-- Domain model and business rules
        |
        +-- Infrastructure adapters
              +-- EF Core / SQL Server
              +-- Entra ID integration
              +-- Logging / telemetry
              +-- File and notification adapters (when enabled)
```

### 4.3 Backend layering

**Domain**
- Entities, value objects, domain services, domain events and invariants.
- No EF Core, ASP.NET Core, Azure SDK or UI dependencies.

**Application**
- Use cases, commands/queries, handlers, validators, authorization requirements and interfaces for infrastructure.
- Coordinates transactions and module interactions.
- CQRS may be used to separate command and query responsibilities without requiring separate databases or messaging infrastructure.

**Infrastructure**
- EF Core persistence, repository implementations where justified, external service adapters, identity integration, telemetry and file/notification implementations.
- Owns database-specific concerns and migrations.

**API / Presentation**
- Controllers or minimal endpoint groups, request/response contracts, authentication/authorization policies, API versioning, validation mapping and OpenAPI.
- Must remain thin; business rules belong in domain/application layers.

**Contracts**
- Explicit request/response DTOs and module integration contracts.
- Do not expose EF entities or internal domain objects directly through the API.

### 4.4 Frontend architecture

Use Angular 21+ with a feature-oriented structure.

Recommended organization:

```text
src/frontend/hrms-web/
  src/app/
    core/
      auth/
      guards/
      interceptors/
      layout/
      services/
    shared/
      components/
      directives/
      pipes/
      models/
      validators/
    features/
      dashboard/
      company/
      employees/
      leave/
      timesheets/
      administration/
    app.config.ts
    app.routes.ts
```

Frontend standards:
- Standalone components and modern Angular APIs.
- Feature-level route organization and lazy loading.
- Reactive forms for complex forms and validation.
- Angular Signals for local/reactive UI state where suitable; RxJS for asynchronous streams and orchestration.
- Centralized API clients/services and HTTP interceptors.
- Route guards improve UX but do not replace server authorization.
- Consistent loading, empty, error, validation and confirmation states.
- Accessible labels, keyboard navigation and responsive Bootstrap 5 layouts.
- Do not duplicate business calculations as the source of truth; server-side rules remain authoritative.
- Avoid unbounded dropdown loading; dependent lists must load only after required parent context is selected and validated.

### 4.5 API standards

- REST endpoints under `/api/v1`.
- Use resource-oriented, plural route names.
- Use DTOs and explicit mapping.
- Validate input at API/application boundaries and enforce invariants in domain logic.
- Use consistent pagination, sorting and filtering contracts.
- Use HTTP status codes consistently.
- Use RFC 9457 Problem Details for errors, with stable application error codes and correlation identifiers.
- Publish OpenAPI/Swagger definitions for supported environments.
- Use optimistic concurrency for mutable records where concurrent updates are possible.
- Define idempotency for operations where retries could create duplicate business transactions.
- Avoid leaking internal exception messages, SQL details or stack traces.

Example route conventions:

| Capability | Example |
|---|---|
| Employees | `GET /api/v1/employees` |
| Employee detail | `GET /api/v1/employees/{employeeId}` |
| Create employee | `POST /api/v1/employees` |
| Leave requests | `GET /api/v1/leave-requests` |
| Submit leave | `POST /api/v1/leave-requests` |
| Approve leave | `POST /api/v1/leave-requests/{requestId}/approve` |
| Timesheets | `GET /api/v1/timesheets` |
| Submit timesheet | `POST /api/v1/timesheets/{timesheetId}/submit` |

These are naming examples; final endpoint contracts belong in module API specifications.

---

## 5. Data architecture and database standards

### 5.1 Database platform

- SQL Server 2022 or later as the supported baseline.
- Entity Framework Core for persistence and migrations.
- Explicit schemas to separate security, core, HR and audit concerns.
- Database changes must be versioned and reviewed.
- Production schema changes must be deployed through controlled migration/release processes.

### 5.2 Canonical schema ownership

The current project baseline identifies the following canonical objects and ownership:

| Schema / area | Responsibility |
|---|---|
| `security` | Global users, tenant memberships, roles, permissions and assignments |
| `hrms` | Company-owned HR business data and module records |
| `audit` | Immutable/controlled audit history |
| `core` | Shared platform reference data only where justified |

Canonical identity and authorization tables include:
- `security.Users` — global identity.
- `security.UserTenantMemberships` — user-to-tenant membership.
- `security.Roles` and `security.Permissions` — canonical role and permission definitions.
- `security.UserRoles` / `security.UserRoleAssignments` — role assignment structures as established by the migrations.
- `audit.AuditLogs` — canonical audit record store.
- `hrms.Companies` and HRMS business tables — company-owned data.

Existing legacy duplicate tables must remain explicitly deprecated until a planned migration removes them. New code must not introduce additional competing sources of truth.

### 5.3 Multi-tenant and company isolation

- Treat tenant/company ownership as a mandatory data security boundary.
- Tenant-owned rows must carry the appropriate tenant/company key according to the canonical model.
- Resolve authorized tenant/company context from authenticated identity and membership.
- Apply tenant filters in query and command paths.
- Validate ownership on create, update, delete, lookup and relationship assignment.
- Enforce isolation in service/application logic and, where appropriate, database constraints or row-level security.
- Never trust a browser-supplied tenant/company identifier without server-side membership validation.
- Add cross-tenant negative tests for every relevant module.
- Define how platform administrators access tenant data, with explicit authorization and audit.

### 5.4 Naming and data conventions

- Use plural PascalCase table names.
- Use stable primary keys and explicit foreign keys.
- Use `datetime2` for timestamps and UTC for persisted instants.
- Use SQL `date` for business dates that have no time component.
- Include standard audit columns where applicable: `CreatedAtUtc`, `CreatedBy`, `UpdatedAtUtc`, `UpdatedBy`.
- Use `IsActive` or a documented status model for lifecycle management.
- Use `rowversion` for optimistic concurrency where appropriate.
- Define unique indexes for business keys and filtered uniqueness for active records where appropriate.
- Avoid storing derived values when they can be reliably calculated; where snapshots are required for historical correctness, document why.
- Use decimal precision appropriate to hours, balances and other measured quantities; never use floating-point types for financial or exact business quantities.
- Index tenant/company keys, foreign keys, search fields and common filter combinations based on query plans and workload.
- Keep migrations deterministic and review generated SQL for high-risk changes.

### 5.5 Data lifecycle and integrity

- Prefer deactivation over hard deletion for referenced business masters.
- Use transactions for multi-record business operations such as approval plus balance movement.
- Apply database constraints for uniqueness and referential integrity.
- Define retention, archival and deletion rules for employee personal data and logs.
- Do not store secrets or authentication tokens in ordinary audit fields.
- Seed only deterministic reference data; do not use production-like personal data in development.

---

## 6. Security and privacy blueprint

### 6.1 Authentication

The baseline identity integration is Microsoft Entra ID using OpenID Connect and JWT bearer validation. The exact flow (for example, SPA authorization code with PKCE) must be configured consistently across frontend and API.

Requirements:
- HTTPS everywhere outside local development.
- Validate JWT issuer, audience, signature and lifetime.
- Use secure token handling and avoid browser local storage for sensitive long-lived credentials where a safer supported pattern is available.
- Use secure, HttpOnly, SameSite cookies if a backend-for-frontend/cookie approach is adopted.
- Configure CORS with explicit trusted origins.
- Rotate credentials and secrets; use managed identity/Key Vault where supported.
- Apply account and membership deactivation promptly.

### 6.2 Authorization

- Deny by default.
- Use role and permission-based policies.
- Check both action permission and resource ownership.
- Enforce company/tenant scope in every relevant query and command.
- Treat frontend route guards and hidden buttons as presentation only.
- Audit privileged access changes and sensitive data operations.
- Define a controlled break-glass process for platform support.

### 6.3 Application security controls

- Validate and normalize all external input.
- Use parameterized database access through EF Core or safe SQL parameters.
- Protect against XSS, CSRF where cookie-based authentication is used, SSRF, insecure direct object references and mass assignment.
- Apply rate limits to sensitive endpoints and authentication-related operations.
- Restrict file uploads by type, size and content inspection if uploads are introduced.
- Store secrets outside source control.
- Keep dependencies patched and scan for known vulnerabilities.
- Return generic client errors while preserving protected diagnostics.
- Apply secure headers and appropriate Content Security Policy.
- Review OWASP ASVS / API Security Top 10 risks during security testing.

### 6.4 Privacy

- Collect only data needed for HR operations.
- Restrict sensitive fields by job responsibility.
- Avoid copying personal data into logs, test fixtures or analytics without a lawful purpose.
- Define retention and deletion policies with applicable legal and organizational requirements.
- Encrypt data in transit and use platform-supported encryption at rest.
- Restrict production data access and audit privileged access.

---

## 7. Integration and notification strategy

Potential integrations should be introduced through interfaces/adapters so modules are not coupled to a specific provider.

Candidate integrations:
- Microsoft Entra ID for identity.
- Email provider / Microsoft 365 for notifications.
- Azure Blob Storage for approved document storage.
- Application Insights / Azure Monitor for telemetry.
- Export services for authorized CSV/Excel/PDF reports.

Integration rules:
- Use managed identity where supported.
- External calls require timeouts, cancellation, retries with backoff and clear failure handling.
- Retry only operations that are safe to retry.
- Use an outbox pattern if reliable asynchronous event delivery becomes necessary.
- Do not add a message broker or distributed workflow engine until a real requirement exists.
- Keep secrets in Key Vault or an approved secret manager.
- Record integration correlation IDs and safe operational outcomes.

Notifications are secondary to the authoritative workflow state. A failed email must not reverse a successfully committed leave approval or timesheet decision.

---

## 8. Repository and code organization

The repository is a monorepo. Preserve existing working paths and align new code with the established solution structure.

Recommended high-level layout:

```text
hrm-new/
  docs/
    architecture/
    database/
    api/
    modules/
    security/
    deployment/
    quality/
    roadmap/
    HRMS-PROJECT-BLUEPRINT.md
  src/
    frontend/
      hrms-web/
    backend/
      HRMS.sln
      modules/
        Identity/
        Company/
        Employee/
        Leave/
        Timesheet/
      building-blocks/
      shared/
  tests/
    backend/
      unit/
      integration/
      architecture/
    frontend/
  infrastructure/
    azure/
    docker/
    pipelines/
  scripts/
  AGENTS.md
  README.md
```

This is a logical target structure, not permission to move existing files indiscriminately. Before reorganizing, inspect the current repository and update solution/project references, pipelines and documentation together.

### 8.1 Naming conventions

- C#: PascalCase for types and public members; camelCase for locals and parameters.
- Interfaces: `I` prefix.
- Async methods: `Async` suffix.
- Angular: feature-oriented naming and consistent component/service conventions.
- API DTOs: explicit request/response suffixes where clarity benefits.
- Database: plural PascalCase tables and documented schema ownership.
- Configuration: environment-specific settings supplied through deployment configuration, never committed secrets.

### 8.2 Dependency rules

- Domain depends on no outer layer.
- Application depends on Domain and abstractions.
- Infrastructure implements Application abstractions.
- API composes dependencies and exposes contracts.
- Frontend communicates through APIs, not database or internal backend assemblies.
- Cross-module references must use published contracts or application interfaces.
- Avoid circular module dependencies and shared “god” projects.

---

## 9. Environments and deployment architecture

### 9.1 Environments

| Environment | Purpose |
|---|---|
| Local | Developer workstation and local test dependencies |
| Development | Shared integration and early validation |
| QA / Test | Functional, regression, integration and acceptance testing |
| Staging / UAT | Production-like validation and business sign-off |
| Production | Live business operations |

Environment configuration, secrets, identity registrations, CORS origins and database connection settings must be independently managed.

### 9.2 Azure deployment baseline

A practical V1 Azure topology may include:
- Azure App Service for Angular static hosting or an approved static web hosting service.
- Azure App Service for ASP.NET Core Web API.
- Azure SQL Database / SQL Server according to deployment requirements.
- Azure Key Vault for secrets and certificates.
- Application Insights and Azure Monitor for telemetry and alerting.
- Azure Blob Storage if document storage is approved.
- Azure DevOps or GitHub Actions for CI/CD.

Final service tiers, network topology, region, backup configuration and cost envelope require a deployment decision and non-functional requirements review.

### 9.3 CI/CD pipeline

**Continuous integration**
1. Restore dependencies.
2. Run formatting/lint checks.
3. Build backend solution.
4. Run backend unit tests.
5. Run backend integration tests where configured.
6. Install frontend dependencies.
7. Run Angular lint/build/unit tests.
8. Run dependency/security scans.
9. Publish immutable build artifacts.

**Continuous delivery**
1. Deploy to Development.
2. Apply reviewed database migrations through a controlled step.
3. Run smoke tests.
4. Promote the same artifact to QA/Staging after approval.
5. Execute UAT and release approval.
6. Deploy to Production with rollback strategy.
7. Verify health, telemetry and critical workflows.

Do not run destructive schema changes automatically without review and a recovery plan. Use backward-compatible expand/migrate/contract changes for risky database evolution.

### 9.4 Observability and operations

- Structured logs with correlation IDs.
- Application Insights traces, dependencies, exceptions and request metrics.
- Liveness and readiness health checks.
- Alerts for elevated error rates, latency, failed dependencies and resource saturation.
- Dashboards for API availability and key operational indicators.
- Documented incident response, backup restore and rollback procedures.
- Never include credentials, bearer tokens or unnecessary personal data in telemetry.

---

## 10. Quality engineering and testing strategy

### 10.1 Testing pyramid

**Unit tests**
- Domain invariants, calculations, validators and application use cases.
- Leave entitlement and balance calculations.
- Timesheet period and hour validations.
- Authorization decision logic.

**Integration tests**
- EF Core persistence and migrations against a supported SQL Server test environment.
- API authentication and authorization.
- Tenant/company isolation.
- Transactional workflow updates.
- External adapter behavior using controlled test doubles.

**Frontend tests**
- Component rendering and interactions.
- Reactive form validation.
- Route and permission-driven navigation.
- API loading, success, empty and error states.
- Dependent dropdown behavior and context changes.

**End-to-end tests**
- Employee creation and mapping.
- Leave submission, approval and balance update.
- Timesheet entry, submission and approval.
- Role-based access and cross-company denial.

### 10.2 Mandatory quality gates

A release candidate must:
- Build without errors.
- Pass required unit and integration tests.
- Pass frontend tests and production build.
- Pass authorization and tenant-isolation tests.
- Have reviewed migrations and rollback/recovery notes.
- Have no unresolved critical/high security finding without an approved exception.
- Have API documentation updated.
- Have operational telemetry and health checks enabled.
- Have acceptance criteria signed off by the product owner.

### 10.3 Definition of done

A feature is complete only when:
1. Business rules and acceptance criteria are documented.
2. API contracts and authorization are implemented.
3. UI handles validation, loading, empty and error states.
4. Tenant/company isolation is enforced server-side.
5. Audit behavior is implemented where required.
6. Unit/integration/frontend tests pass.
7. Accessibility and responsive behavior are reviewed.
8. Logs and diagnostics are safe and useful.
9. Documentation and migration notes are updated.
10. Code review and CI checks are complete.

---

## 11. Delivery roadmap

The roadmap below preserves the established Phase 00–10 program. Exact sprint dates and estimates must be planned from the current backlog and team capacity.

| Phase | Workstream | Key outcomes |
|---|---|---|
| 00 | Foundation | Repository standards, solution structure, environment configuration, CI baseline, shared conventions |
| 01 | Identity and access foundation | Canonical users, memberships, roles, permissions, authentication integration and authorization policies |
| 02 | Company and organization masters | Company, departments, offices, designations and organizational configuration |
| 03 | Employee management | Employee lifecycle, employee search/details, organization mapping and user-employee association |
| 04 | Leave management foundation | Leave types, policies, request lifecycle, approvals and validations |
| 05 | Leave balance and provisioning | Balance assignment/provisioning, ledger movements, balance views and reconciliation |
| 06 | Timesheet management V1 | Period setup, entries, submission, manager review and approval |
| 07 | Performance management | Goals, review cycles, feedback and appraisal workflows |
| 08 | Learning management | Course catalogue, enrollment, learning progress and completion |
| 09 | Travel management | Travel request, approval, itinerary and expense-related extensions as approved |
| 10 | Procurement and vendor management | Vendor records, procurement requests, approvals and integration boundaries |

Phases 07–10 are roadmap extensions and should not delay the agreed V1 release unless product leadership changes scope.

### 11.1 Phase exit criteria

Each phase must have:
- Approved scope and acceptance criteria.
- Data model and migration review.
- API and UI contracts.
- Authorization matrix.
- Automated tests.
- Documentation updates.
- Demo and stakeholder acceptance.
- Deployment and rollback notes.

### 11.2 Release strategy

Deliver in vertical slices: a user-visible workflow should include data model, API, UI, authorization, tests and telemetry. Avoid completing all database work for every module before validating any end-to-end business flow.

---

## 12. Non-functional requirements

The product team must baseline measurable targets before production. The following are design requirements; numerical service-level objectives must be agreed and recorded separately.

| Area | Requirement |
|---|---|
| Availability | Health monitoring, recoverable deployment and documented incident response |
| Performance | Indexed queries, server-side paging, bounded payloads and measured response-time targets |
| Scalability | Stateless API instances where practical; scale-out without breaking module boundaries |
| Security | Least privilege, secure identity, tenant isolation, secret management and security testing |
| Reliability | Transactional business updates, safe retries and idempotent operations where needed |
| Maintainability | Layered architecture, module ownership, automated tests and code standards |
| Accessibility | Keyboard support, semantic labels, focus handling and adequate contrast |
| Compatibility | Supported modern browsers and responsive layouts |
| Auditability | Traceable sensitive actions and approval/balance changes |
| Recoverability | Backups, restore validation, deployment rollback and recovery objectives |

Before production, define:
- Availability target and support hours.
- API latency/error-rate objectives.
- Expected concurrent users and peak request volume.
- Database growth and retention assumptions.
- RPO and RTO.
- Data residency and regulatory requirements.
- Browser/device support matrix.

---

## 13. Product governance and change control

- Product scope changes require an impact assessment across UX, API, data, security, testing and delivery.
- Architecture Decision Records (ADRs) should document decisions with meaningful long-term consequences.
- Module owners are responsible for domain invariants and module documentation.
- Database schema changes require migration review and data compatibility analysis.
- Permission changes require security review and tests.
- Breaking API changes require versioning or a migration plan.
- Deprecations must include usage analysis, a replacement path and a removal milestone.
- AI coding agents must read repository instructions and relevant module documents before modifying code.

### 13.1 Recommended ADR topics

1. Modular monolith and module boundary strategy.
2. Entra ID authentication flow and token handling.
3. Tenant/company context resolution.
4. EF Core migration and database ownership strategy.
5. CQRS conventions and when not to use it.
6. Audit event model and retention.
7. Leave balance ledger and recalculation strategy.
8. Timesheet period, time-zone and correction rules.
9. Notification delivery and outbox adoption criteria.
10. Azure hosting topology and environment promotion.

---

## 14. Key risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Tenant/company data leakage | Critical privacy and trust failure | Central context resolution, scoped queries, negative integration tests and security review |
| Unclear leave calculation rules | Incorrect balances and disputes | Written policy matrix, deterministic calculation tests and ledger history |
| Working-week/holiday changes affect history | Incorrect historical results | Effective dating and immutable approved transaction snapshots |
| Cross-module coupling | Slow delivery and regression risk | Module ownership, contracts and architecture tests |
| Overengineering with microservices | Higher operational cost and complexity | Retain modular monolith until justified by evidence |
| Weak authorization checks | Unauthorized data access | Deny-by-default policies and resource-level authorization |
| Uncontrolled schema changes | Production outages/data loss | Reviewed migrations, backup, staged deployment and rollback plans |
| Poor observability | Slow incident resolution | Correlation IDs, structured telemetry, dashboards and alerts |
| Sensitive data in logs | Privacy/security exposure | Redaction, access controls and logging review |
| Scope expansion | Delayed V1 | Phase gates and explicit change control |

---

## 15. Key product decisions and open decisions

### 15.1 Confirmed baseline decisions

- Angular 21+ and Bootstrap 5 for the web client.
- ASP.NET Core Web API on .NET 10.
- SQL Server with EF Core.
- Modular monolith using Clean Architecture and DDD principles.
- REST API under `/api/v1`.
- CQRS as a pragmatic application pattern, not a requirement for separate services.
- Entra ID OIDC/JWT as the identity integration baseline.
- Tenant/company isolation enforced server-side.
- RFC 9457 Problem Details for API errors.
- Audit logging for sensitive business and administrative actions.
- Azure as the deployment baseline.
- Monorepo structure.
- No V1 microservices requirement.

### 15.2 Decisions to finalize before production

- Exact tenant-versus-company hierarchy and whether a tenant may contain multiple companies.
- Final identity flow and whether any local authentication is required.
- Approval routing, delegation and escalation rules.
- Leave accrual, carry-forward, encashment and negative-balance policy.
- Timesheet period, cutoff, overtime and correction policy.
- Employee document storage and retention requirements.
- Notification provider and delivery guarantees.
- Production Azure topology, region, network and cost envelope.
- RPO/RTO, availability and performance targets.
- Applicable privacy, employment and data-retention obligations.

Open decisions must be resolved in the relevant module specification or ADR before dependent production behavior is implemented.

---

## 16. Initial implementation checklist

### Platform foundation
- [ ] Confirm repository instructions and solution structure.
- [ ] Confirm environment configuration and secret handling.
- [ ] Establish build, lint, test and security scan pipelines.
- [ ] Establish API conventions, Problem Details and correlation IDs.
- [ ] Establish EF Core migration and database deployment policy.

### Identity and security
- [ ] Validate canonical identity and membership schema.
- [ ] Implement Entra ID token validation and user context resolution.
- [ ] Implement role/permission policy evaluation.
- [ ] Enforce tenant/company resource scoping.
- [ ] Add cross-tenant and cross-company denial tests.
- [ ] Audit privileged access changes.

### Company and employee
- [ ] Complete company and organization masters.
- [ ] Complete working-week and holiday configuration.
- [ ] Complete employee CRUD and employee code rules.
- [ ] Complete employee-to-user and organization mappings.
- [ ] Verify dependent dropdowns require valid parent context.

### Leave and timesheet
- [ ] Document leave calculation policy matrix.
- [ ] Implement leave request state transitions and approval.
- [ ] Implement balance ledger/provisioning and reconciliation.
- [ ] Document timesheet periods and validation rules.
- [ ] Implement timesheet submission, approval and controlled correction.

### Release readiness
- [ ] Complete unit, integration, frontend and end-to-end tests.
- [ ] Complete security and privacy review.
- [ ] Validate backups and restore procedure.
- [ ] Validate deployment and rollback procedure.
- [ ] Confirm dashboards, alerts and support runbooks.
- [ ] Obtain business acceptance.

---

## 17. Glossary

| Term | Meaning |
|---|---|
| Tenant | Top-level security and data-isolation boundary |
| Company | Business entity operating within the tenant model |
| Membership | Association granting a user access to a tenant/company context |
| RBAC | Role-based access control |
| Permission | Specific action or capability granted to a principal |
| CQRS | Separation of command and query responsibilities |
| DDD | Domain-Driven Design |
| Modular monolith | Single deployable application with explicit internal module boundaries |
| ADR | Architecture Decision Record |
| RPO | Recovery Point Objective |
| RTO | Recovery Time Objective |
| Problem Details | Standardized HTTP API error representation (RFC 9457) |

---

## 18. Document maintenance

This blueprint is a living baseline. Update it when an approved product or architecture decision changes. Keep detailed implementation guidance in the relevant documents under `docs/`, and link those documents from the repository README or documentation index.

**Change history**
- 2026-12-02 — Initial consolidated HRMS master project blueprint.
