# claude-plugins — domain glossary

Missing Bits marketplace of Claude Code plugins; its domain is the working
process the plugins support and the marketplace machinery that ships them.

## Language

**Process directory**:
A directory the working process creates in a project repo to hold work
artifacts (e.g. `docs/domain/`, `docs/specs/`, `docs/plans/`). Deliberately
narrow: configuration directories the process may also create (such as
`.claude/rules/` during a project-level rules install) are not Process
directories — their install questions are their own, defined where the
install is specified. A ticket root and its ticket directories are not
Process directories either.
_Avoid_: artifact folder

**Ticket root**:
The directory under `docs/` that a project names in the `ticket.root`
settings key, which holds the ticket directories. The
process asks no mode question for it and writes no `.gitignore` there;
what the project's own ignore rules exclude inside it, the process
respects and may still use.
_Avoid_: tickets folder, jira directory

**Ticket directory**:
The directory one level below the ticket root that holds one ticket's
work — its process documents, code-review reports and companion
documents — named `<prefix>-<topic>` by the ticket's key. One ticket has
exactly one.
_Avoid_: ticket folder, ticket workspace

**Companion document**:
A file in a ticket directory that is not a process document or a review
report — an analysis, a brief, a runbook, a data file. It needs no
process frontmatter, may carry its own, and the process leaves it
untouched.
_Avoid_: supporting document, attachment, ticket document

**First-create question**:
The question — ignored mode or tracked mode — asked when a process
directory is created for the first time, or exists with no prior
decision: neither an observable signal (a `.gitignore` containing
exactly `*`, a git-tracked file), nor a `dir.*` **Settings key**, nor
an explicit project instruction declaring the mode (e.g. a CLAUDE.md
note). Never asked when any of these signals is present; an observable
signal that contradicts a settings key is reported and the developer
asked which stands. A declared ignored mode is materialized by whoever
first acts on it — writing the `*` `.gitignore` — making the decision
observable; a declared tracked mode becomes observable with the first
committed file.
_Avoid_: self-ignore

