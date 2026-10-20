# Architecture contracts

Index of the binding and forward architecture contracts. Every contract doc uses the
same four-part skeleton — Current state / Target framework / Stable invariants / Change
rule (see the ADR process in `docs/adr/0001-adr-process.md`): the Current state section
records what the code does today, the Target framework is derived strictly from the
owning issue's text (marked *framework*), the Stable invariants must hold regardless of
later design choices, and the Change rule states how the doc evolves — any revision of a
stable invariant requires an ADR.

| Contract | Owner issue | Status |
|---|---|---|
| [tenant-resource-naming.md](tenant-resource-naming.md) | #12 | **binding** (complete in #12) |
| [lifecycle-state-machines.md](lifecycle-state-machines.md) | #12 framework; #01 instance states; #09 retirement | framework |
| [event-schemas.md](event-schemas.md) | #12 envelope; #03 durable delivery | envelope **binding**; catalog framework |
| [saas-authorization.md](saas-authorization.md) | #02 | framework |
| [qertum-single-container-runtime.md](qertum-single-container-runtime.md) | #01 | framework (see verified companion below) |
| [qertum-single-container-contract.md](qertum-single-container-contract.md) | #01 | **verified** (2026-10-14 runtime E2E) + gap list |
| [trust-boundaries.md](trust-boundaries.md) | #12, updated per issue | binding table + invariants |
