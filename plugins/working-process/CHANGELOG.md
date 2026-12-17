# Changelog — working-process

Released versions of this plugin, newest first.

## 0.23.0 — 2026-12-17

- A dispatch record carries a `usage:` line: the run's input,
  cache-write, cache-read and output tokens, read from the agent's
  transcript.
- Each audit run takes one line in the subject's `audits.md`: its model,
  its confirmed and reported hits, and its tokens.
- Every agent self-reports its model's family alone. The record, the
  round heading and the relay take the exact model from the transcript.
- A dispatch's tier is counted over every family the Agent tool offers,
  never from the session's own model: a session on a lower family took
  itself for the most capable one.
- Replacing an audit run that died spends none of the gate episode's
  re-dispatches.

## 0.22.1 — 2026-12-16

- The settings key registry lists only readers inside this repository;
  python-standards and salesforce-standards, now in their own
  repositories, still read `dir.docs/code-review` and `ticket.root`.

## 0.22.0 — 2026-12-08

- The lifecycle rule, which loads with a design spec, says what the
  spec names and what belongs in the technical design.
- A verdict dispatch record carries the propagation gate's summary
  lines; every integrity audit's brief confirms its preconditions; the
  review loop never bypasses a hook; a consultation goes to both
  personas only on boundaries, contracts and state; skipping a technical
  design and adjudicating a `blocking` verdict stay the developer's; the
  settings loader keeps CRLF line endings.
- The `review-loop` references drop the arguments and history behind
  their rules, about a fifth of their words. The rules are unchanged.
- `wp-document-check` gains a fourth check, `ledger`: an `open` line
  under `## Review rounds` is a hit, disposed by triaging the line.
- The review loop's gaps close: where a fix from implementation or from
  another review is recorded, what a per-round commit names, when a
  formatter runs, what an audit overtaken by an edit is worth, when
  pasted advice is a ruling, and how a dispatch record is headed and
  named.

## 0.21.0 — 2026-12-03

- The review-reports contract counts one violation matched by two
  rules as one finding: it cites the narrower rule and names the other
  in one clause. Two distinct violations at one location still yield
  two findings.

## 0.20.0 — 2026-11-17

- The settings loader resolves all keys in one awk pass: faster session
  start and tests.
- The architect and the plan-adversary return `blocking` only on a
  Critical finding; two Important findings now give `concerns`.
- The plan-adversary grades an undelivered requirement Critical: a
  "done when" no phase delivers, an uncovered technical-design part, a
  decision realized only in part.
- The architect's Critical also covers an unmet stated requirement and
  a data-loss or security defect.
- A finding whose fix adds a mechanism names a cheaper alternative; the
  plan-adversary also names the requirement that forces it. The
  definition of a mechanism lives in `PERSONA_COMMON.md`, beside the
  rule that a design spec's non-goals are settled.
- Triage holds every fix that adds a mechanism, licensed or not, and
  recommends the smaller option.
- Dispatch records and relays carry the reviewed document's size and
  its change since the previous round.
- While drafting a design spec, the session asks for a size target,
  what is dropped, what native behaviour covers and the accepted risks.
- The developer may name a stand-in for the session. It answers held
  findings, its answers take effect at once as provisional decisions
  (`provisional: <date> (stand-in <name>)`), and the developer confirms
  or reverses them in one provisional batch at the document's next
  status move, or at a design spec's or technical design's consumption
  gate. Loop
  control, held gate hits, mechanism holds, adjudication, withdrawals,
  deferrals and status moves stay the developer's.
- Implementation-time answers no document settles are provisional too:
  written to `.claude/working-process/<stem>/provisional.md` and
  relayed in the closing report.
- Every `status` move is the developer's, or a project instruction's
  that names the move.
- A question or a stated fact licenses reading only; a request licenses
  the change it names and no further act with its own effect.
- The dispatcher checks a verdict or audit run's model against the
  model the agent's transcript records, not only its self-report; with
  no readable transcript the check is reported as unchecked.
- A verdict agent's dispatch record is extracted from the agent's
  transcript with a published `jq` command instead of being retyped.
- `system-designer-session` also opens when the workflow's
  technical-design step routes to it, not only on an explicit ask.
- A consultation's briefing leaves out the dispatcher's own
  recommendation.
- A consultation reply opens with a model self-report, backs a number
  that carries a recommendation with a measurement or marks it
  `assumed`, and mentions an absent glossary or ADR directory only
  where a judgement depended on it.
- The plan-adversary walks the domain checklists in diff-scoped rounds
  too.
- The `integrity:` stamp is read at the consumption gate alone; one
  gone stale after the plan was written owes no new audit.
