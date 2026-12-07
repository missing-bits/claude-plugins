---
ticket: none
date: 2026-12-07
status: implemented
decisions: registered
branch: feature/review-loop-slimming
base: develop
---

# Review-loop slimming

## Intent

A session reads `PROCEDURE.md` and `LEDGER.md` of the `review-loop`
skill, about 10,000 words, before a verdict dispatch and again after a
compaction. Part of that text argues for the rules or tells how they
arose. This change cuts that part and keeps every rule.

## Goals, non-goals, anti-goals

Goals: a shorter read, with every duty, condition, shape and command
where it is today.

Non-goals: splitting either file; rewording rules; a word-count target;
the historical ledger shapes, which a reader of old documents needs.

Anti-goal: the change fails if a session reading the new text would act
differently in any case.

Accepted risk: a rule stripped of its reason may be easier to argue
away.

## Approaches

1. Cut rationale in place. Nothing moves, so nothing can be skipped.
   Saves at most about a sixth. **Chosen.**
2. The same, plus a second file for later rounds, read on a trigger.
   Saves more on a first round; a session may never open it. Left until
   what sessions read is measured.
3. Split without cutting. All the risk of 2 and the rationale stays.

## Decisions

- **D1** — A sentence leaves `PROCEDURE.md` or `LEDGER.md` only when
  removing it leaves every duty, condition, exception, shape and command
  intact. A sentence that mixes a rule with its reason keeps the rule.
- **D2** — A reason that would change how a later author amends a rule
  goes to one new ADR in `docs/domain/adr/`, grouped by rule. Anecdotes
  and the rest are dropped; git keeps them.
- **D3** — The closing paragraph of *What a diff-scoped LGTM certifies*,
  which restates the relay-then-stamp order, is deleted.
- **D4** — A fresh-context review compares the old and new files and
  reports every lost or altered rule before the change merges.

## Left to the builder

Which sentences go, the ADR's wording, and the changelog entry.
