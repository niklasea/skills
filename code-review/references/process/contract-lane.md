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

Use a category-prefixed placeholder ID `<prefix>0` (for example `S0`). The prefix comes from the finding's primary bug category, not the reporting lane:

- `S` — security: exposure, credentials, secrets, injection, authorization, supply-chain integrity; container image hardening (e.g. image provenance, root user, leaked build secrets) belongs here
- `C` — correctness: wrong behavior, logic errors, undefined behavior/soundness
- `O` — operability: rollback, blast radius, partial runs, deployment safety, infrastructure cost/drift, and runtime operational behavior such as signal handling and health checks (including container-hardening findings that are really operability issues)
- `A` — API: public contract and compatibility changes
- `T` — tests: missing, wrong, or brittle tests
- `P` — performance: runtime performance (latency, allocations, locking, hot paths)

Test-quality findings (missing, wrong, or brittle tests) use `T` even when the underlying defect is a correctness issue. Placeholder IDs are not global and collide across lanes. The orchestrator assigns final numbered IDs at synthesis.
