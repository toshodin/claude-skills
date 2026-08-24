---
name: shakedown
description: >-
  Use when taking an existing or agent-built app from "built but unvetted" to
  "vetted and trusted" - a disciplined adversarial hardening pass over a surface
  that already exists. Fires on "shakedown", "shake it down", "harden this",
  "vet the app", "is this actually solid", "stress-test the whole thing", or a
  request to find the gaps, foot-guns, fabricated-data panels, and duplicate
  agent-built code before real users hit them. Not for building a new feature
  (use do-it-right for that) - Shakedown attacks work that is already there,
  drives the real flow in a browser, and gates every fix behind an independent
  second context. Runs a six-phase campaign that loops until it goes quiet, then
  reports for your signoff.
---

# Shakedown - the adversarial hardening campaign

A discipline for taking a surface that was *built* and proving - or breaking -
every claim of "done" before real users trust it. It exists because agent-built
software looks finished long before it is: tests pass, screens render, reviews
say ship, and the primary-action button can still be 100% broken for every user.
An agent optimises for "looks done" - plausible code, plausible tests, plausible
dashboards with invented numbers. What it rarely does is **attack its own work**:
drive the real button, ask "can this leak?", check whether a thing is actually
wired in or just present. Shakedown is that attack, run as a campaign.

It does **not** build features. It takes an existing surface and vets it on real
data, in a real browser, with a second set of eyes on every fix. Named for the
shakedown cruise: you sail a new vessel hard yourself before you hand it to
passengers.

## The gate - the evidence standard (this is the one rule)

Every finding in the final report clears these five, or it is not trusted. They
are the whole reason the report is worth reading rather than a pile of maybes:

1. **Real-flow, no synthetic verification.** Drive the actual button or endpoint
   and inspect the real state delta - a credit balance that drops by exactly 8, a
   row that now carries a UUID. Not a unit test, not a mock, not "the deploy
   succeeded". Deployed does not equal verified. Use a real browser against the
   deployed build for anything user-facing.
2. **Two-context, no fix on self-review.** A different context - ideally a
   different model - signs off every fix. The context that wrote a thing cannot
   clear it. This is the gate, not a nicety.
3. **Repro-first, never fabricate a fix.** Every finding is confidence-rated and
   backed by a reproduction. A phantom bug is dismissed with evidence, never
   "fixed" with plausible code. Inventing a fix for a bug that was not there is
   worse than the bug.
4. **Clean-up, zero residue.** Every probe tears down its throwaway orgs, users,
   and rows, and the teardown is verified. A probe that litters the environment is
   not finished.
5. **Proportion, match process weight to change size.** A two-line config fix does
   not get the full loop. A money path does. This is the triviality gate applied
   throughout.

## The eight operating principles

Each earned its place from a specific failure. Strip them out and you are back to
an agent grading its own homework.

1. **Ground truth before you touch anything.** Read the ledger, the record of
   what exists, the code - *then* act. Never propose or build before confirming
   what is already there. Reading first is the single best defence against
   duplication.
2. **Audit reality, not just correctness.** Per component, ask three things a test
   never will: is it *wired in*, does it use *real data* or invented data, is it a
   *duplicate* of something that already works? The highest-value find is rarely a
   bug - it is an unmounted panel showing fabricated numbers on a customer's own
   data.
3. **Probe adversarially, not happy-path.** Do not ask "does billing work". Ask
   falsifiable questions: can org A write to org B, does a hung provider leak a
   reservation, does a double-submit double-charge?
4. **Deployed does not equal verified - walk the real app.** The single step
   agents skip most. Drive the actual control in a real browser against the
   deployed build and inspect the real state change.
5. **The gate is a second context, and more than one lens.** Self-review does not
   count. A different context, ideally a different model, signs off every fix.
   Different lenses catch different things.
6. **One bug means audit the pattern.** A bug is rarely alone. Every fix ends with
   "where else does this shape occur?", then a sweep for siblings.
7. **Reproduce before fixing, never fabricate.** Confidence-rate every finding and
   back it with a reproduction. Dismiss a phantom with evidence, do not patch it.
8. **Track as you go, so it compounds.** Update the record *during* the work, not
   after. Round two should never be surprised by round one, and keeping the record
   current is exactly what makes principle 1 possible next time. The two are a loop.

