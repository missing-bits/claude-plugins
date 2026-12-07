---
ticket: none
date: 2026-12-07
status: implemented
spec: ../specs/2026-12-07-review-loop-gaps-spec.md
adversary: concerns (resolved 2026-12-07)
branch: feature/review-loop-gaps
base: develop
---

# Review-Loop Gaps Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Close the review-loop rule gaps and make an `open` ledger line stop the propagation gate.

**Architecture:** One new check, `ledger`, in `document-check.py`, with its own view of `## Review rounds`. Everything else is in-place prose in the `review-loop` references, one distributed rule, the glossary, the README and one agent card.

**Tech Stack:** Python 3.9+ standard library, `unittest`, Markdown.

**Spec:** `docs/specs/2026-12-07-review-loop-gaps-spec.md`

## Global Constraints

- No new file in the plugin, no new settings key, no new step a session can skip.
- No existing ledger is rewritten.
- All committed text is in English; a commit message is one conventional-commit line, no body, no trailer.
- No version bump; the entry goes under `## Unreleased`.
- Every verification check runs from the repository root, twice: at its task's start, before the first edit, with `--side before` in place of `--side after`, and again where the plan places it. Both runs print `PASS`.
- A quoted anchor is given unwrapped; the file may wrap it across lines.
- An anchor is found by its text, never by a line number.

## Review Focus

- An `open` line under an older round, with a later round present: a hit (Task 1).
- An indented or fenced `- open —` quoting the grammar: no hit (Task 1).
- A `- open —` list item outside `## Review rounds`: no hit (Task 1).
- A CRLF document: the hit still fires (Task 1).
- `held`, dateless `fixed` and historical `resolved` lines: no hit (Task 1).

---

### Task 1: The `ledger` check

**Files:**
- Modify: `plugins/working-process/scripts/document-check.py`
- Modify: `plugins/working-process/README.md` (the `wp-document-check` bullet)
- Modify: `plugins/working-process/agents/propagation-auditor.md` (the `description:` field)
- Modify: `docs/domain/glossary.md` (entries **Document check** and **Hit**)
- Test: `tests/working-process/test_document_check.py`, `tests/working-process/test_wp_launcher.py`

**Interfaces:**
- Produces: `check_ledger(text: str, report: Report) -> None`; `CHECKS = ("references", "citations", "table-closure", "ledger")`; summary line `document-check: ledger <n> checked, 0 not checked`.

**Realizes:** D1

- [ ] **Step 1: Write the tests**

Add to `DocumentCheck`:

```python
    LEDGER = (
        "## Notes\n\n- open — outside the section\n\n## Review rounds\n\n"
        "### Round 1\n\n- open — [Minor] old\n  - open — indented\n\n"
        "```\n- open — fenced\n```\n\n"
        "### Round 2\n\n- held — [Minor] a\n- fixed — [Minor] b\n- resolved 2026-01-01 — [minor] c\n"
        "\n## After\n\n- open — outside again\n"
    )

    def test_open_ledger_line_in_a_plan_is_hit(self):
        p = self.write("docs/plans/p.md", "---\nspec: s.md\n---\n\n## Review rounds\n\n- open — x\n")
        self.assertEqual(len(self.hits(self.run_check(p))), 1)

    def test_open_ledger_line_in_any_round_is_hit(self):
        for newline in ("\n", "\r\n"):
            r = self.run_check(self.spec(self.LEDGER, newline=newline))
            self.assertEqual(len(self.hits(r)), 1, r.stdout)
            self.assertIn(":13 ", self.hits(r)[0])
            self.assertTrue(self.hits(r)[0].endswith("check: ledger"))
            self.assertEqual(self.summary(r, "ledger"), "document-check: ledger 4 checked, 0 not checked")

    def test_ledger_check_without_a_section(self):
        r = self.run_check(self.spec("- open — a list item\n"))
        self.assertEqual(self.hits(r), [])
        self.assertEqual(self.summary(r, "ledger"), "document-check: ledger 0 checked, 0 not checked")
```

