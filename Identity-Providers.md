> Development documentation, ahead of the releases. Newest release: **1.2.0**. See [Versions](Versions) for the documentation of a release.

# Identity providers: the claims contract

Qertum does not learn each identity provider (IdP). It asks for a small **contract** and you configure the IdP to meet it.
This page is the contract, the settings, the recipe for the one provider tested against a real instance (Keycloak), and the
status of every other provider. Step-up (a recent second factor for the most sensitive operations) is the part of the contract
that needs the most IdP work; sign-in alone needs only the first half.

Which providers are covered, and how far:

| Provider | Status |
|---|---|
| Keycloak 26.8.1 | **Tested against a real instance**: protocol tests plus a real Chromium Web reauthentication round trip. CLI device login works, but the tested device flow does not satisfy step-up. Limits and recipe below. |
| mock-oauth2-server | **Tested** as a second, independent OIDC implementation. It emits any claim shape on request and is not an MFA provider; it proves Qertum's reading of the claims, not that a product can produce them. |
| Microsoft Entra ID, Okta, Auth0, Authentik, Zitadel, Authelia, Google Workspace / Cloud Identity | **Not evaluated, untested.** No recipe yet. The checklist under "Any other provider" is what each must satisfy; what a given product can or cannot emit is still to be found out against a real tenant. |

## The contract

An **access token** (JWT) sent to the Qertum API must carry:

