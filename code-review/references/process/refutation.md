# Refutation notes

These notes supplement the general refutation process defined by the `review-refuter` agent.

## Language notes

- **Terraform:** static proof only. If the finding needs a plan, mark `needs_validation` and name the resource and the expected plan change. Do not run `terraform apply` or `destroy`.
- **Ansible:** reproduce with the task, the variable state, and the expected second-run behavior. A task is not non-idempotent just because it uses `shell`; check for `creates`, `changed_when`, or an idempotent command.
- **C#:** prefer a failing test or a caller trace. If the toolchain is unavailable, inspect the tests and mark `needs_validation` rather than asserting runtime behavior.
- **Rust:** soundness claims need a concrete path to undefined behavior, not just the presence of `unsafe`. If Miri is unavailable, say so. Clippy and compiler findings are not review findings.
- **GitHub Actions:** trace from the event trigger to the secret or shell sink. A `pull_request_target` is not automatically vulnerable; check whether untrusted code is checked out or executed.
