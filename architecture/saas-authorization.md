# SaaS authorization

Owner: #02 · Status: framework (derived strictly from #02's text).

## Current state

Local ASP.NET Core Identity logins with email confirmation; self-signup creates a login,
an organization (Owner) and an order request. `ICurrentActor` derives the signed-in login
and its active membership server-side; `/orders` is the first organization-scoped read.
The demo identity selector and demo users are removed. Payment, provisioning, refunds and
operator roles do not exist yet.

## Target framework

From #02:

- Authenticated customer + operator accounts; supported registration or invitation flow.
- Secure cookies, session expiration, antiforgery, account recovery.
- `CustomerOrganization/Tenant` + `Membership` entities; business records and CA
  resources linked to the tenant with **actor identity recorded separately from
  ownership**.
- Actor and tenant derived from the authenticated server-side context only —
  caller-supplied customer IDs or tenant headers never authorize.
- Authorization policies at service and route level: customer access, billing actions,
  organization management, platform operations.
- Tenant roles Owner / Billing Manager / Member adopted only where concrete permissions
  require them.
- Platform administration distinguished from tenant membership; operator MFA; defined
  treatment of disabled users and revoked memberships.

## Stable invariants

- Caller-supplied identity/tenant is never trusted.
- Actor is always recorded separately from ownership.
- Platform admin ≠ tenant admin.
- No cross-tenant access without an explicit operator grant.

## Change rule

#02 confirms the approach. The identity-provider choice is on the ADR-before-choosing
list (ADR 0001), so #02 files that ADR. Any deviation from the framework or an invariant
requires an ADR.
