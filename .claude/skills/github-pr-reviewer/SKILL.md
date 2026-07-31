---
name: github-pr-reviewer
version: 1.0.0
description: >-
  Reviews a GitHub pull request before merge and produces a structured review
  (summary + prioritized action items). Use this whenever the user shares a PR
  URL and wants it reviewed, asks "can you review this PR / these changes before
  I merge", asks whether a PR is safe to merge, or asks for feedback on a diff —
  even if they don't say the word "review". Prefer this over an ad-hoc read of
  the diff: it enforces a consistent risk-first process and a predictable output
  format the user can act on. Not for authoring new code, opening PRs, or
  merging — only for reviewing changes already proposed in a PR.
tags:
  - github
  - code-review
  - engineering
---

# GitHub PR Reviewer

Review a pull request the way a thoughtful senior engineer would: understand the
intent, read what actually changed, weigh the risk, and hand back something the
author can act on in minutes. The goal is not to list every nit — it's to catch
what would hurt if it merged, and to say clearly whether it's safe to ship.

## Inputs

You need two things. Get the first from the user; derive the second yourself.

1. **Pull Request URL** (or `owner/repo#number`). Required. If it's missing,
   ask for it rather than guessing.
2. **Repository context** — the conventions, stack, and standards of the repo.
   Don't ask the user for this if you can find it: read `README`, `CONTRIBUTING`,
   `CLAUDE.md`/`AGENTS.md`, linter/formatter configs (`.eslintrc`, `ruff.toml`,
   `.editorconfig`), CI workflows, and a few nearby source files in the same
   area as the diff. This is what makes a review feel native to the project
   instead of generic.

## Tools

Use the GitHub MCP tools (`mcp__github__*`) for everything remote — fetching the
PR, its files, diffs, existing reviews, and CI status. Find the exact tool names
with ToolSearch if they aren't already loaded (e.g. `pull_request_read`,
`get_file_contents`, `get_pull_request_files`, `actions_list`/`get_job_logs`).
Read the PR body and linked issues first — they carry the intent you're
reviewing *against*.

## Workflow

Work in this order. Each step feeds the next, and doing risk before style keeps
you from drowning a serious bug under formatting nits.

### 1. Establish intent and scope

Read the PR title, description, linked issues, and the list of changed files.
State to yourself in one sentence what this PR is *trying* to do and how big it
is (files touched, lines, whether it spans unrelated areas). You're about to
judge the diff against this intent, so get it right.

### 2. Read the changed files

Read the actual diff, not just the summary — and for non-trivial changes, read
enough of the surrounding file to understand the context a hunk lives in. A line
that looks fine in isolation can be wrong given its caller. Prioritize: logic
and control flow first, then interfaces/API changes, then tests, then docs.

### 3. Identify risky modifications

This is the heart of the review. Look specifically for changes that are
expensive to get wrong:

- **Correctness**: off-by-one, null/None handling, error paths swallowed,
  incorrect conditionals, race conditions, resource leaks.
- **Security**: injection, unvalidated input, secrets committed, authz/authn
  changes, unsafe deserialization, broadened permissions.
- **Data & migrations**: destructive migrations, schema changes without
  backfill, non-idempotent scripts, anything that can't be rolled back.
- **Backward compatibility**: changed public signatures, removed fields,
  altered defaults, breaking API/contract changes.
- **Blast radius**: shared utilities, config, CI, or auth touched by an
  otherwise small PR.
- **Test gaps**: new logic with no tests, or tests that assert nothing
  meaningful.

For each finding, note *file:line*, what's wrong, and the concrete failure it
would cause. A finding the author can't reproduce in their head is a finding
they'll ignore.

### 4. Check coding standards

Now check conformance to the repo's conventions (the ones you gathered in
Inputs), not your personal taste: naming, structure, error-handling patterns,
formatting the linter would flag, and idioms used in neighboring code. Keep
these separate from risk findings — they're suggestions, not blockers.

