---
name: code-conventions
description: Apply code conventions to any coding or coding-adjacent task, including implementation, bug fixes, refactoring, tests, linting/formatting, dependency updates, build tooling, CI/CD, file and diff review, commits, and pull requests. Always use when planning, writing, or changing code, config, infrastructure, networking, or automation, when reviewing code, or preparing a commit or PR.
---

# Code Conventions

These conventions apply to every coding or coding-adjacent task, including CI/CD, build scripts, and dependency updates.

## General

- Match the conventions already in use in the repository you are working in.
- Keep each commit and pull request focused on one scope; split unrelated work. For large projects, split the work into features and stack dependant pull requests.
- Never change commit history without direct user approval, including to fix branch names, commit prefixes, or commit bodies.
- If a flaw is discovered in a commit that has already been pushed to the remote, the fix should come through a new commit, not by rewriting history.
- Prefer a generic solution if it does not complicate the code needlessly.
- Always work in a separate git worktree branched of `origin/main` unless told otherwise.

## Design philosophy

- **Prefer simple, direct solutions.** Choose the simplest design that clearly does the job. Complexity and cleverness are costs, not achievements.
- **Treat special cases and workarounds as a code smell.** Handling many cases is sometimes necessary, but when a design keeps accumulating exceptions and glue, reconsider the design instead of adding another case.
- **Optimize for comprehension.** Code should be easy to read and verify. A solution that is long, subtle, or requires careful tracing should be replaced with a clearer one.
- **Keep solutions proportional.** Do not add abstractions, machinery, tooling, or configuration beyond what the task needs; solve the problem in front of you.

Examples:

- Bad: a large custom script that parses another program’s output to reconstruct the desired state. Good: generate the desired state directly from the configuration that defines it.
- Bad: converting a value into another representation and back again to satisfy a template. Good: keep its natural type and convert it only at the boundary.
- Bad: changing an existing step’s failure behavior as a side effect. Good: preserve it unless changing it is the explicit task.

## Migrations

- Do not add application code that exists only to run a one-time migration and will be dead once the migration is complete. Put the manual steps in the pull request's pre-/post-merge section, as the timing requires, or the equivalent section of the repository's template. Tool-managed migration files that the repository keeps and applies automatically are exempt.
- If such code is unavoidable, open a follow-up pull request that removes it once the migration is complete. Base its branch on this pull request's branch if this one is still open; otherwise base it on the default branch.

## Permissions

- Do not speak on the user's behalf, for example by posting pull request comments.
- Never close a pull request without explicit permission. If it needs a complete redo, rework the existing pull request instead of closing it and starting over.

## Testing

- Prefer parameterised tests over separate tests per case.
- Never add tests for UI formatting; rely on visual confirmation by the user.

## Code comments

Code should generally default to no comments; the code should document itself and what is being done through clear naming.

Docstrings should focus on *what* the class/function is for, its inputs, and its outputs.
Public interfaces always get docstrings.

In-code comments should always explain *why* something is done, or done in that particular way.
They should name the concrete failure mode they prevent and the invariant or requirement they protect, not the mechanism, which the code already shows. E.g. `deploys break after an ownership change; config nodes must stay writable by the config daemon`, not `writes require the config daemon's group`.
Keep comments concise: one short sentence is usually enough.

The only exception is when the code is particularly hard to reason about: complex regex, bit manipulation.

Comments and committed documentation (such as README files, guides, and runbooks) should never contain config literals, e.g. never `retries every 3 seconds` or a specific pinned version, rather something like `retries with a set interval` or a reference to the configuration that pins the version. Describe behavior or point to the configuration instead of repeating configuration values; duplicating them makes routine updates and configuration changes silently drift out of sync.

## Creating a PR

When creating a PR, have a subagent review the code and fix any findings that have merit. Mark the PR ready for review only after the review process.
Clean up after yourself in the local worktree once the PR is on the remote and ready for review.

## Commit and PR titles

Prefix every commit subject and pull request title with the area being changed:

```
<scope>: <imperative summary>
```

Examples:

- `API: add cursor pagination to /users`
- `CI: cache pnpm store between jobs`
- `Docs: correct the install command`

Use the narrowest accurate scope: a package, directory, or subsystem. Keep the summary imperative and lowercase, with no trailing period.

Do not use a type prefix in place of a scope. `feat:`, `fix:`, and `chore:` do not satisfy this rule, and `feat(api):` is type-first rather than scope-first.

## Commit body

List each change with a short description. If the reason for the change is not obvious from the description, add a short paragraph explaining why.

## PR body

The PR description should either follow the in-repository template or the following template:

```
# Motivation

<Short summary of the PR and why it exists. Keep under 200 words>

# Changes

<Describe each change as a user-visible outcome, not an implementation detail. Say what changes for the person using the system, and add a short why only where a reviewer would otherwise question the decision. Keep under 50 words per change.>

- <Change 1: what changes for the user, and why if not obvious>
- <Change 2>
- <Change 3>

# Pre-merge

<Actionable manual steps required before merge. This section is optional.>

# Post-merge

<Actionable manual steps required after merge. This section is optional.>
```

Never mention that the PR is stacked in the PR body (for example "Stacked on #123"); the PR's base branch already expresses the stack.

A step belongs under `# Pre-merge` or `# Post-merge` only when a person must perform it by hand. Do not list anything a pipeline does after merge, such as deploying, rebuilding an image or publishing a release, or any checks that confirm a change works if that verification comes naturally from using the service. Merging another pull request first only counts if the two are not stacked or if they need to deploy separately (common for migrations). A manual action such as running a one-off migration or rotating a credential does count. If the repository has no pipeline that deploys it, the deploy is manual and does count. Omit a section that has no steps.

Prefer outcomes over wiring. For example, write "Default work now runs on the subscription, with the API as the fallback" rather than "Read CMD_API_KEY from the vault."
