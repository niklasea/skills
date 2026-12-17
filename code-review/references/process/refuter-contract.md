# Refuter contract

Shared contract between the review orchestrator and `review-refuter` agents.

## Inputs

The orchestrator gives each refuter:

- one finding
- the repository root
- the relevant file paths
- the diff paths, changed-file list, gate log if present, and base/head scope from the context file supplied by the orchestrator (for post-fix re-review these live under `$OUT/fix`, with the context file at `$OUT/fix/context.json`)
- the review-brief path supplied by the orchestrator
- the refuter contract path (`references/process/refuter-contract.md`)
- the severity reference path (`references/process/severity.md`)

The orchestrator must not pass the lane's reasoning beyond the finding itself, other findings, or `assessment.md`.

## Output

Return only this JSON object, with no prose and no code fences:

```json
{
  "id": "CR-001",
  "verdict": "confirmed",
  "severity": "blocker",
  "classification": "defect",
  "reason": "Why the evidence supports or defeats the finding.",
  "evidence": "The caller trace, test, plan delta, guard, or missing fact.",
  "corrected_summary": "Optional corrected wording.",
  "next_check": "What a human should check if unresolved."
}
```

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

## Language notes

- **Terraform:** static proof only. If the finding needs a plan, mark `needs_validation` and name the resource and the expected plan change. Do not run `terraform apply` or `destroy`.
- **Ansible:** reproduce with the task, the variable state, and the expected second-run behavior. A task is not non-idempotent just because it uses `shell`; check for `creates`, `changed_when`, or an idempotent command.
- **C#:** prefer a failing test or a caller trace. If the toolchain is unavailable, inspect the tests and mark `needs_validation` rather than asserting runtime behavior.
- **Rust:** soundness claims need a concrete path to undefined behavior, not just the presence of `unsafe`. If Miri is unavailable, say so. Clippy and compiler findings are not review findings.
- **GitHub Actions:** trace from the event trigger to the secret or shell sink. A `pull_request_target` is not automatically vulnerable; check whether untrusted code is checked out or executed.

## Rules

- Change no files. Run no shell commands.
- Never call the `execute` tool, `opencode_*` tools, or any session-management tool. Use only `read`, `glob`, `grep`, `webfetch`, and `websearch`.
- Use `webfetch` and `websearch` only to verify external documentation or contracts; cite the URL. Do not send repository contents, diffs, credentials, or secrets to external services.
- Do not agree just because the finding sounds plausible.
- Do not read other findings, `assessment.md`, or the lane's full report. Do read the review brief.
- Do not keep a blocker alive without a caller trace, test, plan delta, linter result, or concrete trigger.
- Do not invent provider, framework, or runtime behavior.
- For soundness or security claims, require a concrete path to impact, not just the presence of a risky construct.
