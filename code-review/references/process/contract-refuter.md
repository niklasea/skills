# Refuter contract

Shared contract between the review orchestrator and `review-refuter` agents.

## Inputs

The orchestrator gives each refuter:

- one finding
- the repository root
- the relevant file paths
- the diff paths, changed-file list, gate log if present, and base/head scope from the context file supplied by the orchestrator (for post-fix re-review these live under `$OUT/fix`, with the context file at `$OUT/fix/context.json`)
- the review-brief path supplied by the orchestrator
- the refuter contract path (`references/process/contract-refuter.md`)
- the severity reference path (`references/process/severity.md`)

The lane's reasoning beyond the finding itself, other findings, and `assessment.md` are not inputs.

## Output

Return only this JSON object, with no prose and no code fences:

```json
{
  "id": "S0",
  "verdict": "confirmed",
  "severity": "blocker",
  "classification": "defect",
  "reason": "Why the evidence supports or defeats the finding.",
  "evidence": "The caller trace, test, plan delta, guard, or missing fact.",
  "corrected_summary": "Optional corrected wording.",
  "next_check": "What a human should check if unresolved."
}
```

Return the received finding's `id` verbatim; do not renumber or rewrite it.

## Verdicts and classification

| Verdict | Classification | Meaning |
| --- | --- | --- |
| `confirmed` | `defect` | The defect survived the evidence, scope, and intent checks. Keep the severity, corrected if warranted. |
| `downgraded` | `defect` or `not_a_contract` | Real but lower harm, or a best-practice nit. Keep the corrected `severity`, which must be lower than the lane's and one of `blocker`, `important`, or `nit`. |
| `rejected` | `not_a_defect` | The finding is factually false or a false positive (for example, an existing guard, unreachable trigger, or impossible caller). |
| `rejected` | `pre_existing` | The behavior predates the diff, and the diff does not introduce or worsen the exposure. |
| `rejected` | `intentional` | The behavior was explicitly chosen, rejected, or accepted in the review brief, and no requirement or contract is violated. |
| `rejected` | `out_of_scope` | The finding is outside the diff or agreed scope. |
| `rejected` | `not_a_contract` | Generic policy preference or a preference not tied to a contract. |
| `needs_validation` | `insufficient_evidence` | A decisive fact is missing; name it and its owner. |

For every `rejected` verdict, give the reason and cite the brief or diff evidence.
