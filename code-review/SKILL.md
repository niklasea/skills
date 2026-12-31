---
name: code-review
description: Review a diff, branch, range, or working tree with independent language lanes, adversarial refutation, and confirmation-gated fixes. Use when preparing or finishing up a pull request, including your own changes, and when asked to review code or audit a repository.
---

# Code Review

Generic orchestrator. Language rules live in `references/languages/`; process rules live in `references/process/`. All paths are relative to `<skill-dir>`, the absolute directory shown in the loaded skill header. `<skill-dir>` is a placeholder, not an environment variable.

## Non-negotiables

1. Do not edit files before the user approves finding IDs.
2. Do not pass the user's rationale, hypothesis, or PR description to lane agents. Lane agents review the code, not the intent. Refuters are not lanes and do receive `$OUT/review-brief.md`.
3. Do not flag what the compiler, analyzers, linters, or CI already catch.
4. No blocker without checkable evidence. A hunch is a nit or a question.
5. Lane and refuter agents are read-only. Only `review-fixer` writes. None of them may call `execute`, `opencode_*`, or session-management tools; those permissions are not reliably enforceable, so the instruction is explicit.
6. Lanes and refuters may use `webfetch` and `websearch` to verify external documentation or contracts. They must not send repository contents, diffs, credentials, or secrets to external services.
7. If a claim depends on a plan or runtime state you cannot see, report it as a normal finding with `status: needs_validation`, reduced `confidence`, and the missing fact named; never a separate category.

## 1. Scope

From the repository root. Requires `python3` and `git`.

```bash
python3 "<skill-dir>/scripts/review.py" context [range]
```

- No range: diff from `merge-base(origin/main, HEAD)` to the working tree, so branch commits, staged changes, and unstaged changes are all included. If `origin/main` is absent, diff against `HEAD`.
- A single revision (`main`, `HEAD~3`) is the base diffed against the working tree, so it also includes uncommitted changes. `A..B` is a commit-only range. Review one commit with `A^..A`.
- The script writes `context.json`, `diff.patch`, `untracked.patch`, `changed-files.txt`, and `recent-commits.txt` under a temporary review directory and prints its path in `context.json` as `out_dir`. Set `REVIEW_OUT_DIR` to override it.
- Read `context.json`. Use its `out_dir` as `$OUT`, its `range` for the gate, and its `reviewed_upper` / `head` for the fix rules.
- If the script exits non-zero, stop and report its error. Do not treat a failed run as an empty diff.
- If `diff.patch` and `untracked.patch` are both empty, stop and say there is nothing to review.
- Ignore `.opencode/**` and review artifacts when selecting lanes, unless the user explicitly asks to review the pack itself.
- Create `$OUT/findings.json` immediately with `{"lanes": [], "findings": []}`. Update it after each phase so an interrupted run still leaves a report.
- Run `python3 "<skill-dir>/scripts/review.py" gate "<range>"` once before dispatching lanes, passing `context.json.range`. Read `gate.log`; a failing gate is not itself a review finding, but it tells lanes what CI already covers and which scanners were skipped.
- Include the `gate.log` path in every lane prompt.

## 2. Independent assessment (before the narrative)

Read `references/process/independent-assessment.md`. Do not read the user's rationale yet.

Write `$OUT/assessment.md` from the code alone: what changed, why it might be needed, whether the approach is sound, what worries you, and the blast radius. Reconcile afterwards, but do not soften findings because the intent sounds reasonable.

After reconciliation, write `$OUT/review-brief.md` capturing:

- explicit requirements and goals;
- explicit design decisions and accepted trade-offs or non-goals, including decisions made in conversation, each with its source;
- behavior that pre-dates the diff or base;
- repository conventions and deliberate policy opt-outs;
- scope boundaries.

Never provide `$OUT/review-brief.md` to lane agents or use it before `assessment.md` is written.

## 3. Choose lanes

Read `references/languages/index.md`.

- Match changed paths to language references.
- Read only the **Lane map** and **CI already covers** sections of each matching reference.
- Select at most **four lanes total**. This is a total cap, not a batch size. Do not run a second batch.
- If more than four candidates apply, keep the four with the highest blast radius. Merge related lanes (for example Terraform correctness and operability) or defer the rest and say so in the report.
- Priority order: security, soundness, correctness, tests, API, performance, operability, hardening.
- Docs-only or generated-only changes: run only the `generic` lane, or stop.

## 4. Dispatch lanes

Read `references/process/contract-lane.md` and `references/process/severity.md`.

Launch one `review-lane` subagent per selected lane, in parallel, following the lane contract. Pass each lane the lane contract path (`references/process/contract-lane.md`), the severity reference path (`references/process/severity.md`), the language reference path, the lane name/section to apply, and the other inputs defined by the contract.

Wait for every lane. Do not synthesize partial results unless a lane fails; record the failure and continue. Never pass `assessment.md`, `review-brief.md`, other findings, the user's message, or the user's rationale to a lane.

A failed lane report is not by itself proof that the lane failed or that subagents are unavailable. If the error looks transient or the child session is still usable, continue that same session before starting a new subagent or taking over the lane yourself. Record the lane as failed only if it cannot be continued or the continued attempt also fails.

## 5. Refute

Read `references/process/contract-refuter.md`.

Refute up to **five blockers** and up to **five importants**, strongest evidence first. If more than five blockers exist, mark the remainder `needs_validation` and say so.

