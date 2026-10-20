# Lifecycle state machines

Owner: #12 (framework) · instance states #01 · retirement path #09.

## Current state

Exact, documented for reference:

- `Subscription`: Active | Canceled
- `Invoice`: Paid | PartiallyRefunded | Refunded
- `CancellationRequest`: Pending | Approved | Denied
- `CaInstance`: Pending | Provisioning | Active | Terminated, with time-based promotion
  at 3s/10s (simulated mode only; removed for real resources)

## Target framework

**`CaInstance` state machine** (full state set ships in #12 as the enum; `Failed`,
`Retiring`, `Retained` are reserved — no simulated-mode transition reaches them):

```
Pending ──▶ Provisioning ──▶ Active        (Active only after verified readiness)
   │             │
   └─────────────┴──▶ Failed ──▶ Provisioning   (retry; visible, never silent)
Active ──▶ Retiring ──▶ Retained ──▶ Deleted     (retirement path, #09)
Active ──▶ Deleted                        (SIMULATED-MODE SHORTCUT only, documented;
                                           real paths: verified promotion + Failed
                                           in #01, retirement path in #09)
```

- Terminal state: `Deleted` — no resurrection except documented reconciliation.
- **Subscription**: Active | Canceled today; reserved extension point for #04's
  payment-failure states (past_due / grace / suspension — decided in #04).
- **Payment operations** (#04, framework from its text): pending / succeeded / failed /
  reconciled, each with an idempotency key.
- **CancellationRequest**: unchanged. Invariant preserved from the demo: an Approved
  request implies the refund was issued in one transaction.

## Stable invariants

- Elapsed time alone never promotes a real resource to Active.
- Transitions happen only through guarded domain functions.
- Termination targets only the resource owned by the subscription.
- Failed operations stay visible and retryable, never falsely reported complete.
- Terminal states do not resurrect except by documented reconciliation.

## Change rule

#01 implements instance states + reconciliation; #09 implements the retirement path.
Any change to a stable invariant requires an ADR.
