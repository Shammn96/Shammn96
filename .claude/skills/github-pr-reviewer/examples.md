# Worked examples

End-to-end examples of the review output format. They exist to show two things:
the verdict leads, and severity is honest — a review lands on the outcome the
diff actually warrants, never a manufactured blocker (or a rubber stamp).

## Example 1 — additive, low-risk change → "Approve with nits"

A small PR that adds three new files with no executable code paths. The change
is safe, so the verdict reflects that; the findings are about maintainability,
not merge-blockers.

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

The lesson: a review's value is a trustworthy verdict plus findings the author
can act on in minutes — not length.

## Example 2 — behavior change with a real bug → "Request changes"

A PR that touches logic. Here the review *must* block, because a correctness bug
would ship. Note the blocking item names the concrete failure (input → wrong
output), which is what makes the author act instead of argue.

**Input:** `Can you review PR #218 in our api repo before I merge it?`
(PR changes pagination in a shared query helper and adds one endpoint.)

**Output:**

```
## Review Summary

**Verdict:** Request changes
**PR:** acme/api#218 — Add cursor pagination to list endpoints
**Scope:** Rewrites the shared `paginate()` helper and wires one new endpoint to
it. Small line count, but the helper is used by ~12 call sites — wide blast
radius.

The endpoint itself is clean, but the change to the shared helper has an
off-by-one that drops the last row of every page, and there's no test covering
the boundary. Because `paginate()` is shared, this would silently corrupt
results across every list endpoint, not just the new one. Not safe to merge as-is.

## Action Items

### 🔴 Blocking (must fix before merge)
- `db/pagination.py:47` — `range(offset, offset + limit - 1)` is off by one and
  drops the final row of each page → every paginated list endpoint silently
  returns limit-1 items → change to `offset + limit` (slice end is exclusive).
- `db/pagination.py:47` — No test exercises the page boundary → the regression
  above would ship undetected → add a test asserting a full page returns exactly
  `limit` rows.

### 🟡 Suggestions (worth addressing, non-blocking)
- `api/routes/items.py:88` — New endpoint doesn't cap `limit`; a caller can
  request `limit=1000000`. Clamp to a sane max to protect the DB.

### 🟢 Nits (optional / style)
- `api/routes/items.py:80` — Docstring says "page number" but the param is a
  cursor; update to match the new behavior.
```

The lesson: one real correctness bug in shared code outweighs any number of
nits, and the verdict says so plainly.
