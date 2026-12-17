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
      "id": "CR-000",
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
  ],
  "couldnt_verify": [
    {
      "location": "path:line or area",
      "missing": "The fact you could not check.",
      "owner": "Who can check it."
    }
  ]
}
```

Allowed values:

- `severity`: `blocker`, `important`, `nit`
- `confidence`: `high`, `medium`, `low`
- `status`: `open`
