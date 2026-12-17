# working-process

Tech-agnostic tooling for a spec-driven working process on top of the
`superpowers` plugin:

idea → brainstorming (design spec) → grilling-session → architect
review → technical design (when the repository has code) → integrity
audit → writing-plans (plan) → plan-adversary →
implementation → code review — with a propagation gate (the Document
checks, then the propagation audit) gating every verdict dispatch and
the integrity audit itself.

## Components

- **`grilling-session` skill** — stress-tests a spec (the primary
  target), plan, or raw idea against the project's domain glossary
  (`docs/domain/glossary.md`), sharpens terminology, and records
  decisions as ADRs. Triggers: "grill me" / "grilling session".
- **`architect` agent** — formal design-quality review of a grilled spec
  or any judged document dispatched standalone; verdict
  `LGTM | concerns | blocking`, stamped into the reviewed document's
  `architect:` frontmatter field by the dispatcher. Dispatched in the
  background on the most capable available model; the verdict arrives
  as a task notification and is stamped after the dispatcher relays
  the report. A round that trips over integrity-class textual defects —
  a contradiction between two sections, a count adrift from its list, a
  reference that drifted from what it names — notes the class in one
  line and leaves the enumeration to the integrity audit.
- **`architect-session` skill** — the same persona as an interactive
  in-session consultation: no verdict, no stamping; hands off to a
  grilling-session or an `architect` dispatch. Triggers: "ask the
  architect" / "architect session".
- **`architect-consult` agent** — the architect as a one-shot
  consultation from a fresh, isolated context: one briefing in, one
  contribution out, no verdict, nothing stamped. Dispatched as a named
  background agent on the most capable available model. Triggers:
  "second opinion from the architect" / "consult the architect from a
  clean context".
- **`system-designer-consult` agent** — the system designer persona
  (parts, contracts, state, behaviour under load, observability,
  technology choice) as the same kind of one-shot consultation.
  Triggers: "second opinion from the system designer" / "consult the
  designer from a clean context".
- **`system-designer-session` skill** — the system designer as an
  interactive in-session consultation; hands off to a grilling-session,
  a `system-designer-consult` dispatch (assembling its briefing), or an
  `architect` dispatch. Triggers: "ask the designer" / "system designer
  session".
- **`plan-adversary` agent** — adversarial review of implementation
  plans (plans only; handed a judged document it declines toward the
  `architect` agent). Generic failure-mode dimensions live here; domain
  specifics
  come from `*-plan-review` checklist skills. Where a design spec keeps
  a decision register, it also judges whether the tasks citing each
  decision realize it in full. Dispatched in the background, scaled to
  the plan's size and risk; the verdict arrives as a task notification
  and is stamped after relay.
- **`propagation-auditor` agent** — the mechanical audit of a design
  spec, a technical design or a plan: it parses every changed interface
  to enumerate its consumers,
  diffs every prescribed block against the file it targets — a landed
  change against what shipped, a promised one against the anchor its
  edit needs — re-derives every counter, runs the document's own
  verification commands, and checks the table-relation names
  `wp-document-check` leaves not checked. The dispatcher runs
  `wp-document-check` and `wp-decision-coverage` first and disposes of
  their hits, so decision coverage, the table relations a parse
  settles and `open` Disposition lines are not the auditor's, and nothing from the scripts
  reaches its brief. Its unit is the hit: located,
  binary, and carrying the derivation that produced it. A clean report
  ends in `CLEAN`. It grades
  nothing, ends in no verdict, and stamps nothing. Dispatched in the
  background on the tier the project's
  `dispatch.propagation-auditor-tier` resolves to — the cheapest
  available family unless the project sets another — because every
  duty is procedural; the workflow gates every verdict-agent dispatch
  and every
  integrity audit on a passing gate — no confirmed hit outstanding — and
  offers the same audit at authoring time after any multi-site edit,
  where the scripts run whether or not it is accepted.
- **`integrity-auditor` agent** — the judgment audit of a churned
  document, read on a fresh context: the document against itself, then
  the document as an implementer who must build from that text and
  whatever was audited with it.
  It reports defects, each proved by two located quotes, beside a ranked
  list of the questions an implementer would have to ask; it grades
  nothing and ends in no verdict. Dispatched in the background on the
  most capable available tier, and offered at a spec's consumption gate
  before the plan is written. Once its dispositions land, the dispatcher
  records the run in the spec's `integrity:` field.