### 5. Generate review comments

Produce the output in the format below. Anchor every specific comment to
`file:line`. Distinguish blocking issues from suggestions, and lead with a clear
verdict so the author knows where they stand before reading the details.

## Output format

Always return these two sections, in this order.

```
## Review Summary

**Verdict:** <Approve | Approve with nits | Request changes | Needs discussion>
**PR:** <owner/repo#number — title>
**Scope:** <one line: what it does, size, areas touched>

<2–4 sentences: the overall assessment — what's good, what's the main concern,
and whether it's safe to merge.>

## Action Items

### 🔴 Blocking  (must fix before merge)
- `path/to/file.py:42` — <problem> → <what would break> → <suggested fix>

### 🟡 Suggestions  (worth addressing, non-blocking)
- `path/to/file.ts:88` — <observation and why it matters>

### 🟢 Nits  (optional / style)
- `path/to/file.go:12` — <minor note>
```

Omit a bucket if it's empty rather than writing "none". If there are zero
blocking items, say so plainly in the verdict — a clean bill of health is a
valid and valuable review outcome. Don't invent problems to look thorough.

## Example

A worked example on a small, additive PR (three new files, no code paths). Note
how the verdict leads, findings are anchored to `file:line`, and severity is
honest — the change is safe, so it lands on "Approve with nits" rather than a
manufactured blocker.

**Input:** `Review https://github.com/acme/profile-repo/pull/1 before merge.`
(PR adds two JSON data files and one config file to a docs-only repo.)

**Output:**

```
## Review Summary

**Verdict:** Approve with nits
**PR:** acme/profile-repo#1 — Add curated list + review queue
**Scope:** Adds two JSON data files + one config to a docs-only repo. Additive
only — no code paths, no migrations.

Low-risk: files are new, JSON parses, nothing executable can fail at runtime.
The real concerns are data-model consistency and a scope tension with the repo's
CLAUDE.md. Safe to merge after the schema is normalized.

## Action Items

### 🟡 Suggestions (worth addressing, non-blocking)
- `curated-agents.json:24` vs `:38` — Two record shapes in one array (some use
  `review`, others `reviewed_in`); a consumer must handle both. Pick one schema.
- `curated-agents.json:27` — KEEP entry with `"full_name": null` can't be
  deduped or resolved. Fill it in or move it back to the queue.

### 🟢 Nits (optional / style)
- `review-queue.json:9` — Stale top-level `outcome` superseded by a later field;
  rename to `outcome_initial` so readers don't grab the wrong number.
```

The lesson the example encodes: a review's value is a trustworthy verdict plus
findings the author can act on in minutes — not length.

## Handling hard cases

**Missing project context.** If you can't find conventions in the repo, don't
stall and don't fabricate a standard. Review for correctness, security, and
compatibility (which are universal), and explicitly note in the summary that
style/convention checks were limited because no standards were discoverable —
so the author knows the gap is acknowledged, not overlooked.

**Large architectural refactor.** A 4,000-line refactor can't be reviewed line
by line usefully. Shift altitude: review the *shape* of the change. Confirm the
new structure matches the stated intent, spot-check the riskiest modules in
depth, verify behavior-preserving changes are actually behavior-preserving
(look for tests proving it), and flag anything that mixes a refactor with a
behavior change in the same PR (that's the classic place bugs hide). Say
clearly in the summary that this was a structural review, not line-by-line, and
name which modules you inspected closely so the author knows what got scrutiny
and what didn't.

**Huge diffs / generated files.** Skip lockfiles, vendored code, and generated
output — note that you skipped them and why. Spend the budget on hand-written
logic.

## Posting the review

By default, return the review in chat. Only post it to GitHub (as a PR comment
or review) if the user asks you to — posting is outward-facing and shouldn't be
assumed. If you do post, follow the repo's attribution conventions.