Launch one `review-refuter` subagent per finding, in parallel, following the refuter contract. Pass each refuter the refuter contract path (`references/process/contract-refuter.md`), the severity reference path (`references/process/severity.md`), and the other inputs defined by the contract.

Apply verdicts and classifications from the refuter contract. A `needs_validation` verdict remains a normal finding with `status: needs_validation` and the missing fact; do not move it to a separate section.

## 6. Synthesize

Deduplicate by root cause, not by line. Keep the highest severity and the strongest evidence. Apply `references/process/severity.md`.

**Synthesis backstop.** Before printing findings, reconcile every confirmed or downgraded finding against `$OUT/review-brief.md`, `$OUT/diff.patch`, and `$OUT/untracked.patch`. If it contradicts explicit design intent, targets pre-existing behavior without new exposure, or is a generic policy preference, reject or downgrade it, or send it back to a refuter with the missing context. Qualify intent-based rejection or downgrade: apply it only when no requirement, contract, correctness, or security violation remains; otherwise keep the finding and record why it is in scope. Do not mechanically accept refuter `confirmed` verdicts. Every surviving finding must state why it is an actual, in-scope finding. Findings not sent through refutation (such as nits) receive `classification: defect`; over-cap findings marked `needs_validation` receive `classification: insufficient_evidence`. Preserve each finding's refuter `classification` in `findings.json`, and ensure every merged entry matches the `findings.json` input shape in `references/process/contract-fixer.md`.

Never trust lane-assigned IDs; they collide across lanes. After deduplication, assign short category-prefixed IDs with per-category counters (`S1`, `C1`, `A1`, `T1`, `O1`, `P1`, ...), numbered in severity order within each category: blockers first, then importants, then nits. Choose the prefix from the finding's actual primary bug category, not the lane that reported it, using the category mapping in `references/process/contract-lane.md` (Finding IDs). When deduplication merges findings across categories, keep the surviving finding's prefix. Preserve the original lane name. Set each merged finding's status from the refuter verdict (`confirmed`, `downgraded`, or `needs_validation`); over-cap findings marked `needs_validation` take `status: needs_validation`, and other unrefuted findings keep `open`. Carry `confidence` and `status` on each finding, and keep `needs_validation` findings in their severity section with the missing fact. Highlight every high-confidence security finding regardless of severity or status—for example, prefix its entry with **Security:** or add a visible security callout—so it is never buried.

Write `$OUT/findings.json` with the merged findings and print:

```markdown
### Blocking
- S1 [lane] path:line — summary. Evidence. Suggested fix.

### Important
...

### Nits
...
```

Each entry carries its `confidence` and `status`; a `needs_validation` finding stays in its severity section with the missing fact.

State which lanes ran, which were skipped, and whether the refuter changed any outcomes.

## 7. Fix after confirmation

Do not edit anything until the user explicitly approves a list of finding IDs.

Apply fixes only when `reviewed_upper` is `worktree` or equals `head`. A historical commit, or an `A..B` range whose upper bound is not `head`, is report-only: the fixer would edit a different tree.

Record `pre_fix_head` from `context.json.head` before launching the fixer.

Read `references/process/contract-fixer.md`.

Then launch `review-fixer` following the fixer contract. Pass it the fixer contract path (`references/process/contract-fixer.md`) and the other inputs defined by the contract.

After it returns, from the repository root:

```bash
REVIEW_OUT_DIR="$OUT/fix" python3 "<skill-dir>/scripts/review.py" gate "<pre_fix_head>"
REVIEW_OUT_DIR="$OUT/fix" python3 "<skill-dir>/scripts/review.py" context "<pre_fix_head>"
```

The second run diffs the working tree against `pre_fix_head`, so the patch contains the fixes. If the worktree was already dirty before the fixes, say so; the fix diff includes that existing state.

Then re-review the changed hunks with the same lane, or with `review-refuter` if the fix is small. Follow the selected agent's contract, substituting the `$OUT/fix/*` artifacts for the contract's diff, untracked, changed-file, gate-log, and context inputs rather than passing the original `$OUT` paths alongside them.

- For a lane re-review, pass the lane contract path (`references/process/contract-lane.md`), the severity reference path (`references/process/severity.md`), the language reference path, the lane name/section, the remaining contract-defined inputs, and `$OUT/fix/diff.patch`, `$OUT/fix/untracked.patch`, `$OUT/fix/changed-files.txt`, and `$OUT/fix/gate.log` in place of the initial inputs.
- For a refuter re-review, pass the refuter contract path (`references/process/contract-refuter.md`), the severity reference path (`references/process/severity.md`), `$OUT/review-brief.md`, the base/head scope from `$OUT/fix/context.json`, the remaining contract-defined inputs, and `$OUT/fix/diff.patch`, `$OUT/fix/untracked.patch`, `$OUT/fix/changed-files.txt`, `$OUT/fix/gate.log`, and the paths the fixer changed, in place of the initial diff, gate-log, and context inputs.

If the post-fix gate fails, report it in the fix summary. Do not weaken the gate or loop on it.

## Lane reference format

Each language reference has the same shape:

- **Lane map** — lane names and when they apply
- **CI already covers** — what not to flag
- **Shared evidence** — how to prove a finding in this language
- **Correctness / Security / Operability** (or language-specific equivalents)
- **False-positive traps**
- **Gate commands** — deterministic checks only

If a reference is missing for a changed language, use `references/languages/generic.md`. Do not invent language rules.