Update the existing tests that expect three summary lines:
- `test_no_frontmatter_and_unclosed_frontmatter`: `3` becomes `4`.
- `test_summary_lines_shape`: take `splitlines()[-4:]` and add `"ledger"` as the fourth name; `tail[2]` stays `table-closure`.
- `test_document_check_launcher_runs` in `test_wp_launcher.py`: `3` becomes `4`.

- [ ] **Step 2: Observe the failure**

Run: `python3 -m unittest discover -s tests/working-process -p 'test_document_check.py' 2>&1 | tail -30`
Record what the run prints. If the new tests pass, stop as blocked.

- [ ] **Step 3: Implement `check_ledger`**

Walk every line below the frontmatter and outside fenced blocks; do not reuse `body_lines`, which drops earlier rounds. A `## ` heading opens or closes the section by whether it is `## Review rounds`. Inside it, count each line matching `^- (open|held|fixed|declined|resolved) ` as checked, and report each one starting `- open —` with the claim `` `open` ledger line is undisposed ``. Add `"ledger"` last in `CHECKS`, call the check from `main` for every document kind, and change the module docstring's "three summary lines" to four, naming `ledger` last.

- [ ] **Step 4: Run the tests**

Run, with a Bash timeout of 600000 ms: `python3 -m unittest discover -s tests/working-process -p 'test_*.py' 2>&1 | tail -4`
Expected: `OK`, 162 tests.

- [ ] **Step 5: Describe the check in the three texts**

README, in the `wp-document-check` bullet, replace `and table closure on a technical design.` with:

> table closure on a technical design, and undisposed `open` lines in the disposition ledger.

Auditor card, in the `description:` field replace `so decision coverage and resolvable table relations are not this agent's` with:

> so decision coverage, resolvable table relations and open Disposition lines are not this agent's

README, in the `propagation-auditor` bullet replace `so decision coverage and the table relations a parse settles are no longer the auditor's` with:

> so decision coverage, the table relations a parse settles and `open` Disposition lines are not the auditor's

Glossary, **Document check**: replace `table closure on a technical design alone.` with:

> table closure on a technical design alone, and `open` Disposition lines on all three.

Glossary, **Hit**: after `and the outcome is written as a gate line,` the sentence continues with `while`. Insert before that `while`:

> save that the Document check's hit on an `open` Disposition line is disposed by triaging that line, and writes no gate line,

Verify:

```bash
wp-phrase-check plugins/working-process/README.md --phrase "lines in the disposition ledger" --before 0 --after 1 --side after
wp-phrase-check plugins/working-process/agents/propagation-auditor.md --phrase "open Disposition lines are not this agent's" --before 0 --after 1 --side after
wp-phrase-check plugins/working-process/README.md --phrase "are no longer the auditor's" --before 1 --after 0 --side after
wp-phrase-check plugins/working-process/README.md --phrase "table closure on a technical design." --before 1 --after 0 --side after
wp-phrase-check docs/domain/glossary.md --phrase "table closure on a technical design alone." --before 1 --after 0 --side after
wp-phrase-check plugins/working-process/scripts/document-check.py --phrase "three summary lines" --before 1 --after 0 --side after
wp-phrase-check docs/domain/glossary.md --phrase "lines on all three" --before 0 --after 1 --side after
wp-phrase-check docs/domain/glossary.md --phrase "writes no gate line" --before 0 --after 1 --side after
```

- [ ] **Step 6: Commit**

```bash
git add plugins/working-process tests/working-process docs/domain/glossary.md
git commit -m "feat(working-process): document check reports open ledger lines"
```

### Task 2: The ledger grammar

**Files:**
- Modify: `plugins/working-process/skills/review-loop/LEDGER.md`

**Interfaces:**
- Consumes: the `ledger` check's hit from Task 1.

**Realizes:** D1, D2, D3, D7

- [ ] **Step 1: D3 — one home for an outside fix**

Replace the text from `In the changed document the line goes under its latest round heading, or with the` through `so the fix opens a heading of its own:` with:

