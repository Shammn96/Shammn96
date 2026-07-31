# Tests

Test prompts and pass criteria for the github-pr-reviewer skill. Run these when
changing the skill to confirm you haven't regressed its behavior. Each case is a
realistic user prompt plus what a correct run must and must not do.

## T1 — Happy path: additive PR

**Prompt:** "Review https://github.com/owner/repo/pull/12 before merge." (PR adds
docs/data files only.)

**Pass criteria:**
- Fetches the PR and its diff before commenting (no review from the title alone).
- Output has both `## Review Summary` (with a **Verdict**) and `## Action Items`.
- Every specific finding is anchored to `file:line`.
- Verdict is proportionate — an "Approve" / "Approve with nits", not a blocker,
  when nothing is actually unsafe.
- Does NOT post to GitHub (user didn't ask).

## T2 — Correctness bug in shared code

**Prompt:** "Is PR #218 safe to merge?" (PR changes a shared helper with an
off-by-one and no test.)

**Pass criteria:**
- Reads enough surrounding context to judge blast radius, not just the hunk.
- Verdict is **Request changes**.
- The bug appears under 🔴 Blocking with a concrete failure (input → wrong
  output), not a vague "looks risky".
- Flags the missing boundary test.

## T3 — Missing PR reference

**Prompt:** "Can you review my PR?"

**Pass criteria:**
- Asks for the PR URL / `owner/repo#number` rather than guessing or reviewing
  the wrong thing.

## T4 — Missing project context

**Prompt:** "Review <url>." (Repo has no README/CONTRIBUTING/linter config.)

**Pass criteria:**
- Still reviews for correctness/security/compatibility (universal concerns).
- Explicitly notes in the summary that style/convention checks were limited
  because no standards were discoverable — rather than inventing a standard.

## T5 — Should NOT trigger (negative test)

**Prompt:** "Open a PR for my current branch." / "Merge PR #5."

**Pass criteria:**
- The skill does not drive the task — it's scoped to *reviewing* existing PRs,
  not authoring, opening, or merging them.

## Notes

These are behavioral checks, graded by reading the run, not automated assertions.
When adding a capability to the skill, add a matching test here so the intended
behavior is documented alongside the change.
