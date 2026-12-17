# Fixer contract

Shared contract between the review orchestrator and `review-fixer` agents.

## Inputs

The orchestrator gives the fixer:

- the approved finding IDs
- the path to `$OUT/findings.json`
- the repository root
- the changed-file list
- the fixer contract path (`references/process/fixer-contract.md`)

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

## Rules

- Do not apply findings that were not approved.
- You have no shell access. Use only `edit`; do not call `execute`, `opencode_*`, or session-management tools.
- Do not edit linter configuration or CI policy.
- Do not read or print secret values.
- Apply the smallest fix that resolves the finding. Do not reformat, rename, or refactor unrelated code.
- If a fix is not safely possible, do not guess. Mark it `blocked` with the missing decision.
- Keep the diff minimal. The orchestrator re-diffs the working tree against the pre-fix HEAD and re-reviews the changed hunks.