> In the changed document the line goes under its latest round heading while that document's loop is open, and otherwise — a document with no round heading included — under a heading of its own. The same placement holds for every fix that lands outside a review of the changed document, one from an implementation step or a spike included:

In the paragraph that starts `Two additions extend those shapes`, replace `the cross-document fix heading above` with `` the `fix from` heading above ``.

Further down the same paragraph as the first replacement, delete the sentence that starts `Unlike a review-licensed fix, such an edit never joins a resolution note` and ends `and this edit resolves none.`

- [ ] **Step 2: D2 — the heading and its severity**

Change the heading template to:

    ### <ISO date> — fix from <path of the reviewing document, or a short name of the implementation step or spike>

Directly below that heading template, add as its own paragraph:

> One exception holds under a `fix from` heading alone: a line no reviewer graded omits the bracket whichever of the three authorizers it carries.

- [ ] **Step 3: D7 — pasted advice**

After the sentence `Every terminal line carries exactly one authorizer.`, add in the same paragraph:

> Advice the developer pastes in from elsewhere is a `ruling:` only when the developer's own words adopt it.

- [ ] **Step 4: D1 — the gate-line exception**

In `### Gate lines`, after the paragraph ending `no command parses it.`, add:

> One hit takes no gate line: the Document check's hit on an `open` Disposition line. The dispatcher disposes of it by triaging that line under the review loop's rules; the hit licenses nothing, and the rewritten line is its record.

In the next paragraph replace `the one exception `PROCEDURE.md` makes to hits never waiting` with:

> the exception `PROCEDURE.md` makes to a gate hit never waiting

- [ ] **Step 5: Verify**

```bash
f=plugins/working-process/skills/review-loop/LEDGER.md
wp-phrase-check $f --phrase "or with the body note" --before 1 --after 0 --side after
wp-phrase-check $f --phrase "never joins a resolution note" --before 1 --after 0 --side after
wp-phrase-check $f --phrase "or a short name of the implementation step or spike" --before 0 --after 1 --side after
wp-phrase-check $f --phrase "whichever of the three authorizers it carries" --before 0 --after 1 --side after
wp-phrase-check $f --phrase "developer's own words adopt it" --before 0 --after 1 --side after
wp-phrase-check $f --phrase "One hit takes no gate line" --before 0 --after 1 --side after
wp-phrase-check $f --phrase "every fix that lands outside a review of the changed document" --before 0 --after 1 --side after
wp-phrase-check $f --phrase "the one exception" --before 1 --after 0 --side after
wp-phrase-check $f --phrase "the cross-document fix heading above" --before 1 --after 0 --side after
```

Then read the changed paragraphs once: no sentence may still point at the deleted body-note choice.

- [ ] **Step 6: Commit**

```bash
git add plugins/working-process/skills/review-loop/LEDGER.md
git commit -m "docs(working-process): close ledger grammar gaps"
```

### Task 3: The procedure, the lifecycle rule and the changelog

**Files:**
- Modify: `plugins/working-process/skills/review-loop/PROCEDURE.md`
- Modify: `plugins/working-process/rules/spec-plan-lifecycle.md`
- Modify: `plugins/working-process/CHANGELOG.md`
- Modify: `plugins/working-process/SETTINGS_REGISTRY.md` (key `review.per-round-commit`)

**Interfaces:**
- Consumes: the *Gate lines* exception from Task 2.

**Realizes:** D1, D4, D5, D6, D8, D9

- [ ] **Step 1: D8 — the record header**

Replace the text from `It goes under a header of the date,` through `than a process artefact.` with:

> It goes under a header of plain lines, not a `---` block, with the keys `date:`, `agent:`, `model:`, `subject:` and — where a document was reviewed — `size: <lines>`. `model:` carries the transcript's model, the self-report in parentheses where they differ. `size:` is the body's line count without the `## Review rounds` section, from
> `sed '1,/^---$/d' <file> | awk '/^## Review rounds/{s=1;next} /^## /{s=0} !s' | wc -l`,
> or with the `sed` stage dropped for a document without frontmatter. The header carries no `ticket`, since the record is evidence rather than a process artefact.

