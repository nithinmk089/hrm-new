# Platform and Access Workflows

## 1. Tenant and company onboarding

**Actors:** Platform Administrator, onboarding operator.  
**Preconditions:** Platform administrator is authenticated and has tenant-provisioning permission.

### Main flow
1. Administrator opens tenant onboarding.
2. Enters tenant legal/display name, identifier, status and required configuration.
3. System validates required fields and tenant identifier uniqueness.
4. System creates the tenant and its default configuration in a transaction.
5. Administrator creates or associates one or more companies under the tenant, according to the approved tenant/company hierarchy.
6. System creates baseline company settings and required reference configuration.
7. Administrator assigns the initial company administrator.
8. System creates the user's tenant membership and company access assignment.
9. System records audit events and emits an onboarding-completed notification.
10. Administrator reviews the tenant/company summary.

### Alternate and exception flows
- Duplicate tenant identifier: reject with a field-level validation message; do not create partial records.
- Company creation fails: roll back the current transaction; preserve already committed tenant onboarding only if onboarding is explicitly staged.
- No administrator assigned: tenant remains in a controlled pending-activation state and cannot be used for normal HR operations.
- Provisioning retry: use an idempotency key or unique onboarding request identifier to avoid duplicate tenants.

### Acceptance rules
- Tenant identifiers are unique under the agreed normalization rules.
- A company belongs to exactly one tenant in the selected data model.
- Initial administrator membership is explicit and auditable.
- Platform-level access is separate from company-level access.

## 2. User identity and membership provisioning

**Actors:** Identity provider, Platform Administrator, Company Administrator, user.  
**Preconditions:** User identity exists at the identity provider or an approved invitation has been initiated.

### Main flow
1. Administrator searches for an existing global user by the provider's stable subject/issuer identity.
2. If absent, the user is invited or provisioned using the approved identity lifecycle.
3. System creates or links one global `security.Users` record.
4. Administrator selects the tenant/company membership to grant.
5. System validates the target tenant/company and administrator's authority over it.
6. System creates `security.UserTenantMemberships` and any company-scoped assignment required by the canonical schema.
7. Administrator assigns one or more roles.
8. System resolves effective permissions and displays a summary before save.
9. User receives an invitation/activation notification where applicable.
10. All identity and access changes are audited.

### Alternate flows
- Existing global user: link the existing identity; never create a duplicate global user.
- Existing membership: update only the explicitly requested assignment; prevent duplicate active memberships.
- Invalid company/tenant relationship: reject.
- Administrator lacks scope: return forbidden without disclosing unrelated tenant data.
- Invitation expires: require a new invitation; do not silently activate an expired invitation.

## 3. Sign-in and active company context

**Actors:** User, Microsoft Entra ID, HRMS API and Angular application.  
**Preconditions:** User is active and has at least one active membership.

### Main flow
1. User selects Sign in.
2. Angular initiates the configured OIDC authorization flow using the approved SPA security pattern.
3. Identity provider authenticates the user and returns the authorization result.
4. Client obtains the access token according to the configured flow.
5. API validates token signature, issuer, audience, lifetime and required claims.
6. API resolves the global user using the stable issuer/subject mapping.
7. API loads active tenant/company memberships and effective permissions.
8. If exactly one usable context exists, the application may select it automatically; otherwise user selects an authorized context.
9. API validates the selected context against persisted membership.
10. API returns the minimal user profile, context and effective permission data required by the client.
11. Frontend builds navigation and feature visibility from the returned permissions.
12. Sign-in and context selection are logged without recording tokens.

### Alternate flows
- Invalid/expired token: reject with 401 and initiate reauthentication.
- User identity not provisioned: show controlled access-pending experience; do not auto-create privileged access.
- No active membership: deny business access and direct user to administrator/support.
- Multiple memberships: require explicit context selection.
- Membership revoked after sign-in: subsequent API requests must fail context authorization even if the client still displays the old context.

### Security requirements
- Never trust a company or tenant ID supplied by the browser without checking membership.
- Do not use email address as the only immutable identity key.
- Do not put access tokens, refresh tokens or secrets in application logs.
- Frontend guards are not substitutes for API authorization.

## 4. Role and permission administration

**Actors:** Platform Administrator, Company Administrator.  
**Preconditions:** Actor has permission-management access within the relevant scope.

### Main flow
1. Administrator opens role administration.
2. System loads roles and permissions available within the administrator's scope.
3. Administrator creates a role or selects an existing assignable role.
4. Administrator selects permission codes grouped by capability.
5. System validates that the administrator cannot grant permissions beyond their own delegation boundary.
6. Administrator reviews and saves.
7. System records the role definition/version and audit event.
8. Administrator assigns the role to a user membership.
9. System recalculates effective permissions on the next authorization evaluation.

### Alternate flows
- Attempt to grant platform-only permission from company scope: reject.
- Role is in use: require controlled update/deprecation; do not hard-delete referenced roles.
- Last administrator removal: block unless another authorized administrator is active.
- Permission removed during an active session: enforce on subsequent server authorization checks.

## 5. Access change, suspension and offboarding

**Actors:** Company Administrator, Platform Administrator, identity provider.  
**Main flow**
1. Administrator selects the user/membership and reason.
2. System displays impacted company memberships and role assignments.
3. Administrator selects suspend, deactivate, revoke membership or remove a role.
4. System validates scope and protects required administrative continuity.
5. System updates membership/assignment state.
6. System invalidates relevant application sessions or relies on short-lived tokens plus server-side membership checks, as designed.
7. System records the reason and audit event.
8. User is notified where appropriate.

**Rules**
- Disabling one company membership must not unintentionally disable the user's global identity or unrelated memberships.
- Employee termination and identity access revocation are coordinated but remain separate domain actions.
- Preserve audit and historical business records.
- Emergency revocation must have a documented, auditable path.

## 6. Authorization decision on every business request

1. Authenticate the caller.
2. Resolve the global user.
3. Resolve requested tenant/company context.
4. Verify active membership and resource ownership.
5. Evaluate required permission/policy.
6. Execute the use case.
7. Record audit event for sensitive operations.
8. Return only data within the authorized scope.

**Expected outcomes:** 401 for unauthenticated/invalid identity; 403 for authenticated but unauthorized access; 404 may be used for out-of-scope resource lookups where the security policy requires avoiding resource enumeration.