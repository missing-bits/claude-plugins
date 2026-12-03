# Changelog — salesforce-standards

Released versions of this plugin, newest first.

## 0.7.0 — 2026-12-03

- `salesforce-code-review` counts one violation matched by two rules as
  one finding: it cites the narrower rule and names the other in one
  clause, following the working-process review-reports contract.

## 0.6.0 — 2026-11-13

- Agent cards forbid reading a credential's value or writing one into a
  command; a check that needs authentication nobody provided is
  reported as not checked.
- `/salesforce-review` places a ticket's report in the ticket
  directory's `code-review/` when the working-process `ticket.root` is
  set; otherwise reports stay in `docs/code-review/`.

## 0.5.0 — 2026-09-29

- `/salesforce-review` reads the settings key `dir.docs/code-review`
  from a settings block in context before asking the first-create
  question, and asks which stands when a visible signal contradicts it.

## 0.4.0 — 2026-09-15

- The new `salesforce-triggers` skill carries the rules that hold
  whatever framework a project uses, and the trigger content leaves
  `salesforce-apex`.
- A resolution protocol identifies the project's trigger framework
  before Apex is graded, and three documents describe what each one
  expects — frameworkless, base-class, and metadata-driven — with a
  comparison for choosing among them.
- The toolchain rule routes triggers and documents the declaration keys,
  naming `.claude/CLAUDE.md` among the homes a declaration may take.
- The plugin ships this changelog.

## 0.3.1 — 2026-08-12

- The store-probe restatement in the code-review skill tests the
  Project-memory part directories, matching the updated review-reports
  contract. Behavior-compatible for every store the plugin ever created.

## 0.3.0 — 2026-08-05

- The review cascade grades from the tags: a plugin-level `rule-none`,
  a justify clause, the finding unit, candidate-gap offers, and a
  standalone fallback.
- `/salesforce-review` dispatches the reviewer in the background, with
  the first-create check gated by a store probe.
- The severity-in-tag model reaches the remaining area skills — lwc,
  flow, data-model, security-model, aura, and visualforce.
- A rerun can no longer inherit a prior report's counting policy.

## 0.2.0 — 2026-07-23

- Eight area skills: apex, apex-testing, lwc, flow, data-model,
  security-model, aura, and visualforce.
- The `salesforce-code-review` skill, the `salesforce-code-reviewer`
  agent, and the `/salesforce-review` command.
- The `salesforce-plan-review` checklist skill and the
  `salesforce-toolchain` Rules payload.
- Apex and apex-testing adopt the severity-in-tag model.

## 0.1.0 — 2026-07-20

- The plugin joins the marketplace.
