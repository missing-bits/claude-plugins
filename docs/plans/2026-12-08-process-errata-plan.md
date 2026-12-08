---
ticket: none
date: 2026-12-08
status: implemented
spec: ../specs/2026-12-08-process-errata-spec.md
branch: feature/process-errata
base: develop
---

# Process errata Implementation Plan

> **For agentic workers:** execute inline with
> superpowers:executing-plans.

**Goal:** fix the errata the spec registers.

**Spec:** `docs/specs/2026-12-08-process-errata-spec.md`

Paths below are under `plugins/working-process/` unless they start with
`docs/` or `tests/`. Commits wait for the developer's word. Each text
check runs before and after its edit, with `--side`.

### Task 1: Loader keeps CRLF

**Realizes:** D8

**Files:** `scripts/load-settings.sh` (`PLAN_PROG`),
`tests/working-process/test_load_settings.py`

- [ ] Add two tests that read the file as bytes:
  - set a second key in a CRLF `settings.md`; assert
    `data.count(b"\n") == data.count(b"\r\n")`;
  - set a key, double its line, convert the file to CRLF, set it again;
    assert the key's question appears once and the same CRLF equality.
- [ ] Run `python3 -m unittest tests/working-process/test_load_settings.py`
  and record what the new tests print.
- [ ] In `PLAN_PROG`: treat the file as CRLF where any line ends in `\r`;
  end every line the program adds with `\r` then; compare a line with the
  question, and with the empty string, without its `\r`. Kept lines stay
  verbatim. Update the comment above the program.
- [ ] Run the same command; all pass.

### Task 2: Rule and skill text

**Realizes:** D1, D2, D3, D4, D5, D6, D7

- [ ] D1, `skills/review-loop/PROCEDURE.md`, after the `size:` sentences
  of the dispatch record: "A verdict record on a document also carries
  one `propagation-gate:` line for each summary line the gate's Document
  checks printed, or one saying why they did not run." In
  `docs/domain/glossary.md`, **Dispatch record**, add the gate's summary
  lines to the header list. In
  `docs/domain/adr/0005-review-loop-rule-reasons.md`, under *Dispatch and
  relay*: the value is the scripts' own output because a bare "passed"
  can be written without running them.
- [ ] D2, same procedure, *The audit pair at the consumption gate*: "The
  brief confirms" becomes "Every integrity audit's brief, a pair's or
  not, confirms".
- [ ] D3, same procedure, after "the session reports it and changes
  nothing.": "The loop never bypasses a hook; a commit a hook refuses is
  reported, not forced."
- [ ] D4, `rules/spec-plan-lifecycle.md`: replace "where the annotation —
  or the developer's adjudication — is written citing that standing
  decision." with "where the annotation is written citing that standing
  decision, while a `blocking` verdict still waits for the developer's
  adjudication, which the status does not supply."
- [ ] D5, `rules/workflow.md`: replace "A change may skip the document
  when it sits inside … ownership of state." with "Skipping the document
  is the developer's answer to the offer, never the session's; the
  session may say a change can skip it when it sits inside boundaries and
  contracts already settled and leaves the implementer no new
  responsibility split, placement, or ownership of state."
- [ ] D6, `rules/workflow.md`, before "Dispatching a consultation": "Both
  personas are consulted where the question concerns boundaries,
  contracts or state. Any other question goes to one of them — the
  architect for shape, the system designer for mechanics — or to the
  developer."
- [ ] D7: in `skills/process-setup/SKILL.md` drop "this is the first
  run:" from the `no settings directory` sentence, and make the preview
  list read "the file, the line it would insert, replace or leave
  unchanged, the duplicate lines it would remove, the files it would
  create or append to, the `error:` lines, and the note"; in
  `rules/process-settings.md` "the option is withheld" becomes "that
  answer is withheld"; in `rules/process-artifacts.md` "The third is
  declared:" becomes "The third signal is declared rather than visible:".
- [ ] Check each edit, from the plugin directory:

```bash
c() { wp-phrase-check "$1" --phrase "$2" --before "$3" --after "$4" --side "$S"; }
c skills/review-loop/PROCEDURE.md 'propagation-gate:' 0 1
c skills/review-loop/PROCEDURE.md "Every integrity audit's brief" 0 1
c skills/review-loop/PROCEDURE.md 'never bypasses a hook' 0 1
c rules/spec-plan-lifecycle.md "or the developer's adjudication — is written" 1 0
c rules/workflow.md 'A change may skip the document' 1 0
c rules/workflow.md "Skipping the document is the developer's answer" 0 1
c rules/workflow.md 'Both personas are consulted where' 0 1
c skills/process-setup/SKILL.md 'this is the first run' 1 0
c skills/process-setup/SKILL.md 'leave unchanged' 0 1
c rules/process-settings.md 'the option is withheld' 1 0
c rules/process-artifacts.md 'The third is declared' 1 0
```

### Task 3: Close

**Defers:** none

- [ ] Add one `## Unreleased` entry to `CHANGELOG.md`.
- [ ] `python3 -m unittest discover -s tests/working-process -p 'test_*.py'`
  passes; `claude plugin validate .` passes.
- [ ] A fresh-context reviewer reads the diff against the spec.
