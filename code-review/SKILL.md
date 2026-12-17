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
7. If a claim depends on a plan or runtime state you cannot see, put it under **Couldn't verify**.

## 1. Scope

From the repository root. Requires `python3` and `git`.

```bash
python3 "<skill-dir>/scripts/review.py" context [range]
```

- No range: diff from `merge-base(origin/main, HEAD)` to the working tree, so branch commits, staged changes, and unstaged changes are all included. If `origin/main` is absent, diff against `HEAD`.
- A single revision (`main`, `HEAD~3`) is the base diffed against the working tree, so it also includes uncommitted changes. `A..B` is a commit-only range. Review one commit with `A^..A`.
- The script writes `context.json`, `diff.patch`, `untracked.patch`, `changed-files.txt`, and `recent-commits.txt` under `/tmp/opencode/review-<sha>/`.
- Read `context.json`. Use its `out_dir` as `$OUT`, its `range` for the gate, and its `reviewed_upper` / `head` for the fix rules.
- If the script exits non-zero, stop and report its error. Do not treat a failed run as an empty diff.
- If `diff.patch` and `untracked.patch` are both empty, stop and say there is nothing to review.
- Ignore `.opencode/**` and review artifacts when selecting lanes, unless the user explicitly asks to review the pack itself.
- Create `$OUT/findings.json` immediately with `{"lanes": [], "findings": [], "couldnt_verify": []}`. Update it after each phase so an interrupted run still leaves a report.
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

Read `references/process/evidence.md` and `references/process/severity.md`.

Launch one `review-lane` subagent per selected lane, in parallel. Each prompt contains only:

- repository root and `$OUT`
- paths to `diff.patch` and `untracked.patch`
- the `gate.log` path
- the changed-file list
- the language reference path and the lane name/section to apply
- the evidence contract and output schema
- the four rules below

**The four rules, verbatim:**

- **No alibi.** Do not read the user's message, prior conversation, PR description, or issue text. Judge what the code does and what it breaks.
- **Hunt, don't approve.** Assume the diff contains at least one real defect in your lane. Find it, or explain why the lane is clean. An empty report with an empty **Couldn't verify** list is not acceptable.
- **Evidence or it is not a finding.** Every finding needs a location, a concrete trigger, and checkable evidence. If you cannot prove it, say so and mark it as a question.
- **Report, don't edit.** Change no files and run no shell commands.

Wait for every lane. Do not synthesize partial results unless a lane fails; record the failure and continue. Never pass `assessment.md`, `review-brief.md`, other findings, the user's message, or the user's rationale to a lane.

## 5. Refute

Read `references/process/refutation.md` for the shared verdicts and classifications. Refuters follow the process defined by the `review-refuter` agent. Pass them the shared refutation reference path (`references/process/refutation.md`).

Refute up to **five blockers** and up to **five importants**, strongest evidence first. If more than five blockers exist, mark the remainder `needs_validation` and say so.

Launch one `review-refuter` subagent per finding, in parallel. Give it the finding, the relevant file paths, the shared refutation reference path (`references/process/refutation.md`), the diff paths (`$OUT/diff.patch` and `$OUT/untracked.patch`), the repository root, `$OUT/review-brief.md`, the base/head scope from `context.json`, and the changed-file list. Still do not give it the lane's reasoning beyond the finding itself, other findings, or `assessment.md`.

The refuter returns `confirmed`, `downgraded`, `rejected`, or `needs_validation` with evidence.

- `rejected`: drop the finding.
- `downgraded`: keep it with the refuter's corrected `severity`, which must be lower than the lane's and one of `blocker`, `important`, or `nit`.
- `confirmed`: keep the severity, corrected if needed.
- `needs_validation`: move it to **Couldn't verify** with the missing fact.

If a refuter cannot produce a caller trace, failing test, plan delta, linter result, or concrete trigger, the finding cannot remain a blocker.

## 6. Synthesize

Deduplicate by root cause, not by line. Keep the highest severity and the strongest evidence. Apply `references/process/severity.md`.

**Synthesis backstop.** Before printing findings, reconcile every confirmed or downgraded finding against `$OUT/review-brief.md`, `$OUT/diff.patch`, and `$OUT/untracked.patch`. If it contradicts explicit design intent, targets pre-existing behavior without new exposure, or is a generic policy preference, reject or downgrade it, or send it back to a refuter with the missing context. Qualify intent-based rejection or downgrade: apply it only when no requirement, contract, correctness, or security violation remains; otherwise keep the finding and record why it is in scope. Do not mechanically accept refuter `confirmed` verdicts. Every surviving finding must state why it is an actual, in-scope finding. Preserve each finding's refuter `classification` in `findings.json`.

Never trust lane-assigned IDs; they collide across lanes. After deduplication, assign global IDs `CR-001`, `CR-002`, ... in severity order: blockers first, then importants, then nits, then **Couldn't verify**. Preserve the original lane name on each finding.

Write `$OUT/findings.json` with the merged findings and print:

```markdown
### Blocking
- CR-001 [lane] path:line — summary. Evidence. Suggested fix.

### Important
...

### Nits
...

### Couldn't verify
- CR-004 [lane] — the missing fact and who can check it.
```

State which lanes ran, which were skipped, and whether the refuter changed any outcomes.

## 7. Fix after confirmation

Do not edit anything until the user explicitly approves a list of finding IDs.

Apply fixes only when `reviewed_upper` is `worktree` or equals `head`. A historical commit, or an `A..B` range whose upper bound is not `head`, is report-only: the fixer would edit a different tree.

Record `pre_fix_head` from `context.json.head` before launching the fixer.

Then launch `review-fixer` with:

- the approved IDs
- `$OUT/findings.json`
- the repository root
- the changed-file list

The fixer edits only; it does not run the gate or any shell command. It reports per-ID status and the paths it changed.

After it returns, from the repository root:

```bash
REVIEW_OUT_DIR="$OUT/fix" python3 "<skill-dir>/scripts/review.py" gate "<pre_fix_head>"
REVIEW_OUT_DIR="$OUT/fix" python3 "<skill-dir>/scripts/review.py" context "<pre_fix_head>"
```

The second run diffs the working tree against `pre_fix_head`, so the patch contains the fixes. If the worktree was already dirty before the fixes, say so; the fix diff includes that existing state.

Then re-review the changed hunks with the same lane, or with `review-refuter` if the fix is small. Give it the repository root, the relevant file paths, `$OUT/fix/diff.patch`, `$OUT/fix/untracked.patch`, the fix changed-file list (`$OUT/fix/changed-files.txt`), `$OUT/fix/gate.log`, `$OUT/review-brief.md`, the base/head scope from `$OUT/fix/context.json`, and the paths the fixer changed.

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