## The reality audit - the distinctive part

Generic QA hunts for broken code. Agent-built apps fail differently - they
accumulate things that *look* finished. Shakedown hunts these on purpose, with a
named signature for each: **THEATRE** (fabricated data behind an impressive UI),
**DEAD** (built but never wired in), **DOUBLE** (two implementations of the same
job, both shipping), **RE-BUILT** (net-new work that recreates something already
present). The four signatures, how to hunt each, and how to consolidate without
consolidating toward theatre:
**[references/reality-audit.md](references/reality-audit.md)**.

## The campaign - six phases, one loop

Sequential the first time through, then **P2 to P5 loops** until N consecutive
rounds surface nothing new. Each phase has an explicit exit condition, so the run
knows when a stage is done.

- **P0 Orient** - build a ground-truth map: what exists, what is wired in, what is
  real-data versus theatre, what is flagged off.
- **P1 Map** - lay out the vet matrix (every module by every cross-cutting
  dimension), assign every cell: probe, skip-with-reason, or already-covered.
- **P2 Probe** - one adversarial, self-cleaning probe per live cell, against a real
  environment.
- **P3 Fix** - reproduce, minimal fix, sibling-audit the pattern, independent
  review, real-flow verify. This is where `do-it-right` and `diagnosing-bugs` are
  invoked in place.
- **P4 De-dup and reality audit** - run the four-signature hunt across the touched
  surface. One authoritative implementation per capability, no fabricated-data
  surfaces live.
- **P5 Verify and record** - real-flow proof, a saved end-to-end test, and the
  project record updated in the same change.

Full operational detail for each phase, the loop-until-dry rule, the end-to-end
run from initiation to signoff, and the findings-report format:
**[references/phases.md](references/phases.md)**.

The cross-cutting probe questions - the columns of the vet matrix (isolation and
authz, money and idempotency, resilience, async and consistency, input and
injection, correctness and contracts, reality and dedup) - and how to build and
assign the matrix: **[references/vet-matrix.md](references/vet-matrix.md)**.

## Two gears - match the effort to the app

A **depth** argument picks the gear. Ask up front which one this run is, unless the
scope makes it obvious (one surface leans quick, the whole app leans campaign).

- **depth: quick** - a solo pass. One agent, the six phases in sequence, a review
  subagent dispatched only at the P3 gate. For a single surface or a fast
  confidence check.
- **depth: campaign** - a fan-out. Orchestrated multi-agent: parallel probes across
  the matrix, each finding adversarially verified by an independent lens, then
  synthesised. Broad coverage, higher token cost, far higher thoroughness.

How each gear runs the phases, the fan-out ceiling, the human pause protocol, and
the environment contract: **[references/running-the-campaign.md](references/running-the-campaign.md)**.

## Where it stops and asks you - not headless

A campaign this size needs a human to unblock and decide. Knowing *when* to pause
is part of the skill. The run hands back to you at two kinds of moment: **stop and
ask** for anything irreversible or outward-facing (promote to prod, send a message,
a destructive migration), and **your call** for ambiguous product decisions,
scope-and-sequencing forks, and any finding whose fix is a design choice rather
than a correction (delete the fabricated panel, or rebuild it on real data?). The
full pause protocol is in
[references/running-the-campaign.md](references/running-the-campaign.md).

## What it composes

Shakedown is the campaign layer over the skills you already have. It conducts, it
does not replace.

- **do-it-right** - the P3 build and review gate for each fix.
- **diagnosing-bugs** - the reproduce step inside P3.
- **the triviality gate** - throughout, so a small fix does not get a large
  process.

## How to use this

1. Agree the **scope** (which surface, whole app or one flow) and the **depth**
   (quick or campaign) up front.
2. Create one tracked todo per phase. On entering a phase, **read its reference
   file** rather than holding the whole campaign in context - each file is
   self-contained for that phase.
3. Walk P0 to P5 in order the first time, then loop P2 to P5 until it goes quiet.
   The boundaries are real: do not probe before the matrix is assigned, do not
   report before every finding has cleared the gate.
4. Keep the project record current *as you go* (principle 8), then hand the
   findings report back for signoff.