- [ ] **Step 2: D9 — drafts take a timestamp**

Replace `and the test is whether a document exists rather than which agent ran.` with:

> and the test is the file rather than the agent: a dispatch with no document, or on a file without a frontmatter `status:` field, takes the timestamp shape.

- [ ] **Step 3: D1 — the gate's exception**

Five edits, each on its own sentence.

Replace `fixed, dismissed, or, for a coverage hit, held` with `fixed, dismissed, or, for a coverage hit, held, and an `open` ledger line is triaged`.

Replace `apply to their hits unchanged` with `apply to their hits as above`.

Replace `so hits never wait for the developer, with one named exception, for coverage hits alone.` with:

> so a hit waits for the developer in one named exception, for coverage hits. The `ledger` check's hit on an `open` line is outside that license: it is disposed by triaging the line under *The review loop*, and takes no gate line.

Replace `No other hit, from a script or the auditor, is ever held.` with:

> No other hit, from a script or the auditor, is ever held as a hit; an `open` line's triage may end in `held`, as any finding's does.

After `Both dispositions take the gate lines `LEDGER.md` defines.`, add:

> The `open`-line hit above is the one that takes none.

- [ ] **Step 4: D6 — an audit overtaken by an edit**

After the sentence that starts `The gate passes once` (it ends `and the auditor's hits together.`), add:

> An audit whose document changed during the run does not pass the gate: its report is discarded unwritten, and the gate runs again without spending one of the episode's re-dispatches.

- [ ] **Step 5: D4 — the commit's pathspec**

In `### Per-round commits on a document branch`, after the sentence ending `together with what the session did about it.`, add:

> The commit names as its pathspec every document the round changed. Where the commit holds anything else, the session reports it and changes nothing.

Then make the consent say the same, in three places:
- in `### The review loop`, replace `may commit the reviewed document once per round.` with `may commit the documents a round changed, once per round.`;
- in the paragraph on per-round commits, replace `the loop commits the reviewed document once per round` with `the loop commits the documents a round changed, once per round`;
- in `SETTINGS_REGISTRY.md`, replace `question: May the review loop commit the reviewed document once per round?` with `question: May the review loop commit the documents a round changed, once per round?`.

- [ ] **Step 6: D5 — format before hashing**

In `spec-plan-lifecycle.md`, after the sentence ending `may substitute `sha1sum` without changing a recorded hash.`, add:

> Where a formatter or hook rewrites documents, run it before computing the hash.

- [ ] **Step 7: Changelog**

Add above the newest release heading:

```markdown
## Unreleased

- `wp-document-check` gains a fourth check, `ledger`: an `open` line
  under `## Review rounds` is a hit, disposed by triaging the line.
- The review loop's gaps close: where a fix from implementation or from
  another review is recorded, what a per-round commit names, when a
  formatter runs, what an audit overtaken by an edit is worth, when
  pasted advice is a ruling, and how a dispatch record is headed and
  named.
