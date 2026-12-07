---
ticket: none
date: 2026-12-07
status: implemented
decisions: registered
architect: concerns (resolved 2026-12-07)
revises: ./2026-11-17-document-check-spec.md
branch: feature/review-loop-gaps
base: develop
---

# Review-loop gaps

## Intent

Real use of the review loop in another project exposed places where
`PROCEDURE.md` and `LEDGER.md` of the `review-loop` skill say nothing,
say two things, or say something a session broke anyway. This change
closes them. Slimming the two files is the next package.

## Goals, non-goals, anti-goals

Goals: each gap below has one answer in the text, and an undisposed
ledger line stops the propagation gate.

Non-goals: slimming or splitting the two files; rewriting existing
ledgers; naming the record directory of a draft; a new settings key.

Anti-goal: the change fails if it adds a new file or a new step a
session can skip.

Constraint: edits stay in place, a few sentences per gap.

## Approaches

For the undisposed lines:

1. A check in `document-check.py`, which the gate already runs. Small,
   no new wiring. **Chosen.**
2. A separate script. Cleaner split, one more step to skip.
3. No code; rely on the Unfinished-work query. It runs only on request,
   which is why the lines survived.

The textual gaps have one sensible way: edit in place each file the
decisions below name.

## Decisions

- **D1** — `document-check.py` reports as a hit every `open` line that
  starts at column 0 under `## Review rounds`, outside fenced blocks. It
  reads the whole section, not only the last round, through a view of its
  own; the references and citations checks keep the last-round trim that
  the `document-check` spec decided. Other lines pass,
  historical ones included. It is a fourth named check with its own
  summary line, and the glossary's **Document check**, the
  `propagation-auditor` card, the plugin README and the script's
  docstring say so. Its hit is disposed by triaging the
  line under the review loop's rules; the hit licenses nothing, and the
  rewritten line is its record, with no gate line, and the *Gate
  lines* section of `LEDGER.md`, the propagation gate in `PROCEDURE.md`
  and the glossary's **Hit** gain that exception.
- **D2** — The `fix from` heading takes either a reviewing document's
  path or a short name of the implementation step or spike that produced
  the fix. A line under it that no reviewer graded omits the severity,
  whichever of the three authorizers it carries; this exception to "both
  legs" holds under that heading alone.
- **D3** — A fix that lands outside a review of the changed document
  goes under its latest round heading while its loop is open, and under
  a `fix from` heading otherwise, a document with no round heading
  included. The "or with the body note" choice goes, and so does the
  sentence that contrasts a register edit with it.
- **D4** — A per-round commit names as its pathspec every document the
  round changed. Where the commit holds anything else, the session
  reports it and changes nothing. The consent question, the commit
  convention and the setting's question say "the documents a round
  changed".
- **D5** — Where a formatter or hook rewrites documents, it runs before
  a body hash is computed. The sentence sits beside the hash command in
  the `spec-plan-lifecycle` rule.
- **D6** — A propagation audit whose document changed during the run
  does not pass the gate. Its report is discarded unwritten, and the
  gate runs again without spending one of the episode's re-dispatches.
- **D7** — Advice the developer pastes in is a `ruling:` only when the
  developer's own words adopt it.
- **D8** — A verdict dispatch record's header is plain lines, not a
  `---` block, with the keys `date:`, `agent:`, `model:`, `subject:`
  and, where a document was reviewed, `size:`. `model:` carries the
  transcript's model, the self-report in parentheses where they differ.
- **D9** — A review of a file without a frontmatter `status:` field
  names its record by timestamp, not by round.

## Left to the builder

Exact wording and placement, the hit's message, its test, the existing
tests that count or position three summary lines, and the changelog
entry.

## Review rounds

### 2026-12-07 — architect, claude-fable-5-2, concerns (round 1, full-document)

- fixed 2026-12-07 — [Important] D1's dateless-line half flags lawful old ledgers (F1); license: non-goal "rewriting existing ledgers"; D1 narrowed to `open` lines
- fixed 2026-12-07 — [Important] D1 does not say how an `open` hit is disposed (F2); ruling: 2026-12-07; D1: triage, no gate line
- fixed 2026-12-07 — [Important] the script's body view drops older rounds (F3); license: D1 "under `## Review rounds`"; D1 reads the whole section at column 0
- fixed 2026-12-07 — [Minor] the check's summary line and its other consumers are unnamed (F4); ruling: 2026-12-07; D1: fourth check, glossary and card named
- fixed 2026-12-07 — [Important] D4 states no outcome and misses cross-document fixes (F5); ruling: 2026-12-07; D4: every changed document, extras reported
- fixed 2026-12-07 — [Minor] D2 amends "both legs" silently (F6); license: `LEDGER.md` "Every terminal line carries exactly one authorizer" and D2; D2 says so
- fixed 2026-12-07 — [Minor] D3 silent on a document with no round (F7); license: D3 "otherwise"; case named, stale contrast sentence noted
- fixed 2026-12-07 — [Minor] D6 leaves the re-run's cost and the stale hits open (F8); ruling: 2026-12-07; D6: report discarded, no re-dispatch spent
- fixed 2026-12-07 — [Minor] "draft" collides with `status: draft` (F9); license: `spec-plan-lifecycle` rule, `status:` takes `draft`; D9 tests the field
- fixed 2026-12-07 — [Minor] D8 leaves scope, `size:`, `model:` and shape unstated (F10); license: `PROCEDURE.md` record header and the lifecycle rule's transcript clause; D8 states them
- fixed 2026-12-07 — [Minor] D5 has no home (F11); license: D5 on the body hash; D5 names the lifecycle rule
- hit dismissed 2026-12-07 — no script reads D8's header keys (propagation audit); counter: records are read by the developer and the dispatcher, not by code
- signal 2026-12-07 — one diff-scoped round on D1 and D4 earns its cost; a third would not
- hit fixed 2026-12-07 — D1's whole-section read meets the shared last-round view; D1 gives the check its own view
- hit fixed 2026-12-07 — tests pin three summary lines; named under *Left to the builder*
- hit fixed 2026-12-07 — F9's license overstated the lifecycle rule; license now cites the rule's `status:` values
- hit fixed 2026-12-07 — D1's "no gate line" contradicts *Gate lines*; D1 names the exception there
- hit fixed 2026-12-07 — D1 read as if *Gate lines* already named the exception; reworded to "gains"
- hit fixed 2026-12-07 — the docstring and README count three checks; D1 names both
- hit fixed 2026-12-07 — a test pins three summary lines by position; *Left to the builder* covers it

### 2026-12-07 — architect, claude-fable-5-2, concerns (round 2, diff-scoped)

- fixed 2026-12-07 — [Minor] D1's exception misses the glossary's **Hit** and `PROCEDURE.md`; license: D1 "the hit licenses nothing … with no gate line"; D1 names both
- fixed 2026-12-07 — [Minor] no `revises:` though D1 departs from the `document-check` spec; license: lifecycle rule on `revises:`; field added
- signal 2026-12-07 — a third round does not earn its cost; the integrity audit reads the whole document anyway

Closed 2026-12-07 on the developer's word: both rounds' findings are
disposed above, and the *Approaches* sentence on the edited files was
corrected at the close.

### 2026-12-07 — fix from docs/plans/2026-12-07-review-loop-gaps-plan.md

- fixed 2026-12-07 — [Important] the per-round commit consent still says "the reviewed document"; ruling: 2026-12-07; D4 rewords the question, the convention and the setting