**Ignored mode**:
A process directory with a `.gitignore` containing exactly `*`; its
contents stay out of the repo's git status. A `.gitignore` with any
other content (e.g. a local pocket's `local-*`) does not signal ignored
mode.

**Tracked mode**:
A process directory whose files are committed; detected by any git-tracked
file under it.

**Standing answer**:
An answer to a process question that is a stable property of a project
or a person — a directory's mode, loop autonomy consent, the
technical-design offer — rather than of one document or one session.
Recorded as a **Settings line**; a session-scoped answer ("not in this
session") is never one.
_Avoid_: preference, config

**Settings key**:
A dotted name defined in the **Key registry** (`review.autonomy`,
`dir.docs/specs`), carrying one scope: a **Team key** or a **Personal
key**.
_Avoid_: option, flag

**Team key**:
A settings key decided by the team file, `.working-process/settings.md`.
A line for it in the personal file is ignored.
_Avoid_: shared setting

**Personal key**:
A settings key decided by one person's file,
`.working-process/settings.local.md`. A line for it in the team file is
a suggestion — it proposes a default answer and never grants consent.
_Avoid_: private setting

**Settings line**:
A `key: value` line at the start of a line, outside a fence, in a
settings file; every line shaped like one is validated. Distinct from a
declaration, which is a prose note in `CLAUDE.md` that a standing answer
may still be migrated from.
_Avoid_: declaration (for a settings line)

**Key registry**:
The one definition of every settings key in the working-process plugin
— scope, values, default, reading files, question. The loader, the
`process-setup` skill and the rules keep no second definition of a key.
_Avoid_: schema, key list

**Settings block**:
What the settings loader emits at session start: every registered key
with its effective value and source, plus warnings. A block marked
incomplete is not trusted.
_Avoid_: settings dump, config context

**Contract probe**:
The ordered path check a domain review skill — or a dispatching
review command, pre-dispatch — runs to find the installed
report contract: `<project>/.claude/rules/working-process/review-reports.md`,
then `$HOME/.claude/rules/working-process/review-reports.md` — first hit
wins, mirroring the Rules engine's project-over-user conflict rule. Part
of the review-reports contract: the paths may not drift independently.
_Avoid_: discovery, probe (unqualified)

**Store probe**:
The existence check a plugin other than project-memory runs to decide
whether the reviewed project keeps a Project-memory part: one test per
part, on the part's directory (`docs/memory/`, `.claude/memory/`) — never
on a file inside it. Three surfaces run it (the review-reports
Candidate-gap park offer and the two standards code-review restatements).
Distinct from the Contract probe, which finds the installed report
contract; the unqualified word stays banned there.
_Avoid_: index check, store check

**Review report**:
The single persistent document one code-review run writes under
`docs/code-review/` of the reviewed project, or under a ticket
directory's `code-review/` — one run, one report,
written by the run's owner. Shape defined by the review-reports rule's
contract; a domain plugin's inline fallback is a strict subset of it,
never a different shape.
_Avoid_: review output, report file

**Finding**:
One graded problem a review round reports, cited with evidence — in a
design review (`architect`, `plan-adversary`) that is all it is. In a
Review report it additionally takes the counted shape the review-reports
contract defines: one violation class in one file, or at project level
when no existing file carries the violation — for tagged rules the rule
id names the class; for a Candidate gap the class is the one its offer
names. Its body enumerates every violating site — line numbers, or the
domain's stable key where lines do not apply. Cites exactly one rule id
(or `rule: none`); its severity is the cited rule's (a Candidate gap's
comes from the Authoring rubric). A finding with any site unfixed counts
as remaining in a rerun. Never what a Consultation returns — that is a
Contribution.
_Avoid_: issue, violation (as a name for the unit)

**Standards plugin**:
A domain plugin of this marketplace encoding coding standards for one
technology: area skills, a review stack that writes Review reports,
optionally a `*-plan-review` checklist and a Rules payload. A report's
`standards:` field names the standards plugin(s) the run reviewed
against.
_Avoid_: standards stack, domain-standards plugin

**Standalone install**:
A marketplace plugin used without working-process: its skills still load and
run, while anything depending on the working-process rules or Rules engine is
absent or degrades to the plugin's conditional-reference fallbacks (for a
standards plugin, review reports fall back to the inline subset and the
contract probe finds nothing). `solo` is NOT this — it is the run-owner mode
of a review run.
_Avoid_: solo install, solo profile

**Rules engine**:
The rules-distribution mechanism living in the working-process plugin: the
`sync-rules` skill, the drift hook, and their shared scripts. One engine
serves every Rules payload of the marketplace — payload plugins never copy
the mechanism.

**Rules payload**:
The `rules/` directory a plugin of this marketplace ships for distribution
by the Rules engine; installed into its own namespace,
`rules/<plugin-name>/`, next to a manifest. A plugin shipping one is a
payload plugin.
_Avoid_: rules plugin

**Drift**:
A mismatch between a Rules payload's current upstream content and the
state recorded at the last completed sync (the manifest's `rulesetHash`).
Detected by the drift hook, resolved by the `sync-rules` skill. Always a
content-hash comparison, never a plugin-version comparison.
_Avoid_: outdated rules

**Orphan**:
An installed rule set whose source plugin is no longer installed (or,
for a user-scope source, is disabled — a project-scoped source elsewhere
reports a contextual `enabled: false` and still counts as present);
detected during `sync-rules` state discovery, offered for removal or
adoption as the developer's own.

**Severity**:
The grading value a review finding carries: `critical | important |
minor`, fixed per rule in its rule tag and read off by the reviewer —
never judged per finding wherever a tag exists; a Candidate gap, having
no tag, is graded by the Authoring rubric. The value is canonical as a
word and its casing follows the syntax it sits in — lower case as a rule
tag's field value (`severity: minor`), capitalized in the ledger's
bracket slot (`[Minor]`). The collective noun is
"severity level" — never "tier", which stays reserved for the
model-capability ladder.
_Avoid_: severity tier

**Origin**:
The documents a review finding traces to, as a list naming one or more
of the process's document classes — named by the reviewer that found it
rather than derived at triage. A finding originating in a judged
document — a design spec or a technical design — is held unless a
written decision licenses the edit, since editing one from inside a
plan review is design work.
_Avoid_: owner (for a document), source, `both`

**Rule tag**:
The inline parenthesized annotation at a rule's (or sub-rule's)
definition site carrying its identity and grade:
`(id: <rule-id>; severity: critical|important|minor[; kind:
defect|hardening]; source: <source>)` — `kind` required exactly when
severity is critical, and the rule id backtick-wrapped inside the tag.
The single source of truth for severity; no roll-up section may
restate it.
_Avoid_: inline tag (unqualified), severity row

