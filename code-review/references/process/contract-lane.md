# Lane contract

Shared contract between the review orchestrator and `review-lane` agents.

## Inputs

The orchestrator gives each lane:

- the repository root and `$OUT`
- the diff paths, changed-file list, and gate log path supplied by the orchestrator (for post-fix re-review these live under `$OUT/fix`)
- the lane name/section and language reference path
- the lane contract path (`references/process/contract-lane.md`)
- the severity reference path (`references/process/severity.md`)

## Output

Return only this JSON object, with no prose and no code fences:

```json
{
  "lane": "terraform-security",
  "findings": [
    {
      "id": "S0",
      "lane": "terraform-security",
      "severity": "blocker",
      "confidence": "high",
      "location": "path:line",
      "summary": "One sentence.",
      "trigger": "Concrete input, caller, state, or sequence.",
      "evidence": "What proves it.",
      "suggested_fix": "Smallest valid change.",
      "verification": "How to reproduce or confirm.",
      "status": "open"
    }
  ]
}
```

Allowed values:

- `severity`: `blocker`, `important`, `nit`
- `confidence`: `high`, `medium`, `low`
- `status`: `open`, `needs_validation`

## Finding IDs

Use a category-prefixed placeholder ID `<prefix>0` (for example `S0` or `C0`). The prefix comes from the finding's primary bug category, not the lane that reported it:

- `S` — security: terraform-security, ansible-security, csharp-security, actions-supply-chain, container-hardening, generic-security
- `C` — correctness: terraform-correctness, ansible-correctness, csharp-correctness, rust-soundness, generic-correctness
- `O` — operability: terraform-operability, ansible-operability
- `A` — API: csharp-api, rust-api
- `T` — tests: csharp-tests, rust-tests, plus test-quality findings (missing, wrong, or brittle tests) even when found by generic-correctness
- `P` — performance: csharp-performance, rust-performance

Placeholder IDs are not global and collide across lanes. The orchestrator assigns final numbered IDs at synthesis.
