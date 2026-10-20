# Tenant resource naming

Owner: #12 · Status: **binding** — complete in this issue. Changes require an ADR (ADR 0002).

## Current state

The demo names instances with a generated 4-character label (`pqc-ca-xxxx`) stored in
`CaInstance.Label`, with the endpoint `https://{label}.ca.qertum.net`. The label has no
uniqueness constraint, no value-type enforcement, and no rules for the other surfaces
(container, volume, disk, DNS, Bicep, resource ID, query key) because none of them exist
yet.

## Target framework

The binding contract (from ADR 0002 and design spec §5):

- **Format**: `qtr` + 24 Crockford-base32 lowercase characters (alphabet
  `0123456789abcdefghjkmnpqrstvwxyz`, excludes i, l, o, u); total 27 chars; 120 bits of
  CSPRNG entropy from `System.Security.Cryptography.RandomNumberGenerator`.
- **Validation**: `^qtr[0-9a-hj-km-np-tv-z]{24}$`; example `qtr72eah8rhqnnt71r5n2brac9f`.
- **Value type** (`Qertum.Domain`):

  ```csharp
  public readonly record struct TenantId(string Value)
  {
      public static TenantId New();                  // CSPRNG
      public static TenantId Parse(string value);    // strict; FormatException on invalid
      public static bool TryParse(string? value, out TenantId id);
      public static bool IsValid(string? value);
      public override string ToString() => Value;
  }
  ```

- **Per-surface naming** (`TenantNaming`, pure static functions, unit-tested):

  | Surface | Derivation | Example (id `qtr72eah8rhqnnt71r5n2brac9f`) |
  |---|---|---|
  | Canonical / display label / DNS leftmost label / Bicep parameter name | `id` | `qtr72eah8rhqnnt71r5n2brac9f` |
  | Container name | `qertum-{id}` | `qertum-qtr72eah8rhqnnt71r5n2brac9f` |
  | Data volume | `{id}-data` | `qtr72eah8rhqnnt71r5n2brac9f-data` |
  | Disk label / Azure resource name | `qertum-{id}` | `qertum-qtr72eah8rhqnnt71r5n2brac9f` |
  | Endpoint pattern | `https://{id}.ca.<suffix>` | suffix: fictional `qertum.net` in demo; real pattern pinned by #01, production domain by #07 |

- **Generation**: server-generated only. **Customer input never enters the format** — it
  must never become a shell argument, filesystem path, Docker argument, DNS label, Bicep
  parameter name, resource ID, or query authorization key.

## Stable invariants

- Every name is a pure function of `TenantId` — no customer input, no local state.
- Unique database index on `CaInstance.TenantId`.
- Containers carry label `qertum.tenant-id={id}` (wired in #01 with the runtime adapter).
- A container or label whose tenant ID does not match the owning record is a **typed
  collision error**, never silent reuse.

## Change rule

This contract is binding and complete in #12. Any change to the format, the value type,
any derivation, or an invariant requires a superseding ADR.