**Kind**:
The orthogonal facet on critical-severity rules: `defect` (a genuine
runtime/live-risk failure) or `hardening` (a standards-mandated
protection graded critical by house policy). A property of the rule,
assigned at authoring time — never judged per finding wherever a tag
exists; a critical Candidate gap is always `defect` (no standard exists
to mandate a hardening).
_Avoid_: runtime/hardening split, criticality class

**Authoring rubric**:
The severity guidance used when writing or editing a rule (and when
grading a Candidate gap). Canonical text lives in the repo authoring
rule and appears verbatim in exactly three other places — the
review-reports contract and the two code-review skills' standalone
fallbacks — never restated beyond those (including here). Lives at
authoring time; a reviewer never uses it to overrule a Rule tag.
_Avoid_: severity definitions, step-3 definition

**Candidate gap**:
A review finding that violates no defined rule: reported and counted
normally, cited `rule: none` (against the loaded domain skill lacking
the rule, or the standards plugin itself when no skill of the plugin
covers the concern — never asserted against a skill the run did not
read), graded by the Authoring rubric, and surfaced in the run's
reply as a candidate for a new rule — or, at a plugin-level citation, a
new skill — with offers to park it in Project memory (when a store
exists) or report it upstream, generalized. Never cited with an
invented rule id; the `rule: none` citation is the report's only
candidate-gap marker.
_Avoid_: uncited observation, unmatched finding

**Design spec**:
The judged document saying what a change must do and why — its
behaviour, its decisions and its boundaries — written before any
technical design and read next by whoever turns it into structure. Short
form: spec, which every existing sentence and the `spec:` frontmatter
field still use. A project's own document plays this part only if it
carries the decisions and boundaries the later steps read; one that
states behaviour alone is an input to a design spec rather than one.
_Avoid_: requirements document, functional spec

**Judged document**:
A document a reader who still judges it will read next — a design spec
or a technical design, each read next by the plan-writer and the
plan-adversary — as against an implementation plan, whose next reader
only executes it. The class decides which ceremonies a document owes
(ADR 0004), so the lifecycle rule branches on it rather than on a
filename; a class suffix only detects the class.
_Avoid_: design document

**Process document**:
A design spec, technical design or implementation plan — a document the
lifecycle rule governs. Under `docs/` it is recognised by its class
suffix or its class directory, and with `ticket.root` set, together
with a frontmatter `status:`; a file with the suffix alone is not one —
in a ticket directory, it is a companion document.
_Avoid_: lifecycle document, judged document (for a plan)

**Class suffix**:
The ending of a process document's file name — `-spec`, `-technical-design`
or `-plan` — that detects its class wherever the file lies.
_Avoid_: type suffix, kind suffix

**Class directory**:
One of `docs/specs/`, `docs/technical-designs/` and `docs/plans/`, the
directory a process document lives in when it has no ticket directory.
_Avoid_: type directory, document folder

**Part**:
A unit of a design with a resolvable identity, an explicit
responsibility and its exclusions, and a contract that lets its
implementation change without changing its consumers. It earns a row of
its own when leaving it out would make an implementer decide a
responsibility boundary, a contract between parts, or the ownership of
state; details that only carry out decisions already made stay inside
the part that owns them. A public method is usually a row in its part's
contracts rather than a part of its own — the construct decides nothing,
the boundary does.

**Contract**:
What a consumer of a part may rely on without reading the producer's
body — a name it resolves, a grammar it parses, a field it reads, a
pattern it discovers. Where the consumer must read that body there is no
contract but a coupling, and the technical design says so or cuts it.
Part and contract are two questions about one thing rather than
competing labels: a file may be a part, its signature a contract, and
the record it writes state.

**Technical design**:
The judged document saying what a system is made of — its parts, the
contracts between them, and the state they keep — written between the
design spec and the plan, and read next by the plan-writer.
_Avoid_: detailed design

