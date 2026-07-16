# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## What this repository is

This is the **special GitHub profile repository** `shammn96/shammn96`. When a
repository's name exactly matches its owner's username, GitHub treats its
`README.md` as a **profile README** and renders it at the top of the owner's
public profile page (`https://github.com/shammn96`).

There is **no application code, build system, or test suite here.** The
deliverable is Markdown (and any assets it references) that renders correctly on
a GitHub profile. Do not scaffold a project, add package managers, or introduce
tooling unless the user explicitly asks for it.

> Current state: the repository is empty (no commits yet). The first meaningful
> commit is typically a `README.md`. Keep this file in sync as content is added.

## Repository layout

```
/
├── README.md      # The profile README shown on github.com/shammn96 (create if absent)
├── assets/        # (optional) images/GIFs referenced by README.md
└── CLAUDE.md      # This file — guidance for AI assistants
```

Keep the tree flat. A profile repo rarely needs more than a README and an
optional folder for images.

## Conventions

- **Markdown flavor:** GitHub-Flavored Markdown (GFM). Only features GitHub
  renders on profile pages work — notably, **`<script>` and most inline styling
  are stripped**. A limited set of HTML (`<img>`, `<a>`, `<div align>`,
  `<table>`, `<br>`, `<picture>`, `<details>`) is allowed and commonly used for
  layout and centering.
- **Images:** Reference committed files with repo-relative paths
  (`assets/…`) or absolute raw URLs. To support GitHub light/dark themes, use
  `<picture>` with `prefers-color-scheme`, or append `#gh-dark-mode-only` /
  `#gh-light-mode-only` fragments to image URLs.
- **Badges / dynamic widgets:** Shields.io badges and services like
  github-readme-stats are embedded as `<img>`/Markdown images. Verify every URL
  actually renders before committing — broken images are the most common defect
  in profile READMEs.
- **Links:** Prefer full `https://` URLs. Open external profile links in the
  same tab (GitHub ignores `target` on profile pages anyway).
- **Line length / formatting:** Wrap prose around 80–100 columns for readable
  diffs. Leave a blank line around headings, lists, and code fences.
- **Privacy:** This content is **public**. Never commit personal contact details,
  tokens, private URLs, or anything the user has not agreed to publish.

## Development workflow

There is nothing to compile or run. "Building" means previewing Markdown.

- **Preview locally:** any GFM previewer (e.g. VS Code's built-in Markdown
  preview) approximates the result. The authoritative preview is GitHub itself
  after pushing.
- **Verify before finishing:** confirm the README renders on
  `https://github.com/shammn96` and that all images/badges load, since some
  features (theme-aware images, certain HTML) only behave correctly on GitHub.

### Git

- Active development branch for AI-assisted work: **`claude/claude-md-docs-nvjhba`**.
  Create it from the default branch if it does not exist; do all work there.
- Push with `git push -u origin <branch-name>`. Retry transient network
  failures with exponential backoff.
- **Do not open a pull request unless the user explicitly asks.**
- Write clear, imperative commit messages describing the content change
  (e.g. `Add intro section and skills badges to profile README`).

## What to do / not do

- **Do** keep changes small, self-contained, and focused on profile content.
- **Do** update this `CLAUDE.md` if the repository gains real structure
  (assets, workflows, generated content).
- **Don't** add CI, linters, dependency manifests, or a language toolchain to a
  profile repo without an explicit request — they add noise and maintenance
  cost with no benefit.
- **Don't** invent biographical facts, job titles, or links. Ask the user for
  the actual content rather than fabricating profile text.
