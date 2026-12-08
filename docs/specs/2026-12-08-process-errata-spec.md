---
ticket: none
date: 2026-12-08
status: implemented
decisions: registered
branch: feature/process-errata
base: develop
---

# Process errata

## Intent

Real use left a set of small faults in the working-process rules, skills
and settings loader. Each was checked against the text and the code on
2026-12-08 and still stands. This change fixes them together.

## Goals, non-goals, anti-goals

Goals: each fault below has one answer in the text or the loader.

Non-goals: a sweep command for a new glossary ban; keeping a symlinked
or restricted settings file as it is; a `process-status` class for a technical design left behind
its plan; the loader's other reported edges (a `.gitignore` holding `*`,
a removal report cut at a tab, its `.gitignore` failure messages,
`awk -v` escapes); a new settings key.

Anti-goal: the change fails if it adds a question or a dispatch.

Constraint: edits stay in place, a few sentences per fault.

Accepted risk: a dispatch record is private and short-lived, so the
trace of a missing gate is too.

## Approaches

1. One package for text and loader, as one branch. **Chosen.**
2. Loader as its own change. Cleaner history, a second round of the same
   ceremony for two fixes.

## Decisions

- **D1** — A verdict agent's dispatch record on a document carries
  `propagation-gate:` header lines holding the summary lines the gate's
  Document checks printed, or why they did not run. Nothing is added to
  the ledger.
- **D2** — Every integrity audit's brief confirms the auditor's two
  preconditions, not only an audit pair's.
- **D3** — The review loop never bypasses a hook; a commit a hook refuses
  is reported, not forced.
- **D4** — On an `implemented` plan the resolution annotation is written
  citing that status; a `blocking` verdict still waits for the
  developer's adjudication, which the status does not supply.
- **D5** — Skipping the technical design is the developer's answer, never
  the session's.
- **D6** — Both personas are consulted on boundaries, contracts and
  state. Any other question goes to one of them, the architect for shape
  and the system designer for mechanics, or to the developer.
- **D7** — Wording: `process-setup` defines its first run once, as no
  settings file existing; its preview list names every kind of line
  `--set --dry-run` prints; a settings answer is not called an option in
  rule text; `process-artifacts.md` names its third signal plainly. No
  skill `description:` changes.
- **D8** — Writing into a CRLF settings file writes CRLF lines, and
  removing a duplicate there removes its question line too.

## Left to the builder

Exact wording and placement, the loader's method, its tests, and the
changelog entry.