**Audit pair**:
A design spec and the technical design it names, audited together as one
target, with one integrity record on the design spec identifying both
documents and their body hashes. Where both senses of "pair" stand close
together, write the full name — an audit pair is two documents, a pair
offer is the two-armed question a diff-scoped chain earns.
_Avoid_: pair (bare, where a pair offer is also in view), document pair

**Vocabulary gap**:
A kind of part, contract, or home of state that no domain skill
available to the author names, recorded in the technical design where it
had to be invented. Its producer is the author rather than a reviewer,
so it carries no severity and enters no report; accumulated gaps are
what decide whether a technology earns a vocabulary skill of its own.
_Avoid_: candidate gap (a review finding, graded and counted), missing
term

**Sub-rule**:
A dot-suffixed, tagged refinement of a rule whose violations grade
differently from the rule's default — its own entry under the rule's
prose, with its own absolute severity (and kind when critical). Its
identifier is the sub-id, `<group-id>.<suffix>`. A sub-rule whose
severity equals the group default is redundant and not created.
_Avoid_: sub-case, child rule, variant

**Group default**:
The severity a rule's own tag carries, applied to a finding that
violates the rule but matches none of its sub-rules. Every rule has
one — including rules with no sub-rules, where it is simply the rule's
severity.
_Avoid_: base severity, fallback severity

**Tier**:
A relative rung on the platform's current capability ladder of model
families ("most capable available", "mid"), resolved at dispatch time —
never a concrete model name. The prescribed tier is the tier the
model-selection heuristic assigns to a given dispatch.
_Avoid_: model level

**Degraded verdict**:
A review verdict produced below the prescribed tier by anything other
than the developer's deliberate choice — a cap refusal (including a
consented one-tier drop after it), a silent platform substitution, or
an under-dispatch the dispatcher did not knowingly decide. Marked by
the `(degraded <date>)` token in the `*-fallback` frontmatter field and
entitled to a re-review offer.
_Avoid_: capped verdict, lowered verdict

**Chosen verdict**:
A review verdict produced below the prescribed tier because the
developer deliberately dispatched below it, before any platform
refusal. Marked by the `(chosen <date>)` token in the `*-fallback`
field; carries the same re-review offer as a degraded verdict.
_Avoid_: voluntary degradation

**Adjudication**:
The developer's close of a `blocking` verdict without a fresh round,
written `blocking (adjudicated <date>)` in the document's frontmatter.
Closes a round; the finding-level counterpart is a Ruling.
_Avoid_: developer override, manual close

**Ruling**:
The developer's authorization of a finding's disposition, a held hit's
disposition, a plan's deferral of a registered decision, or a decision
register entry's state change, recorded by a
`ruling: <date>` clause where that record lives — dated with the
decision, never with the edit that wrote it, and on a finding's line
dated fresh or carrying an earlier ruling's date where the line folds a
re-raise against it. On a fold against a line written before the
clause existed, the date on that line's own terminal token is the
earlier ruling. It closes a finding; a held hit it authorizes closes
only once the gate has rechecked the fix. The round-level counterpart
is an Adjudication. A Stand-in's answer is not one: it is a Provisional
decision until the developer confirms it.
_Avoid_: developer decision (as the name), developer fix

**Provisional decision**:
A decision no written decision licenses, taken by someone other than
the developer — a Stand-in's answer to a held finding, or a session's
answer to a question no document settles during implementation. It
takes effect at once, is recorded on its disposition line with
`provisional: <date> (stand-in <name>)` or as a line of the
implementation's provisional list,
licenses no later fix, and reaches the developer in one provisional
batch, where it is confirmed into a Ruling or reversed.
_Avoid_: ruling (for an unconfirmed answer), proxy decision

**Stand-in**:
An agent or tool the developer names in conversation, for one session,
to answer the held findings a review round would put to them. Its
answers are Provisional decisions; during implementation it may also
answer an implementer's question. It never takes loop control, a held
gate hit, a mechanism hold, an Adjudication, a register entry's
withdrawal or deferral, or a `status` move.
_Avoid_: proxy

