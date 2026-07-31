---
name: github-pr-reviewer
description: >-
  Review a GitHub pull request before it is merged. Use when the user shares a
  pull request URL (or owner/repo + PR number) and asks for a code review,
  pre-merge check, "review this PR", risk assessment, or feedback on changes.
  Reads the changed files, flags risky modifications, checks coding standards,
  and produces a review summary with concrete action items.
---

# GitHub PR Reviewer

Review GitHub pull requests before merge and return a structured, actionable
verdict. The goal is to catch correctness, security, and standards problems
while the change is still cheap to fix — not to rewrite the author's work.

## Inputs

Gather these before reviewing. If either is missing, ask for it rather than
guessing.

1. **Pull Request URL** — e.g. `https://github.com/<owner>/<repo>/pull/<number>`,
   or the equivalent `owner`, `repo`, and PR `number`.
2. **Repository context** — the project's language(s), conventions, and any
   coding standards. Prefer real signals over assumptions:
   - `CLAUDE.md`, `CONTRIBUTING.md`, `README.md`
   - linter/formatter configs (`.eslintrc`, `.prettierrc`, `ruff.toml`,
     `pyproject.toml`, `.editorconfig`)
   - existing code in the touched areas, to learn local idioms

## Workflow

Work through these steps in order.

### 1. Read the changed files

- Use the GitHub MCP tools (`mcp__github__pull_request_read`,
  `mcp__github__get_file_contents`, `mcp__github__get_commit`) to fetch the PR
  metadata, the diff, and the full contents of changed files where the diff
  alone lacks context.
- Note the PR title, description, linked issues, and scope. A description that
  doesn't match the diff is itself a finding.
- Read enough surrounding code to understand each change — never review a hunk
  in isolation.

### 2. Identify risky modifications

Flag anything that could break behavior or expose the project to harm:

- **Correctness** — logic errors, off-by-one, null/undefined handling, wrong
  edge-case behavior, broken control flow.
- **Security** — injection, unsanitized input, secrets or tokens committed,
  auth/permission changes, unsafe deserialization, dependency changes.
- **Data & migrations** — destructive or irreversible schema/data changes,
  missing rollback.
- **Interface changes** — breaking API/signature changes, removed public
  behavior, backward-incompatibility.
- **Concurrency & resources** — race conditions, unclosed resources, unbounded
  work.
- **Tests** — new logic without tests, deleted tests, tests that assert nothing.

Rank findings by severity: **blocker → high → medium → low / nit**.

### 3. Check coding standards

- Compare against the project's own conventions (from Repository context),
  not personal preference.
- Check naming, formatting, error handling, logging, and comment density match
  the surrounding code.
- Prefer the existing idiom in the file over introducing a new pattern.

### 4. Generate review comments

- Write specific, line-anchored comments (`file_path:line`) that state the
  problem and a concrete fix or question.
- Be precise and kind. Explain *why* something is a problem, not just *that* it
  is. Distinguish blocking issues from optional suggestions.
- Do **not** post to GitHub automatically. Present the review to the user first
  and post only if they ask (via `mcp__github__pull_request_review_write` and
  `add_comment_to_pending_review`).

## Outputs

Return two sections:

### Review Summary

- One- or two-line overall verdict: **Approve / Approve with comments /
  Request changes**.
- What the PR does and whether it achieves it.
- The most important findings, grouped by severity.

### Action Items

- A numbered, checkable list of concrete changes the author should make.
- Each item names the file/line and the fix. Mark which items are blocking vs.
  optional.

## Failure modes

Handle these explicitly instead of producing a low-confidence review.

- **Missing project context** — if you can't determine the project's language,
  conventions, or intent, say so and ask for the missing context before
  reviewing. Do not invent standards the project doesn't have. Scope the review
  to what you *can* verify (e.g. self-contained correctness/security) and label
  the gaps.
- **Large architectural refactor** — for very large or sweeping changes, do not
  attempt a line-by-line pass in one shot. Review the design and structure
  first (module boundaries, migration path, backward compatibility), then focus
  the detailed review on the highest-risk files. State the parts you did not
  review in depth so nothing appears vetted that wasn't.