- **`process-status` skill** — reports what the process left unfinished
  in the current repo: a pending grilling, an unresolved verdict, an
  unfinished review-loop ledger (an `open` or `held` disposition line,
  counted only inside a `## Review rounds` section), a re-review nobody
  ran, a stamp outside the top level of a frontmatter block. Runs the
  Unfinished-work list its reference file
  publishes and fires none of
  the offers those classes name. Triggers: "what is unfinished" /
  "process status".
- **`review-loop` skill** — holds the dispatcher's procedure and the
  ledger grammar as two reference files. Read before a verdict dispatch,
  at a consumption gate, before a `status` move and before writing a
  ledger line. It dispatches nothing.
- **`process-setup` skill** — collects a project's standing process
  answers in one sitting: shows the effective settings, asks about the
  unset keys, migrates `CLAUDE.md` notes and directory signals as
  candidates, and records every answer through the settings loader.
  Triggers: "process setup" / "set up the process settings".
- **`sync-rules` skill** — installs, updates, and uninstalls the rule
  files shipped by plugins of this marketplace (Rules payloads); see the
  "Process rules" section.
- **`wp-phrase-check` command** — a plan's verification check over
  text. It counts a phrase after joining lines, collapsing whitespace,
  ignoring case and dropping list and quote markers, verifies the count
  against the number its side expects, and fails a check that could
  not show its step did anything.
- **`wp-document-check` command** — the Document checks the propagation
  gate runs before the auditor: internal references and citations on a
  design spec, a technical design or a plan, table closure on a
  technical design, and undisposed `open` lines in the disposition ledger. It prints its hits, then one `document-check:`
  summary line per check, and counts what it cannot settle as not
  checked.
- **`wp-decision-coverage` command** — derives a plan's decision
  coverage from its design specs' decision registers, or checks a
  design spec's register, and prints the hits and one
  `decision-coverage:` block per spec. The dispatcher runs it at the
  propagation gate on a plan or a design spec.

The three commands ship in `bin/`, which Claude Code puts on the Bash
tool's `PATH` while the plugin is enabled. Each is one launcher that
runs the script of its name in `scripts/`.

Each persona is single-sourced in its file at the plugin root —
[ARCHITECT_PERSONA.md](./ARCHITECT_PERSONA.md) and
[SYSTEM_DESIGNER_PERSONA.md](./SYSTEM_DESIGNER_PERSONA.md) — with the
shared duties, the persona boundary, the reviewers' cost discipline and
the consultation contract held once in [PERSONA_COMMON.md](./PERSONA_COMMON.md). `plan-adversary`
sources its standing duties from the same shared file without being a
persona; the two `*-auditor` agents inherit neither persona nor standing
duties and carry what they need in their own files. Every component
reads `docs/domain/glossary.md` and `docs/domain/adr/` first, when they
exist, so it speaks the project's language from its first message.

## Requirements

- Claude Code ≥ 2.1.207 (verified — rules distribution needs subdirectory
  rules loading; the skills and agents alone work on ≥ 2.1.143).
- Claude Code itself, not claude.ai or Cowork: the plugin ships a
  top-level `bin/`, and a plugin that has one does not install there.
- The `superpowers` plugin — declared as a dependency and installed
  automatically alongside this plugin.
- Optional companion: the `elements-of-style` plugin. When its
  `writing-clearly-and-concisely` skill is present, the process rules
  route prose artifacts under `docs/` through it; without it nothing
  changes. Not a dependency — install it yourself:

      /plugin marketplace add obra/superpowers-marketplace
      /plugin install elements-of-style@superpowers-marketplace

- Python 3.9 or later, standard library only. `wp-phrase-check`,
  `wp-document-check` and `wp-decision-coverage` find it as `python3`,
  `python` or `py -3`, in that order, and confirm each by its version.
  Where none is found, the propagation gate stops and the developer
  decides.

## Extending with a domain checklist

Ship a skill named `<domain>-plan-review` in your domain plugin. Its
description starts with `Plan-review checklist for <domain>` and ends
with `invoked by the plan-adversary agent`. plan-adversary discovers the
skill by name and walks its dimensions whenever a reviewed plan touches
that domain — e.g. a `salesforce-plan-review` skill for Salesforce
projects. Domains without a checklist get the generic dimensions only.

## Frontmatter process fields

Stamped only in documents that open with a YAML frontmatter block
containing a `status` field:

| Field | Values | Meaning |
|---|---|---|
| `status` | `draft → approved → implemented` | document lifecycle |
| `grilled` | `grilling` \| ISO date | session open / all outcomes applied |
| `architect` | `LGTM` \| `concerns` \| `blocking` | latest architect verdict |
| `adversary` | `LGTM` \| `concerns` \| `blocking` | latest plan-adversary verdict |
| `architect-fallback` / `adversary-fallback` | `<model> (degraded <date>)` \| `<model> (chosen <date>)` \| `…, waived <date>` | verdict produced below the prescribed tier (`degraded` = unchosen, `chosen` = deliberate); re-review pending until re-reviewed or waived |
| `integrity` | `<ISO date> (sha: <short-hash>[; with: <file>@<short-hash>])` | last integrity audit — the date for the reader, the body hash for the check; the dispatcher writes it once the audit's dispositions land, and a judged document's consumption gate recomputes the hash of every document the stamp names to decide whether the stamp still holds; where a design spec names a technical design the two are audited as one target — an audit pair — and one stamp on the design spec records both |

A round ending in `concerns` or `blocking` records its findings in the
document body. Concerns later resolved without a fresh round keep the
verdict and gain a resolution date — `concerns (resolved 2026-07-16)` —
plus a body note saying what resolved them.

Finding unfinished work is one command per class, published as the
`## Unfinished-work list` section of the `process-status` skill's
`UNFINISHED-WORK.md` — the exact anchors live there, and the `process-status` skill runs them. The tail
anchors are exact, so a resolved-concern annotation drops out of the
match by design.

## Decision register

A design spec that sets `decisions: registered` carries a `## Decisions`
section listing, under stable identifiers (`D3`, `D4.1`), every
decision that needs realization. A plan descending from it marks each
task with `**Realizes:**` — the identifiers it realizes, or `none` —
and records deferrals and predecessor plans in a `## Deferrals and
predecessors` section. `wp-decision-coverage`, which the dispatcher
runs at the propagation gate, derives the decision coverage from the
two lists, the plan-adversary judges whether the
citing tasks realize their decisions, and the integrity auditor checks
that the register lists every decision the spec makes. A spec without
the field is reported as not checked. The grammar lives in the
spec-plan-lifecycle rule.

## Model selection

The architect is dispatched on the most capable available model; the
plan-adversary on a model scaled to the plan's size and risk — most
capable for complex or risky plans, one family below for small
mechanical ones. Consultations (the `*-consult` agents) dispatch on the most capable
available model; like the verdict agents, they run as named background
agents — consultations return no verdict, so the fallback machinery
below never applies to them. The model is always named explicitly at
dispatch, and reviews never dispatch on the cheapest available family.
A dispatch refused on the dispatched model's cap offers a one-family
drop (once) or waiting for the reset; a verdict produced below the
prescribed tier gets a fallback record and a re-review offer — grammar
and lifecycle in the spec-plan-lifecycle rule. Every agent
self-reports the family of the model it ran on, and the dispatcher
checks it before relying on the run; the exact model, and the tokens the dispatch
record carries, come from the agent's transcript.

An audit is not a review, and that floor governs reviews alone: the
`propagation-auditor` dispatches on the tier the project's
`dispatch.propagation-auditor-tier` resolves to — `cheapest`, `mid` or
`most-capable`, the first unless the project sets another, since every
duty it walks is procedural; the workflow rule carries the table — and
the `integrity-auditor` on the most capable available tier, each named
like any other dispatch.
Both audits end in no verdict, so the fallback machinery leaves them
out as well, and both reports open with a model self-report the
dispatcher checks before relying on the run: a mismatched propagation
run earns no reliance, a below-tier integrity run no stamp.

The dispatcher's half of all this lives in the plugin's `review-loop`
skill and Rules payload — the verdict agents' relay-then-stamp sequence
in the skill, the two audit offers in the workflow rule, the
`integrity:` stamp and its recompute-and-compare gate in the
spec-plan-lifecycle rule. After a plugin update, run a rules
re-sync so the installed rules match the agents; until then the
previously installed rules still carry the older record-the-verdict
obligation and make neither audit offer, so no round is lost and the
new gates merely stay silent.

## Process rules

The plugin ships nine rule files in `rules/` — the preferred workflow
(always loaded once installed), the process settings
(`process-settings.md`, always loaded: the settings files, their
grammar, the block and how a key is read), frontmatter and lifecycle
for judged documents and plans, what a technical design must contain
(`technical-design.md`, loaded while one is open), Process directory
conventions, ticket frontmatter, the propagation duties keyed by the
edit that triggers them (`propagation-duties.md`, loaded while a design
spec, technical design, plan or domain document is open), the
recurring defect classes a plan's author reads (`plan-authoring.md`,
loaded while a plan is open), and the
review-report contract (`review-reports.md`: where a code-review run
writes its Review report and what shape it takes; domain review skills
locate the installed contract via its contract probe — the
project-level then user-level install path, in that order). Claude Code
does not load plugin rules by itself: install them with the
`working-process:sync-rules` skill.