**Fallback**:
The model that actually produced a degraded or chosen verdict, standing
in for the prescribed tier; named (as a family alias) in the value of
the `*-fallback` frontmatter field. A dispatch at the prescribed tier —
e.g. mid tier for a small mechanical plan per the heuristic — is not a
fallback.
_Avoid_: backup model, replacement model

**Fallback record**:
The `*-fallback` frontmatter field (`architect-fallback:` /
`adversary-fallback:`): the record that a verdict was produced below
the prescribed tier — the fallback's family alias plus an agency token,
`degraded` (unchosen: forced or unnoticed) or `chosen` (deliberate). A
bare record means the re-review offer is live; a fresh prescribed-tier
round removes it (a degraded one refreshes it), a waiver annotates it.
_Avoid_: sub-tier record

**Consumption gate**:
The workflow step at which a document's review verdict is about to be
relied on as the basis of further work: for a judged document — a
design spec or a technical design — the gate precedes plan-writing; for
a plan, it precedes implementation. Five things fire or come due
there: the re-review offer on a fallback-recorded verdict, the
integrity audit offered when a document's body, or that of the
document audited with it,
no longer matches its stamp, the pair question a diff-scoped chain earns, the chain debt
itself, and the offer of a technical design. Only one ordering is fixed:
writing the technical design and applying its review dispositions
precede the joint integrity audit. The gate runs in passes where that
offer is accepted, and each pass reaches the developer in one batch —
every question answerable at that pass, never every question the gate
will ever ask.
_Avoid_: usage point

**Unfinished-work list**:
The reference file of the `process-status` skill, `UNFINISHED-WORK.md`,
holding one entry per class of unfinished process work — class name, grep command, the owner
of the next move, and optionally the entry's own match scope — and the
single definition site for which classes exist. A class that accepts
the default scope costs one edit in the list and none in the consumers
that run it. Publishing a scope of its own cost a consumer edit once, to
teach the consumers section scopes at all; every class publishing one
since trades on that lesson for free. A command's output is hits to
confirm against the entry's scope — the frontmatter block by default —
never Findings.
_Avoid_: anchor list, debt list

**Misplaced stamp**:
A process field — `grilled`, `architect`, `adversary`, `*-fallback`,
`integrity` — sitting outside the top level of a document's
frontmatter, where the stamping steps put it. One entry of the Unfinished-work list detects it,
and the value is irrelevant: a misplaced `LGTM` is as malformed as a
misplaced `concerns`.
_Avoid_: malformed stamp, nested field

**Persona**:
A role plus its duties, single-sourced in one `*_PERSONA.md` file at the
working-process plugin root and adopted by one or more persona surfaces;
two exist — architect and system designer — their shared duties and mutual
boundary held once in `PERSONA_COMMON.md`. `plan-adversary` carries its
role inline and is a reviewer, not a persona; the org user roles the
salesforce-security-model skill calls personas are a different domain
entirely.
_Avoid_: role, hat

**Persona surface**:
A component that adopts a persona and puts it to work: a verdict-bearing
agent (`architect`), a consult agent (`*-consult`), or a session skill
(`*-session`) — the architect has three, the system designer two. Short
form "surface" inside working-process material; unqualified "surface" in
the repo's own rules means something else, a document location where a
statement lives.
_Avoid_: mode, channel, entrypoint

**Audit agent**:
An agent whose report ends in no verdict and stamps nothing: it checks a
document and returns material for the dispatcher's disposition — hits
(`propagation-auditor`, the mechanical pass) or defects-with-quotes and
ranked questions (`integrity-auditor`, the judgment pass). Dispatched as
a gate before expensive work: the precondition is a disposed audit —
every hit fixed, dismissed, or closed by the developer's ruling, every
defect applied or declined — never
an empty one, and never a judgment on the design. The third dispatch category beside Verdict agent
and Consultation: an audit agent adopts no persona and its output is
never a Contribution.
_Avoid_: sweep agent, verifier

