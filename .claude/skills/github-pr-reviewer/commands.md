# Commands & tool reference

The exact GitHub MCP tools and call patterns this skill uses. If a tool isn't
already loaded in the session, find it with `ToolSearch` (e.g.
`select:mcp__github__pull_request_read`) before calling it.

## Invocation

The skill triggers on natural language — the user does not type a command. Any
of these should invoke it:

- "Review https://github.com/owner/repo/pull/42 before merge."
- "Can you look at PR #42 in owner/repo?"
- "Is this PR safe to merge? <url>"
- "Give me feedback on these changes: <url>"

If the PR reference is missing, ask for it — do not guess.

## Reading the PR

`mcp__github__pull_request_read` is the workhorse; pick the `method`:

| Goal | method |
|------|--------|
| PR title, body, base/head, author | `get` |
| Unified diff of the whole PR | `get_diff` |
| Per-file change list (status, +/- counts, patch) | `get_files` |
| CI / combined commit status | `get_status` |
| Individual CI check runs | `get_check_runs` |
| Existing review threads | `get_review_comments` |
| Prior reviews | `get_reviews` |

All calls take `owner`, `repo`, `pullNumber`. For large PRs, page `get_files`
with `perPage`/`page` rather than pulling everything at once.

### `gh` CLI fallback (when no GitHub MCP server is available)

| Goal | command |
|------|---------|
| PR metadata (title, body, base, author) | `gh pr view <n> --repo owner/repo --json title,body,baseRefName,author` |
| Full diff | `gh pr diff <n> --repo owner/repo` |
| Changed files | `gh pr view <n> --repo owner/repo --json files` |
| CI status / checks | `gh pr checks <n> --repo owner/repo` |
| Existing reviews/comments | `gh pr view <n> --repo owner/repo --json reviews,comments` |
| A file at the PR head | `gh api repos/owner/repo/contents/<path>?ref=<headRef>` |

## Reading repository context

- `mcp__github__get_file_contents` — fetch `README`, `CONTRIBUTING`, `CLAUDE.md`,
  linter configs, or a neighboring source file. Pass `owner`, `repo`, `path`,
  and optionally `ref` (use the PR head ref to see the proposed version of a file).
- For CI logs when a check failed: `mcp__github__get_job_logs`.

## Posting a review (only when the user asks)

Posting is outward-facing — do it only on explicit request.

- Single top-level comment: `mcp__github__add_issue_comment`.
- Full review with line comments: `mcp__github__pull_request_review_write`
  (method `create` to open a pending review) → `add_comment_to_pending_review`
  for each line note → `pull_request_review_write` (method `submit_pending`).
- `gh` fallback: `gh pr comment <n> --repo owner/repo --body "..."` for a top-level
  comment, or `gh pr review <n> --repo owner/repo --comment --body "..."` for a review.
- Always end a posted comment/review with the repo's required attribution footer.
- If neither MCP write tools nor `gh` are available (or you lack write access),
  return the full review in chat and say it couldn't be posted — never drop it.

## Scope note

GitHub access may be limited to specific repos in a given session. If a tool call
returns a not-found/authorization error for a PR that should exist, the repo is
likely out of scope — tell the user rather than assuming the PR is missing.
