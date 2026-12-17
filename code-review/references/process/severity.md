# Severity

## Severity

Grade by harm, not by category.

| Severity | Meaning | Examples |
| --- | --- | --- |
| `blocker` | Would hurt in production, lose data, expose a secret, break availability, or violate a hard contract | Open ingress to a sensitive service; destructive replacement of a stateful resource; auth bypass; unsound `unsafe`; public API break |
| `important` | Real risk or contract violation that should be fixed, but not an immediate incident | Missing timeout; non-idempotent task that usually converges; weak test that would miss a regression; unbounded growth |
| `nit` | Optional improvement, or a real but low-impact issue | Naming, duplication, missing comment, theoretical edge case with negligible probability |

Style, formatting, import order, and lint violations are **not** review findings unless they violate an explicit repository rule that CI does not enforce. If CI enforces it, do not report it.

Pre-existing unchanged behavior, out-of-scope behavior, and intentional policy preferences:

- Generic policy preferences or intentional simplification are a `nit` or rejected.
- A concrete contract, security, or correctness violation remains a finding even when documentation or a review brief records an intent or trade-off.
- Pre-existing unchanged behavior or out-of-scope violations are rejected or downgraded unless the diff newly introduces or worsens the exposure.
- A downgraded severity must be one of `blocker`, `important`, or `nit`.

## Confidence

- `high`: proven by a caller trace, test, plan delta, or documented contract.
- `medium`: strong static evidence, but one assumption remains.
- `low`: plausible, not proven. Low confidence cannot be a blocker.

## Report shape

- **Blocking:** blocker findings; low-confidence findings cannot be blockers.
- **Important:** important findings, including any finding whose corrected severity is important, such as a downgraded blocker.
- **Nits:** optional items, capped to the highest-value few.

Every item needs an ID, lane, location, evidence, `confidence`, `status`, and a suggested fix or verification. Findings with `status: needs_validation` stay in their severity section with the missing fact named.

High-confidence security findings are highlighted regardless of severity or status—for example, with a **Security:** prefix or a visible security callout—so they are never buried.