- **Two targets**: user level (`~/.claude/rules/`, recommended — one
  install per machine) or project level (`.claude/rules/`, per-repo
  adoption; committed rules also work for teammates without the plugin).
- **Updates**: a SessionStart hook compares content hashes and leaves a
  one-line note when the installed rules differ from the plugin's
  current ones; run sync-rules to review. Locally modified files are
  never overwritten silently.
- **Uninstalling the plugin**: run sync-rules uninstall FIRST — the
  plugin gets no signal on its own removal, and rule sets left behind
  lose their update detection.
- **Other plugins**: any plugin of this marketplace can ship a `rules/`
  directory; this plugin's engine discovers, installs, and updates those
  payloads the same way.
- **Requirements**: Claude Code with rules support incl. subdirectories
  (verified on 2.1.207); `jq` only for payloads of other plugins.

### Reducing permission prompts

sync-rules shells out to the plugin's scripts, the `claude` CLI, and
`cp`/`mkdir` into the rules target — each prompts for permission unless
allowed. Bash permission rules match the literal command text with `*`
wildcards allowed at any position (no `~` or variable expansion), which
permits a machine-independent form. Recommended entries — in
`~/.claude/settings.json` for yourself, or committed to a project's
`.claude/settings.json` for the whole team (they work unchanged on every
machine, and project-scoped plugin installs live under the same
per-user cache path):

```json
"permissions": {
  "allow": [
    "Bash(claude plugin list *)",
    "Bash(*/.claude/plugins/cache/missing-bits/*)",
    "Bash(*/.claude/plugins/cache/claude-plugins-official/superpowers/*)",
    "Bash(wp-document-check *)",
    "Bash(wp-decision-coverage *)",
    "Bash(wp-phrase-check *)"
  ]
}
```

The second entry covers every script any plugin of this marketplace
ships when called by path; the bare `wp-` commands need the last three
entries, since a session asks for each one unless an allow entry names
it. Drop the `missing-bits/` segment to cover all marketplaces. The
third covers the scripts bundled with superpowers — the required
dependency, whose process skills (plan execution, review packaging)
shell out the same way. The drift hook itself runs as a plugin hook and
needs no allow entry.

## Process settings

Standing answers — a directory's mode, the review loop's autonomy and
per-round commits, persona consultation, the technical-design offer,
the `.docs` branch merge, the propagation audit's tier — live in
`.working-process/settings.md` (the team's, committed) and
`.working-process/settings.local.md` (one person's, ignored by the
directory's own `.gitignore`), as `key: value` lines. The key registry
`SETTINGS_REGISTRY.md` at the plugin root defines every key. A second
SessionStart hook runs `scripts/load-settings.sh`, which emits every
key's effective value and source as one block the rules read; the same
script offers `--print`, `--validate --scope team|personal <file>`,
`--set <key> <value>` and `--set --dry-run <key> <value>`, and owns
every write. Set the answers in one sitting with the `process-setup`
skill, or record one as you answer its question — "yes, and record".
The block is plain standard output, capped at 4 KB in the hook and
uncapped under `--print`; the main checkout's personal file is written,
and read unless the worktree holds its own, which is read instead and
shadows it.

## Process directories

This plugin creates three directories in a project repo:
`docs/domain/` (glossary + ADRs), `docs/technical-designs/` (technical
designs, written when a project accepts the offer) and
`docs/code-review/` (Review reports — one per
code-review run, shape defined by the review-reports rule). On first
creation the developer is asked whether the directory should be
git-ignored (a `.gitignore` containing exactly `*`) or committed —
unless `dir.default` or the directory's own exception key settles it,
in which case nothing is asked; an existing directory's state is
respected without asking, and one contradicting the key is reported.
A tracked-mode
`docs/code-review/` additionally carries a `.gitignore` with `local-*`
— the local pocket for reports the developer keeps out of git.

With `ticket.root` set, the ticket root (a directory the project names)
holds one ticket directory per ticket. A ticket's design spec,
technical design and plan go to its ticket directory, and so does a
review report whose ticket the branch name gives, in `code-review/`
beside them.

## Project memory

The in-repo Project memory store ships as its own plugin, `project-memory`
— a Rules payload this plugin's engine installs and updates like any
other. When its rules are installed alongside these, `docs/memory/` (Team
memory) counts as a Process directory and memory entries follow the
`ticket` conventions above.