| Claim | Needed for | Rule |
|---|---|---|
| `iss` | always | Equals `Identity:Authority` exactly (see [Pitfalls](#known-pitfalls)). |
| `aud` | always | Contains `Identity:Audience` (default `qertum-api`). |
| a name claim | always | `Identity:NameClaimType` (default `preferred_username`). Becomes the acting identity in audit entries and the owner of a request. |
| `sub` | always | Stable per user. Key access is decided on it, so it must not be recycled between people. |
| role values | RBAC | `Identity:RoleClaimType` (default `role`). Repeated claims or a JSON array; a dotted path reaches into a JSON claim (`realm_access.roles`). |
| `scope` | always | `Identity:ScopeClaimType` (default `scope`), repeated or space-delimited. |
| `acr` | step-up only | One of `Identity:StepUp:AcrValues` (default `mfa`, case-sensitive). |
| `auth_time` | step-up only | Unix seconds of the last interactive sign-in, at most `Identity:StepUp:MaxAgeSeconds` (default 300) old and not more than 30 s in the future. A numeric string is accepted. |

Qertum reads nothing else for step-up: no `amr`, no vendor claim. A missing, malformed, stale or future-dated value is refused.

The IdP must also honour **`acr_values` and `max_age` on the authorization request** (and, for `qca`, on the device
authorization request), so the Web UI and the CLI can step a user up when the API asks.

### What Qertum itself needs registered

Two clients and one machine-client shape. The client IDs and scopes below are fixed in Qertum's code; the IdP is configured to
match them.

| Client | Flow | Fixed values |
|---|---|---|
| Web UI | authorization code with PKCE, **public** client (no secret) | client ID `qertum-web`; redirect `<web-url>/signin-oidc`; post-logout `<web-url>/signout-callback-oidc`; scopes `openid profile email roles offline_access qertum-api` |
| CLI `qca` | device authorization grant (RFC 8628), public client | client ID `qca`; scopes `openid profile roles qertum-api offline_access` |
| Automation | client credentials | any client ID; the access token must satisfy the API settings above |

`qertum-api` is the scope the IdP maps to the audience `qertum-api` (or to your `Identity:Audience`). If the IdP does not issue
`roles` or `offline_access` scopes, the clients still ask for them; make sure the request is not rejected for an unknown scope.

### Settings

| Where | Setting | Meaning |
|---|---|---|
| ApiService | `Identity__Authority` | The issuer URL. Must equal `iss`. Required outside Development. |
| ApiService | `Identity__Audience`, `Identity__RequireHttpsMetadata` | Expected `aud`; fetch metadata over HTTPS only (default true). |
| ApiService | `Identity__NameClaimType`, `Identity__RoleClaimType`, `Identity__ScopeClaimType` | Claim names, as in the table above. |
| ApiService | `Identity__StepUp__Enabled`, `__AcrValues`, `__MaxAgeSeconds`, `__AcrClaimType`, `__AuthTimeClaimType` | Step-up; off by default. |
| Web | `IdentityService__Authority` | The issuer URL the browser is sent to. **A separate setting from `Identity__Authority`; set both to the same value.** |
| CLI | `--identity-url` or `QERTUM_IDENTITY_URL` | The issuer URL; `qca` reads the endpoints from its discovery document. |

### How roles become permissions

Qertum has one built-in role name, `admin` (case-insensitive), which bypasses permission checks. Every other role value in the
token is a name an administrator grants permissions to under Roles in the Web UI (`PUT /v1/permissions/{role}`); the same name
must exist in the IdP. A user with no matching role holds no role-based permission. The Web UI re-reads what the API grants
(`GET /v1/me/access`) and does not trust its own cookie claims.

## Verifying a setup

1. `qca doctor --identity-url <issuer>`: the `identity` check probes the IdP. Fix anything that fails before testing step-up.
2. `qca auth login`, then `qca doctor`: the `session` check should pass and the `api` check, which calls the API with your token,
   should too. Sign in to the Web UI and check the menu matches your role.
3. Decode the access token and check `iss`, `aud`, the role claim and (for step-up) `acr` and `auth_time` with the values you
   expect before and after a second-factor sign-in.
4. Turn on `Identity__StepUp__Enabled=true`, open a protected operation (for example a private-key download). With a fresh
   second-factor token it succeeds. With a password-only or old token the Web UI sends you to the IdP once more and returns.
   Over REST the API answers `401` with `WWW-Authenticate: Bearer error="insufficient_user_authentication"`, `acr_values` and
   `max_age`. If the Web UI does not loop and shows the API's explanation instead, the IdP could not satisfy the request:
   the claims are wrong or no second factor is set up for that user.

## Keycloak (tested)

Tested on Keycloak 26.8.1, container digest
`sha256:79c623a22abacf3fe6c00a5fb30f5b7843d717b234033b80995891c06116d244`.
`Qertum.Tests/IdpInterop/KeycloakFixture.cs` builds the realm and level-of-assurance browser flow through the admin API.
The manual Web and CLI checks additionally register the application scopes and device client below. In the admin console:

1. **Realm**: set the attribute `acr.loa.map` to `{"pwd":"1","mfa":"2"}` (Realm settings, General, or `attributes` on the
   realm). Set the same attribute on the client. Level 1 reports `acr: pwd`, level 2 reports `acr: mfa`.
2. **Browser flow**: duplicate the built-in `browser` flow, or create `stepup-browser`:
   - `Cookie`: Alternative.
   - Subflow `stepup-forms`: Alternative, holding two Conditional subflows:
     - `level1`: `Condition - Level of Authentication` (Required) with level `1`, *Store LoA in user session* on, *Max age* `36000`; then `Username Password Form` (Required).
     - `level2`: `Condition - Level of Authentication` (Required) with level `2`, *Store LoA in user session* on, *Max age* `0`; then `OTP Form` (Required).

   Max age `0` on level 2 makes every `acr_values=mfa` request ask for the code again, which is what makes `auth_time` move.
   Set the realm's **Browser flow** binding to it.
3. **Client** `qertum-web`: public, standard flow on, PKCE `S256`, the redirect and post-logout URIs above. Add two mappers:
   - *Audience* (`oidc-audience-mapper`): included custom audience `qertum-api`, add to access token. Without it the access token's `aud` is `account` and every call is `401`.
   - *User Realm Role* (`oidc-usermodel-realm-role-mapper`): token claim name `role`, multivalued, add to access token and ID token. Create a realm role `admin` and assign it. (Or leave the default `realm_access.roles` and set `Identity__RoleClaimType=realm_access.roles`.)
4. **Scopes and users**: create an OpenID Connect client scope named `qertum-api` and assign it to both clients, alongside
   the built-in scopes listed above. Users requesting offline tokens must hold the realm role `offline_access`; the imported
   test users hold both `admin` and `offline_access`. Otherwise the code exchange fails with `Offline tokens not allowed for the user or client`.
5. **Client** `qca`: public, OAuth 2.0 Device Authorization Grant on, the same audience and role mappers, scopes as above. See the device-flow limits below.
6. **Qertum**: `Identity__Authority=https://<host>/realms/<realm>`; `Identity__StepUp__Enabled=true`.

Result: a password-only sign-in gives `acr: pwd`; a request with `acr_values=mfa` forces the OTP page and gives `acr: mfa`;
both carry `auth_time`. Step-up inside an existing SSO session works and moves `auth_time`. `max_age` and `prompt=login`
re-authenticate and refresh it.

### Real browser and CLI evidence

A manual check on 2026-11-09 used the actual Web, ApiService and `qca` processes, an isolated SQLite database and Keycloak
container, and Chromium driven by Playwright. The Web check signed in with a password, selected **Generate new CA** on
`/onboarding`, and submitted a root CA request. The API first returned the RFC 9470 `401`; Web requested `acr_values=mfa`
and `max_age=300`, Keycloak asked for the password and OTP, and Web returned to onboarding. Repeating the operation returned
`201` and displayed **Root CA Awaiting Approval**. This checks the browser callback and replacement session tokens, as well
as the API claim checks. Both the main application and onboarding layouts handle step-up; a refused operation after a recent
return stays on the page instead of starting another reauthentication loop.

The actual CLI device flow was also exercised in Chromium:

```sh
qca auth login --identity-url <keycloak-issuer> --api-url <api-url>
qca permissions set interop-check --permission certificates.view
qca auth login --identity-url <keycloak-issuer> --api-url <api-url> --acr-values mfa --max-age 300
qca permissions set interop-check --permission certificates.view
```

Use a disposable Qertum instance for this check. Plain login succeeded with the expected audience and roles and `acr=pwd`.
The protected command returned `401` and printed the two login flags. Login with those flags succeeded but asked for no OTP,
returned `acr=pwd` again, and the retried command correctly remained `401`. Setting the `qca` client's
`minimum.acr.value=mfa` did not change that outcome. A separate client browser-flow override with required password and OTP
did ask for OTP, but still issued `acr=pwd` and remained refused. This is a provider configuration limitation observed in this
version, not a successful CLI step-up recipe. Device-flow enforcement of `max_age` was not independently established.

Do not assume the CLI flags establish MFA for this Keycloak setup. A device client needs a provider configuration that both
requires the second factor and issues the matching `acr` plus fresh `auth_time`; no such device configuration was verified
here. The Web authorization-code flow above was verified. Qertum continues to enforce both claims for every client.

Keycloak CLI step-up is a documented limitation for 1.0. Use the Web UI for operations requiring step-up with this
configuration; ordinary CLI device login and commands that do not require step-up remain available.

### Machine clients

An automation client (client credentials) has no interactive sign-in and so no `auth_time`; its tokens fail a protected
operation unless the IdP is made to stamp both claims. **Think before doing so**: it turns the check into "holds the client
secret". A leaked secret would then pass step-up.

A static value does not work: a hardcoded `auth_time` goes stale after `MaxAgeSeconds`, and a hardcoded fresh one would be a lie.
The claim has to be computed at issue time, which needs a scripting hook in the IdP (an Auth0 Action, a Keycloak script or
custom mapper provider, an Entra claims-mapping or custom extension). This is untested on every provider. Usually the better
answer is to leave machine clients refused for these operations and have a person do them.

## Any other provider

A provider is usable for sign-in if it can: publish an OIDC discovery document at `<issuer>/.well-known/openid-configuration`
whose `issuer` equals the `iss` of its tokens; issue **JWT** access tokens (opaque tokens cannot be validated locally); put the
audience, a name, roles and scopes in them; and serve a public PKCE client and a device grant.

It is usable for step-up only if it can **also** put `acr` and `auth_time` into the **access token** (not only the ID token),
change `acr` according to the `acr_values` of the request, force re-authentication on `max_age`, and ask for a second factor
when `acr_values` demands it. A provider that cannot is **unsupported for step-up**: leave `Identity__StepUp__Enabled` false and
rely on the provider's own conditional access for the sign-in. Two common stumbling blocks to check first: many providers
emit `auth_time` only in the ID token, and many report the second factor in `amr` (which Qertum ignores) rather than `acr`.

When you work one out, add its section here and state plainly whether it was tested against a real instance.

## Known pitfalls

- **Issuer must match exactly.** `Identity:Authority` is compared with `iss` as a string: scheme, host, port, path and trailing
  slash all count (a trailing `/` in the setting is trimmed, one in the token is not). A mismatch gives `401`; the API log says
  which two strings differ.
- **Host names inside Docker versus outside.** The issuer is whatever the IdP is told it is reachable at. If the browser uses
  `https://idp.example` and the API container reaches it as `http://idp:8080`, tokens still say `https://idp.example`. Set the
  IdP's advertised host (Keycloak: `KC_HOSTNAME`) and make the API able to fetch the discovery document at that address.
- **Two authority settings.** The Web UI reads `IdentityService__Authority`, the API reads `Identity__Authority`. If they differ
  the Web UI signs in at one issuer and the API rejects tokens from it.
- **Clock skew against `auth_time`.** A token whose `auth_time` is more than 30 s ahead of the API's clock is refused as
  future-dated. Keep the API host on NTP.
- **Refresh tokens keep the old `auth_time`.** Refreshing does not re-authenticate; after a refresh a token still carries the
  sign-in time of the original login. Step-up works because the Web UI takes the new tokens from the new authorization
  response, not from a refresh. A client that only refreshes will keep being challenged.
- **One OTP code per window.** TOTP codes are accepted once per 30 s window per credential, so two logins within one window fail
  at the IdP.
- **Keycloak specifics.** It marks its cookies `Secure` even on `http://localhost`, so a scripted client over plain HTTP loses
  the session. OTP credentials can only be created through `partialImport`. The access token carries `aud` only through an
  audience mapper (the default is `account`).
- **Revoked tokens stay valid until they expire.** The API validates locally against the IdP's keys and does not introspect.
  Keep access-token lifetimes short (the built-in provider issues 10-minute tokens, `IdentityService__AccessTokenLifetimeMinutes`);
  this also bounds how long a `step-up` token is usable.
