# Fixer contract

Shared contract between the review orchestrator and `review-fixer` agents.

## Inputs

The orchestrator gives the fixer:

- the approved finding IDs
- the path to `$OUT/findings.json`
- the repository root
- the changed-file list
- the fixer contract path (`references/process/contract-fixer.md`)

Each entry in `findings.json` has this shape:

```json
{
  "id": "CR-001",
  "severity": "important",
  "classification": "defect",
  "location": "path:line",
  "summary": "One sentence.",
  "trigger": "Concrete input, caller, state, or sequence.",
  "evidence": "What proves it.",
  "suggested_fix": "Smallest valid change.",
  "verification": "How to reproduce or confirm.",
  "status": "open"
}
```

The fixer uses only entries whose `id` is in the approved finding IDs.

Allowed finding `status` values: `open`, `confirmed`, `downgraded`, `needs_validation`.

## Output

Return:

```markdown
## Fix report

| ID | Status | Change |
|---|---|---|
| CR-001 | fixed | path:line — one sentence |

## Blocked
- CR-004 — the missing decision or fact.

## Changed paths
- path
```

Allowed statuses: `fixed`, `blocked`, `not-reproduced`.