```

- [ ] **Step 8: Verify and commit**

```bash
p=plugins/working-process/skills/review-loop/PROCEDURE.md
wp-phrase-check $p --phrase "whether a document exists rather than which agent ran" --before 1 --after 0 --side after
wp-phrase-check $p --phrase "transcript's model" --before 0 --after 1 --side after
wp-phrase-check $p --phrase "takes the timestamp shape" --before 0 --after 1 --side after
wp-phrase-check $p --phrase "takes no gate line" --before 0 --after 1 --side after
wp-phrase-check $p --phrase "discarded unwritten" --before 0 --after 1 --side after
wp-phrase-check $p --phrase "every document the round changed" --before 0 --after 1 --side after
wp-phrase-check $p --phrase "It goes under a header of the date" --before 1 --after 0 --side after
wp-phrase-check $p --phrase "with one named exception, for coverage hits alone" --before 1 --after 0 --side after
wp-phrase-check $p --phrase "is ever held as a hit" --before 0 --after 1 --side after
wp-phrase-check $p plugins/working-process/SETTINGS_REGISTRY.md --phrase "commit the reviewed document once per round" --before 2 --after 0 --side after
wp-phrase-check $p plugins/working-process/SETTINGS_REGISTRY.md --phrase "documents a round changed, once per round" --before 0 --after 3 --side after
wp-phrase-check $p --phrase "loop commits the reviewed document" --before 1 --after 0 --side after
wp-phrase-check $p --phrase "apply to their hits unchanged" --before 1 --after 0 --side after
wp-phrase-check $p --phrase "ledger line is triaged" --before 0 --after 1 --side after
wp-phrase-check plugins/working-process/rules/spec-plan-lifecycle.md --phrase "run it before computing the hash" --before 0 --after 1 --side after
claude plugin validate . && claude plugin validate plugins/working-process
python3 -m unittest discover -s tests/working-process -p 'test_*.py' 2>&1 | tail -4
git add plugins/working-process
git commit -m "docs(working-process): close review-loop procedure gaps"
```

Expected: every check `PASS`, both validations pass, `OK`.

## Review rounds

### 2026-12-07 — plan-adversary, claude-opus-5-5, blocking (round 1, full-document)

- fixed 2026-12-07 — [Critical] D3 reaches only review-licensed fixes; license: D3 "a fix that lands outside a review"; Task 2 Step 1 widens the placement sentence
- fixed 2026-12-07 — [Important] the per-round commit consent still says "the reviewed document"; ruling: 2026-12-07; Task 3 rewords the three sites; spec D4, under its heading "fix from" this plan
- fixed 2026-12-07 — [Important] three sites still count one held-hit exception; license: D1 "disposed by triaging the line"; Tasks 2 and 3 reword them
- fixed 2026-12-07 — [Important] no before-side check run is scheduled; license: plan-authoring rule, run the check on each side; Global Constraints schedules it
- fixed 2026-12-07 — [Minor] no check asserts the replaced text is gone, D8 has no text; license: plan-authoring rule, class 1; deletion checks and D8's text added
- fixed 2026-12-07 — [Minor] the gate-line paragraph orphans "Neither"; license: D1; moved below the caption paragraph
- fixed 2026-12-07 — [Minor] D2's exception sits far from its heading; license: D2 "under that heading alone"; moved below the template
- fixed 2026-12-07 — [Minor] glossary edits miss the term Disposition line; license: glossary "Disposition line"; term used
- fixed 2026-12-07 — [Minor] the auditor note sits in an unrelated section; license: D1 "the `propagation-auditor` card … say so"; card description and README auditor bullet instead
- fixed 2026-12-07 — [Minor] the fixture cannot catch a missing section close or a kind-only call; license: D1 "under `## Review rounds`"; two test cases added
- fixed 2026-12-07 — [Minor] the full suite outlasts the default timeout; license: plan-authoring rule, class 1; narrower run and explicit timeout
- hit dismissed 2026-12-07 — six quoted anchors wrap across lines (propagation audit); counter: each occurs exactly once with whitespace collapsed, and no step replaces bytes mechanically
- signal 2026-12-07 — one more full-document round earns its cost; a third would not
- hit fixed 2026-12-07 — Task 3 Step 3's replacement removed the anchor of its own insert; merged into one replacement

### 2026-12-07 — plan-adversary, claude-opus-5-5, concerns (round 2, full-document)

- fixed 2026-12-07 — [Minor] two gate sentences still treat every script hit alike; license: D1 "the propagation gate in `PROCEDURE.md` … gain that exception"; Task 3 Step 3 rewords both
- fixed 2026-12-07 — [Minor] Task 1's Files block names the old card section; license: Task 1 Step 5; points at `description:`
- fixed 2026-12-07 — [Minor] no check on the docstring count; license: D1 "the script's docstring say so"; check added
- fixed 2026-12-07 — [Minor] "the cross-document fix heading" misnames the heading after D3; license: D3; Task 2 renames it
- signal 2026-12-07 — another round does not earn its cost; all four are one-line edits

Closed 2026-12-07: the developer ordered this one full-document round,
and its findings are disposed above.