- A request to verify one claim goes to the propagation-auditor, a
  scripted measurement or a consultation, never to a verdict agent.
- Wording: a full-document round "owes no confirming round", and a
  plan's loop closes on its latest round heading.
- The dispatcher's procedure — verdict dispatch, the review loop, the
  stand-in, the propagation gate, re-dispatch briefs, the terminators,
  the diff-scoped LGTM, per-round commits — leaves the workflow rule,
  and the disposition ledger leaves the lifecycle rule, for a new
  `review-loop` skill. Invoke it before a verdict dispatch, at a
  consumption gate, before a `status` move and before writing a ledger
  line. No decision changes.
- The Unfinished-work list is now a reference file of `process-status`.
- A brief for any agent dispatched on a document with a
  `## Review rounds` section carries the ledger reference's path.
- `wp-phrase-check`, a command the plugin puts on the Bash tool's
  `PATH`: a plan's verification check over text, counting a phrase
  whatever the file's wrapping, case or whitespace. Each run names its
  side, prints the expected count, the actual count and what it read,
  and fails on a mismatch, a missing or unreadable path, a run that
  read no file, or equal before and after counts not declared
  unchanged. A bash launcher finds Python 3.9 or later as `python3`,
  `python` or `py -3`.
- A new rule, `plan-authoring.md`, loaded while a plan is open: seven
  recurring defect classes, the rule that a plan prescribes observing
  a failing test and never predicts its message, and the check-writing
  rules. Plan-writing reads it before the plan's first line, and the
  plan-adversary reads the shipped copy.
- The plugin now needs Claude Code itself: with a top-level `bin/` it
  does not install on claude.ai or in Cowork.
- Run `sync-rules` after updating: the workflow and lifecycle rules
  shrink, the technical-design and propagation-duties rules name the
  scripts, and the new `plan-authoring.md` arrives through `sync-rules`.
- One launcher serves every Python script: `bin/wp-<name>` runs
  `scripts/<name>.py` under the first Python 3.9 or later it finds.
  `bin/` carries identical copies, never symlinks. The decision-coverage
  derivation moves behind it as `wp-decision-coverage`, its logic and
  output unchanged.
- `wp-document-check`, a new command: the Document checks on a design
  spec, a technical design or a plan — internal references and
  citations, a Markdown link target counting as a citation — and table
  closure on a technical design. It reports a hit only where its parse
  settles the defect and counts every other form as not checked.
- The propagation gate runs the scripts first: the dispatcher runs
  `wp-document-check` and, on a plan or a design spec,
  `wp-decision-coverage`, disposes of their hits, then dispatches the
  auditor, which no longer runs either script. The scripts run at every
  point the gate fires, the authoring-time offer included, whether or
  not the auditor is installed; a script that cannot run stops the gate
  as an ordinary error.
- The propagation auditor writes "checked, no hit" on a consumer
  enumeration only beside the command it ran and the hit count from its
  output; without them the line reads `not checked`.

## 0.19.0 — 2026-11-13

- New design specs, technical designs and plans are named
  `<prefix>-<topic>-<class>.md`: the ticket key (`ABC-123`,
  `ticket-42`) or, without a ticket, the date, then the topic and
  `spec`, `technical-design` or `plan`. Existing documents keep their
  names.
- Agent cards and the workflow rule forbid reading a credential's value
  or writing one into a command; a check that needs authentication
  nobody provided is reported as not checked.
- An opt-in team settings key, `ticket.root` (a path under `docs/`),
  moves a ticket's documents into its ticket directory. With it set, a
  new design spec, technical design or plan for a ticket goes there, a
  document's class is recognised by its file-name suffix, a document
  written without a ticket can move into a ticket directory with its
  chain, and code-review reports for a ticket go to the directory's
  `code-review/`.

## 0.18.0 — 2026-09-29

- New `technical-design` rule: a third document class between the design
  spec and the plan, saying what a thing is made of — section skeleton,
  the definitions of part, contract and state, and the closed `change`
  value set.
- The consumption gate offers the document where the repository has
  code, and runs in passes when the offer is accepted.
- A design spec and its technical design are audited as one target, with
  one `integrity:` stamp on the design spec naming both.
- `origin` on a plan-adversary finding is a list of named documents;
  `both` retires.
- The class a design spec and a technical design share is named
  `judged document` on the three agent cards that carried the old
  phrase and in the README; that phrase is retired.
- A design spec may carry a decision register: `decisions: registered`
  and a `## Decisions` section listing, under stable identifiers, every
  decision that needs realization, with `withdrawn` as its one state
  token.