**Hit**:
The unit a mechanical check returns — an Unfinished-work list command's
match, a propagation-auditor detection, a Document check's or
`wp-decision-coverage`'s: located,
binary, never graded. Graded problems are Findings and belong to review
rounds. The two kinds part company over disposition: a propagation-gate
hit, the auditor's or a Document check's, is confirmed or dismissed by
the dispatcher and the outcome is written as a gate line,
save that the Document check's hit on an `open` Disposition line is
disposed by triaging that line, and writes no gate line,
while an Unfinished-work hit has no dismissal at all — its only
disposition is ceasing to match, when the state the command anchors is
rewritten or annotated closed. A confirmed hit of the coverage duty
whose fix needs a decision no derivation settles may be held for the
developer; its disposition stays open until that decision is recorded
and the gate rechecks the changed spec and plan.
_Avoid_: mechanical finding

**Verification check**:
A command a plan's step carries, with the result it expects, that shows
the step did what it says — a count of a phrase, a diff, a test run.
It belongs to the plan and runs at execution; a Hit is what the
process's own mechanical checks return, never this.
_Avoid_: sanity check, check (bare, where a Hit is also in view)

**Vacuous check**:
A Verification check that gives the same result before its step and
after it, so it cannot show the step did anything — including one that
passes because it examined nothing. Declaring that a step leaves a
result unchanged makes such a check intended rather than vacuous.
_Avoid_: no-op check, dead check

**Document check**:
One of the deterministic checks `wp-document-check` runs over a design
spec, a technical design or a plan — internal references and
citations on all three, table closure on a technical design alone, and `open`
Disposition lines on all three. It returns Hits,
never Findings, and reports what it could not settle as not checked. It
belongs to the gate, not to the plan: a Verification check is the
plan's own and runs at execution.
_Avoid_: check (bare, where a Hit is also in view), script check

**Disposition ledger**:
The record a review loop keeps inside the reviewed document, under one
`## Review rounds` section: what each round found and what became of it.
It carries the loop's durable state — the session, the reviewer and the
developer are all volatile. Where the loop commits per round, git
carries which lines each round changed and the ledger keeps what no diff
shows: the intent and the authorizer. Per-finding and per-hit
state is written into it, and so is one obligation the consumption gate
owns, the chain debt, because no folding derives it; loop-level state is
derived from the round headings and stored nowhere. The name comes from the terminal states
that dominate it in practice; a leading token names a state, terminal or
not.
_Avoid_: review log, findings table, round log

**Round heading**:
The record of one dispatch, opening a round's block in the
disposition ledger: date, agent, model, verdict, ordinal and
scope. Those dispatch-time fields are immutable — they say what one
reviewer was given and returned — while a later event about that round
appends after the heading's closing parenthesis, never inside it. The
loop's derived state — round count, the all-Minor signal, the
diff-scoped chain — is read by folding these. The latest round heading
is the one carrying the highest ordinal, wherever it sits in the
section: the rules prescribe no order for the blocks, and live ledgers
run both ways. Ordinals run per document and per field, and continue
across loops rather than restarting.
_Avoid_: round title, round record (for the heading alone)

**Disposition line**:
One line of the disposition ledger carrying the state of one Finding, or
of one change the developer directed mid-round, which is not a Finding
and carries no severity: its leading token is that state, its clauses
the payload. The unit the ledger's state machine acts on.
_Avoid_: finding line, ledger entry

**Gate line**:
One line of the disposition ledger carrying the state of one Hit,
written by the propagation gate. It shares the container with
disposition lines and nothing else — its own leading token, no severity,
no license.
_Avoid_: hit line, audit line

**Decision register**:
The `## Decisions` section of a design spec that sets
`decisions: registered`: one entry per decision the spec makes that
needs realization, each under a stable identifier that is never reused —
a withdrawn entry stays as a tombstone reserving it. Entries with
children are groups; their leaf entries identify the independently
realizable decisions.
_Avoid_: decision log, decision table (as the name)

**Decision coverage**:
The map from each counted identifier of a decision register — each leaf
identifier that is neither withdrawn nor deferred by the audited plan —
to the plan tasks and Global Constraints entries citing it, in the
audited plan or in an implemented predecessor its `**Follows:**` lines
name, derived by `wp-decision-coverage`, which the dispatcher runs at the propagation gate. A counted identifier nothing
cites, and a task lacking its `**Realizes:**` line where the convention
binds, are the two coverage hits.
_Avoid_: coverage (bare, for this map — the integrity audit's coverage
tell is another fact)

