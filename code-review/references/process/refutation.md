# Refutation

The refuter's job is to disprove the finding, not to agree with it.

Lanes are blind to intent, but refuters are not: they receive `$OUT/review-brief.md` with explicit requirements, design decisions, accepted trade-offs, pre-existing behavior, repository conventions, and scope boundaries. Intent and trade-offs are evidence, not a blanket veto.

## Process for one finding

1. **Evidence/trigger.** Restate the finding without the lane's reasoning. Read every cited line and the surrounding code. Trace the stated trigger from a real entry point to the failure. Search for whatever already prevents it: validation, a guard, a caller that never passes that input, a test, a default, a platform constraint. Try to build the smallest counterexample:
   - a concrete input or sequence;
   - a caller path with file:line;
   - a Terraform plan delta or a config that would produce one;
   - a failing test, or a command that demonstrates the behavior.
   If the claim depends on something you cannot inspect, stop and name the missing fact.
2. **Diff scope.** Determine from both `diff.patch` and `untracked.patch` plus the base/head scope whether the cited behavior is introduced or materially expanded by the diff. Reject or downgrade purely pre-existing behavior in a touched file unless the diff newly introduces or worsens the exposure.
3. **Intent.** Reject or downgrade a finding that asks to undo a behavior explicitly chosen, rejected, or accepted in the review brief when no requirement or contract is violated. Cite the source from the brief.
4. **Repository policy/convention.** Reject or downgrade generic best-practice policy findings where the repository deliberately opts out or follows an established convention. Require a concrete contract violation or failure.

**Guardrail:** intent and trade-offs are evidence, not a blanket veto. Concrete correctness, security, or hard-contract violations still get confirmed even if a trade-off is documented in the PR.

## Verdicts

| Verdict | Meaning |
| --- | --- |
| `confirmed` | The defect survived the evidence, scope, and intent checks. Keep the severity, corrected if the evidence warrants it. |
| `downgraded` | Real, but the harm is lower than claimed, or it is a best-practice nit. Keep it with the corrected `severity`, which must be lower than the lane's and one of `blocker`, `important`, or `nit`, and the reason. |
| `rejected` | The finding is wrong, pre-existing and out of scope, intentional/accepted, or a generic-policy finding. Give the reason, citing the brief or diff evidence. |
| `needs_validation` | The claim may be real, but a decisive fact is missing. Name the fact and who can check it. |

## Classification

The output includes a `classification` field, one of:

- `defect`
- `not_a_defect`
- `pre_existing`
- `intentional`
- `out_of_scope`
- `not_a_contract`
- `insufficient_evidence`

Verdict-to-classification mapping:

- `confirmed` or `downgraded` with a real defect: `defect`
- `rejected` because the finding is factually false or a false positive (for example, an existing guard or unreachable trigger): `not_a_defect`
- `rejected` because pre-existing: `pre_existing`
- `rejected` because intentional or accepted: `intentional`
- `rejected` because out of scope: `out_of_scope`
- `rejected` because generic policy or not a contract: `not_a_contract`
- `needs_validation`: `insufficient_evidence`

For downgraded best-practice findings that become nits, `not_a_contract` is also acceptable.

## Language notes

- **Terraform:** static proof only. If the finding needs a plan, mark `needs_validation` and name the resource and the expected plan change. Do not run `terraform apply` or `destroy`.
- **Ansible:** reproduce with the task, the variable state, and the expected second-run behavior. A task is not non-idempotent just because it uses `shell`; check for `creates`, `changed_when`, or an idempotent command.
- **C#:** prefer a failing test or a caller trace. If the toolchain is unavailable, inspect the tests and mark `needs_validation` rather than asserting runtime behavior.
- **Rust:** soundness claims need a concrete path to undefined behavior, not just the presence of `unsafe`. If Miri is unavailable, say so. Clippy and compiler findings are not review findings.
- **GitHub Actions:** trace from the event trigger to the secret or shell sink. A `pull_request_target` is not automatically vulnerable; check whether untrusted code is checked out or executed.

## Rules

- The refuter edits nothing.
- The refuter does not see the lane's full report, other findings, or `assessment.md`, only the finding plus the review brief, diff, and scope.
- A finding that cannot survive refutation is dropped, not softened into a vague warning.
- A confirmed finding keeps its evidence; do not rewrite it into a generic best practice.