- A plan descending from a registered spec marks every task with
  `**Realizes:**`, and records deferrals and predecessor plans in a
  `## Deferrals and predecessors` section.
- The propagation auditor gains two duties: decision coverage, reported
  in a `decision-coverage:` block per design spec, and table closure
  over the relations the technical-design rule declares, reported in a
  `table-closure:` line. A clean report carries those lines before
  `CLEAN`.
- A coverage hit whose fix needs a decision the spec does not make is
  held for the developer as a `hit held` gate line with three terminal
  shapes, and the Unfinished review-loop ledger command finds it.
- The plan-adversary judges whether the tasks citing a decision realize
  it in full, and the integrity auditor checks that the register lists
  every decision its spec makes.
- The propagation duties checklist gains rows for the two duties and
  the duty-2 anchor an earlier task has already rewritten.
- The decision coverage is derived by `scripts/decision-coverage.py`,
  which the auditor runs with `python3` (3.9 or later, standard library
  only), rather than by the auditor walking the steps itself.
- Run a rules re-sync after this update: the plan-adversary's `origin`
  values changed, and until the re-sync an installed workflow rule
  triages the new values by the old names. The re-sync also installs
  the decision register, the plan annotations and the held gate line,
  which the updated agents expect.
- Standing process answers get one home: `.working-process/settings.md`
  (the team's, committed) and `.working-process/settings.local.md`
  (personal, ignored by the directory's own `.gitignore`), one
  `key: value` grammar, and a key registry (`SETTINGS_REGISTRY.md`)
  defining every key's scope, values, default, readers and question.
- A second SessionStart handler, `scripts/load-settings.sh`, emits every
  key's effective value and source as one plain-text block, capped at
  4 KB; the same loader offers `--print`, `--validate` and `--set`
  (with `--dry-run`) and owns every write; the main checkout's personal
  file is written, and read unless the worktree holds its own, which is
  read instead and shadows it.
- New always-on rule `process-settings.md`: the files, the grammar, the
  block, how a key is read and when a write happens. Run a rules
  re-sync after this update to install it.
- New `process-setup` skill: shows the effective settings, asks about
  the unset keys, offers `CLAUDE.md` notes and directory signals as
  candidates, and records every answer through the loader.
- The rules read named keys instead of "the developer's own
  instructions": `consult.personas`, `review.autonomy`,
  `review.per-round-commit`, `design.technical-design-offer`,
  `docs-branch.merge`, `dispatch.propagation-auditor-tier`, and
  `dir.default` with its per-directory exceptions; a standing question
  asked in ordinary work offers "<answer>, and record".
- The propagation gate's tier is a setting: the auditor's card accepts
  the tier the dispatcher resolved, `cheapest` by default, and the
  workflow rule carries the Claude Code tier table.
- The local pocket of `docs/code-review/` fires on the resolved tracked
  mode, however it was settled.

## 0.17.0 — 2026-09-15

- A plan's review loop closes only on a full-document round: a
  diff-scoped LGTM certifies a chain, so one confirming round follows it
  and carries the stamp. The rules define which heading counts as the
  latest, widen the plan exception to the relay-then-stamp order, and
  bound what the round cap promises.
- The propagation duties ship as an author-facing rule, so an author
  meets them while writing rather than through the auditor's hits. Two
  hits on one document are reported as a shape, and the co-firing line
  states a shape rather than a judgment.
- The verdict relay opens with a header line — verdict, model
  self-report, findings by severity, decisions awaiting the developer —
  and every dispatch writes a record to `.claude/working-process/`
  before the relay. A consultation meets the same floor in its record,
  and its relay digests one paragraph per focusing question.
- The plan adversary emits each finding's origin, triage holds a
  spec-origin finding unless a written decision licenses the edit, and a
  licensed cross-document fix lands in the spec's own ledger.
- Feature work follows the published branch-naming convention,
  `feature/<ticket>-<short-name>`.
- The plugin ships this changelog.

## 0.16.0 — 2026-09-07

- A reviewer's citation is verified against what it names before it
  enters the record. A precise citation reads like verification and is
  not one, so the dispatcher checks the file, the line, and the
  identifier the report quotes.
- An audit report's body governs, never its closing token: located hits
  beside a `CLEAN` line mean the gate has not passed.
- The propagation audit parts a prescribed block from a reported one,
  and both identity surfaces name the partition.
- The integrity auditor's card states its measurements as facts rather
  than rates, and drops the threshold magnitudes.

## 0.15.0 — 2026-09-07

- Chain debt: a diff-scoped LGTM certifies a chain rather than a fresh
  whole-document read. Three paths discharge the debt — an integrity
  audit, a full-document round, or the developer's recorded decline —
  and all three write one `debt discharged` annotation.
- Errata wave one sharpens the loop: gate lines get their own shape, a
  `revises` field records what a document supersedes, and the
  terminators state what each one suspends.
- The disposition ledger gains four states and an authorizer clause, a
  clause table, and prose tolerance for the shapes earlier rounds wrote.
  Relitigation branches on the authorizer clause, and the ledger stands
  as context for a diff-scoped round.
- A reviewer's stop signal gets a ledger line, so a later session can
  cite what a round judged its leftovers to be worth.
- Per-round commits on a document branch, offered as the second clause
  of the loop's autonomy question.
- Developer contact is defined, the round cap is stated as best-effort,
  and a plan's confirming round counts against it.

## 0.14.0 — 2026-08-29

- Verdict agents run in the background: `architect` and `plan-adversary`
  return a self-describing report to a subject-keyed output, and the
  dispatcher relays before it stamps.
- Two audit agents join the family. `propagation-auditor` checks a spec
  or plan for mechanical consistency before an expensive dispatch;
  `integrity-auditor` reads a churned spec on a fresh context at the
  consumption gate. Neither grades nor stamps — a passing audit is a
  precondition for the work that follows.
- The autonomous review loop: triage by license rather than by grade, a
  disposition ledger carrying each finding's state, the `integrity:`
  stamp, and the terminators that end an unattended run.
- The new `process-status` skill reports what the process left
  unfinished in a repo, and publishes the unfinished-work list as a
  named section.
- A code review is offered after implementation, before a plan's
  `status` moves to `implemented`.
- The ticket sweep tolerates a relocated field, quotes hash-leading
  values, and bounds itself to one line.

## 0.13.0 — 2026-08-12

- The commit suggestion fires only at the implementation-ready gate.
- A Project-memory review is offered when a document reaches
  `implemented`.
- Prose under `docs/` routes through
  `elements-of-style:writing-clearly-and-concisely` when the skill is
  available.
- Store probes test the Project-memory part directories instead of the
  index filename, and the registry-file list delegates to the
  project-memory conventions rule.

## 0.12.0 — 2026-08-05

- The design personas ship as a pair: `architect-consult` and
  `system-designer-consult` return one contribution from a fresh
  context, and the `system-designer-session` skill runs the live
  counterpart. A shared persona file carries the consultation contract,
  and the workflow rule carries the dispatcher's duties.
- The workflow rule asks once per conversation whether the personas may
  be consulted as a design forms, and re-asks when compaction obscures
  the answer.
- Every persona surface resolves domain artifacts from the repo root.
- The review-reports contract names the finding unit, the citation
  rules, and background dispatch.
- The first-create question reads a declared instruction as the
  decision, and names how each mode is materialized.
- Trigger phrases across all surfaces are English.

## 0.11.0 — 2026-07-22

- The review contract owns its `rule-none` citations, labels findings by
  kind, and offers candidate gaps.

## 0.10.0 — 2026-07-22

- The project-memory rules leave this plugin for the `project-memory`
  plugin.

## 0.9.0 — 2026-07-20

- Line-less review findings sort by a stable key the domain states.

## 0.8.0 — 2026-07-20

- Project memory arrives as two rules: an always-on core rule and a
  `paths:`-scoped conventions rule. Notes are exempt from the ticket
  requirement.

## 0.7.0 — 2026-07-17

- Model selection: the workflow rule carries the tier heuristic and the
  cap protocol, both verdict agents carry the dispatch-tier directive
  and report their own model, and the lifecycle rule gains the
  `fallback` field with its re-review offer.

## 0.6.0 — 2026-07-17

- Report filenames drop the prompt text, and the process-artifacts and
  ticket-frontmatter rules cover review reports.

## 0.5.0 — 2026-07-16

- The review-reports rule.

## 0.4.0 — 2026-07-16

- Reviews record their findings, and a resolved concern carries an
  annotation.

## 0.3.0 — 2026-07-13

- The rules engine: the `sync-rules` skill installs, updates, and
  removes distributed rules, a SessionStart hook reports drift, and a
  single-writer manifest script guards the installed set.
- Four rules ship — workflow, spec-plan-lifecycle, process-artifacts,
  and ticket-frontmatter.
- The persona file becomes `ARCHITECT_PERSONA.md`.

## 0.2.0 — 2026-07-13

- The ruleset hashing script.

## 0.1.1 — 2026-07-13

- The `architect` and `plan-adversary` agents, the `architect-session`
  and `grilling-session` skills, and the plugin README.

## 0.1.0 — 2026-07-13

- The plugin manifest and the architect persona.