**Chain debt**:
The obligation a diff-scoped LGTM leaves: the document was approved with
no whole-document read at the end, so somebody must still take
responsibility for the part no round re-read — or explicitly decline to.
For a judged document the consumption gate owns it, not the loop, which
owes nothing further once it terminates; for a plan the confirming round
owns it. Discharged three ways: an integrity audit, any later
full-document round whatever its verdict, or the developer's recorded
decline. What they decline is the gate's pair offer — or, where the
document is already implemented and the gate never fired, the question
that offer would have put. Recorded as `, debt discharged <date>`
appended to that LGTM's round heading, and the record says only that it
happened and when, never how or how well. Distinct from the diff-scoped
chain itself, the round-one-plus-reviewed-waves structure the LGTM
certifies.
_Avoid_: chain accepted, chain closed, unclosed chain

**Confirming round**:
The full-document round a plan's loop owes before it may close, whenever
the latest round heading is diff-scoped — whatever path would otherwise
end the rounds. A plan already `implemented` owes none: there the round
is discharged by recorded decline without any dispatch, as the sibling
chain debt is, since completed work is not re-reviewed. It runs as the
same loop's last round, counts against the round cap like any other, and
its verdict is the one stamped; on a plan the resolution annotation and
the adjudication wait for it. It inherits the gating of whatever ended
the rounds: autonomous where autonomy still stands, the developer's to
order after a terminator that suspends it. A spec owes none: its
diff-scoped chain is discharged at the consumption gate, where a
full-document round is one arm of the pair offer.
_Avoid_: final round, closing round, full read (as the name)

**Document branch**:
The local branch a review loop's per-round commits live on, named
`<topic>.docs` — git refuses a ref nested under an existing branch, so a
suffix rather than a path segment. It carries the whole authoring phase,
a spec's rounds and its plan's alike, and the topic branch takes it at
the implementation-ready gate by fast-forward or by squash, the project's
choice. It survives that merge rather than closing with it, so the ref
marks where authoring ended and loop churn stays off any published
branch until somebody pushes it.
_Avoid_: docs branch, review branch, scratch branch

**Verdict agent**:
An agent whose report ends in a verdict the dispatcher stamps into the
reviewed document's frontmatter — `architect` and `plan-adversary`.
Orthogonal to Persona: the architect is a persona surface, the
plan-adversary a plain reviewer. Consult agents are not verdict agents —
a consultation returns a Contribution and stamps nothing.
_Avoid_: review agent (unqualified), reviewer agent

**Relay**:
The delivery of a background agent's result to the developer before any
further action on it — a verdict agent's report before its stamp (a
header carrying the verdict, the model, the counts and —
where a document was reviewed — its size and change, then
one line per finding, that list never condensed), a consultation's
Contribution digested one paragraph per focusing question. Either way it
names the Dispatch record holding the full text. The developer's
standing veto point.
_Avoid_: report back, forward (as the term)

**Dispatch record**:
The file a dispatcher writes before relaying a background agent's
result — one dispatch, one file, holding what the agent returned
verbatim under a header of date, agent, model, token usage, subject and,
where a document was reviewed, size and the propagation gate's summary
lines. Kept per
subject under `.claude/working-process/<stem>/`, git-ignored, and NOT a
Process directory — a per-checkout store under the `.claude/` config
namespace, as Private memory is a per-user one. It survives compaction,
the session's end and a branch switch, and no more: that bound is what
lets a Relay condense. Never a Review report, the counted document one
code-review run writes, and never an audit's: an audit run takes one
line in the subject's `audits.md`.
_Avoid_: dispatch log, transcript file

**Session skill**:
A skill whose content is an open-ended conversation, named `*-session` —
`architect-session`, `grilling-session`, `memory-review-session` among
them. Some are persona surfaces, some adopt no persona at all
(`grilling-session`). Unqualified "session" always means the Claude Code
conversation instead: what a session-scoped consent decision lasts for,
and what a consult agent is isolated from.
_Avoid_: session (for the skill), conversational skill

**Consultation**:
A verdict-free exchange with a persona, returning a contribution and
stamping nothing. Verdict absence is the discriminator, not the absence of
stamping — an `architect` dispatch on a bare question also stamps nothing
(no document to stamp) yet still grades, so it stays a review round.
_Avoid_: informal review, advisory review

