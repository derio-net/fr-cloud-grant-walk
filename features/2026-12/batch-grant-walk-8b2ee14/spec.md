---
fr_schema: 4
---
# NOTES.md: say what this repo is for

Batch `grant-walk-8b2ee14`, one issue: derio-net/fr-cloud-grant-walk#1.

## Requirements

| ID | Requirement |
|----|-------------|
| R1 | A file `NOTES.md` at the repository root holds exactly one line: `Trial repo for walking through the super-fr Cloud worker grant flow.` |

## Design

Add the one file `NOTES.md`, containing that line followed by a newline. No heading, no blank
lines. No other tracked file on the feature branch changes. fr's own artifacts live on the `fr`
branch (quiet placement), so the product diff is this file alone.

The repo has no code and no test suite. The check is reading the file: one line, the text in R1,
and `git diff --name-only origin/main...HEAD` naming only `NOTES.md`.

## Design shape

```text
.
├── README.md      unchanged
└── NOTES.md     + one line: what this repo is for
```

## Verification

- notes-states-repo-purpose: none — a one-line text file; the operator reads the whole diff in the PR review.

## Test Plan

Nothing to walk: the whole change is one line of text, read in the PR review.

## Implementation Plans

| Plan | Repo | File | Depends on |
|------|------|------|------------|
| 2026-12-batch-grant-walk-8b2ee14--notes | `derio-net/fr-cloud-grant-walk` | `2026-12-batch-grant-walk-8b2ee14--notes` | — |
