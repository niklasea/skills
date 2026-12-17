# Refutation reference

This reference defines the verdicts and classifications and the language-specific refutation notes for the `review-refuter` process. Both the review orchestrator and the refuter use it.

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