**Contribution**:
What a consultation returns: reasoning, options, and the questions the
persona would need answered next, held attributed and substantially
verbatim in its Dispatch record and relayed from there as a digest.
Never graded and never counted — the graded, counted unit is a Finding,
which belongs to verdict-bearing reviews.
_Avoid_: consultation finding, recommendation

**Project memory**:
The in-repo, rule-loaded memory store the project-memory plugin defines, in
two parts — Team memory and Private memory — mirroring Home-dir memory's
thin-index-plus-on-demand-topic-files model, but living in the project.
Distinct from Home-dir memory, which it redirects project-scoped facts away
from. Each half is a *part* (Team memory, Private memory).
_Avoid_: project MEMORY.md, memory tier, memory layer

**Team memory**:
The committed part of Project memory, `docs/memory/`; the first-create
question applies — asked by the project-memory core rule — and it counts as a
Process directory when the working-process rules are installed. Holds
team-relevant parked ideas, cross-ticket state, and operational gotchas.

**Private memory**:
The per-user part of Project memory, `.claude/memory/`; always ignored, never
asked, and NOT a Process directory — a per-user store under the `.claude/`
config namespace, governed by the Project-memory rule.
_Avoid_: local memory

**Auto-memory**:
The harness's own memory mechanism — the notes Claude Code writes for itself,
their `MEMORY.md` index and its load budget, and the `autoMemoryDirectory` /
`autoMemoryEnabled` settings that place and disable it. The mechanism, never a
store: the store it manages by default is Home-dir memory. Project memory
borrows none of its machinery — even a Hybrid store only points the harness
at the plugin's directory.
_Avoid_: native memory, auto memory (unhyphenated)

**Home-dir memory**:
The store Auto-memory manages when no redirect points it elsewhere — one
per checkout path and per Environment, kept by default under
`~/.claude/projects/<project>/memory/`; a default, not a definition, since
`autoMemoryDirectory` may place it anywhere. The store the Project-memory
rule redirects project-scoped writes away from; it keeps cross-project and
personal facts.
_Avoid_: native memory

**Hybrid store**:
The Private memory store that is the current session's Auto-memory
directory — the opt-in redirect (`autoMemoryDirectory` pointing at
`.claude/memory/`) honored in that session and landing on the store. A property of the
session, never of the checkout: the same store may be hybrid in one
environment and plain in another. Team memory is never one — Auto-memory's
team mounts are server-backed, so a repo directory cannot join.
_Avoid_: hybrid memory, hybrid mode

**Environment**:
One filesystem view a session runs in — its own path namespace, settings
home (`~/.claude`), and trust record: the host, a dev container, a WSL
distro. The unit the redirect activates per, and the unit each Home-dir
memory store belongs to; one checkout may be visible from several
environments through different absolute paths.
_Avoid_: machine (where the path namespace is what matters)

**Idea entry**:
A Project-memory entry with the idea shape: an `idea-` filename prefix and
lifecycle frontmatter (`status` parked → spec'd | dropped, a `spec:` pointer,
`ticket`), as opposed to a plain note (the default shape, `ticket`-exempt,
recalled on demand). The prefix is the rule's selector for the lifecycle
frontmatter set.
_Avoid_: backlog item

**Archive**:
The closed-entry record of a Project-memory part — `ARCHIVE.md`, holding one
line per closed entry in a **Done** or **Dropped** section, read on demand and
never at session start. Distinct from a live entry (listed in `MEMORY.md`): a
closed entry keeps no body, only its archive line.
_Avoid_: archive folder, backlog

**Live entry**:
A Project-memory entry currently listed in `MEMORY.md` — an active note or a
`parked` idea. The only entries reachable at session start (via the index).
Opposite of an archived (closed) entry.
_Avoid_: active entry, open entry

**Close (an entry)**:
Move an entry out of `MEMORY.md` when it reaches a terminal state — Done (its
content now lives in a spec, ADR, glossary, or another artifact) or Dropped
(abandoned) — leaving a one-line Archive record. Deleting an obsolete entry is
NOT a close: it leaves no Archive line.
_Avoid_: retire, archive (verb)
