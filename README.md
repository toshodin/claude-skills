# claude-skills

Portable [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills for
agent-driven development. Each one encodes a discipline that stops an agent marking
its own homework.

These are the **shareable** versions. The copies I run locally are wired into my own
machines, repos and tooling. Everything here is deliberately stripped of that: no
hardcoded paths, no private hosts, no client names. Where a skill needs to know
something about *your* setup, it says so and tells you what to put there rather than
assuming my answer.

## The skills

| Skill | What it does | When it fires |
|---|---|---|
| [`do-it-right`](do-it-right/) | The 13-step build loop: plan, implement, review, ship. Nothing ships until an independent review comes back clean and a saved end-to-end test is green. | Building a feature, fixing a bug, making something faster |
| [`shakedown`](shakedown/) | An adversarial hardening campaign over a surface that already exists. Hunts the four ways agent-built software rots: fabricated data behind a convincing UI, features built but never wired in, two implementations of the same job, and net-new work that recreates something already there. | Taking an app from "built but unvetted" to "vetted and trusted" |
| [`triage-it`](triage-it/) | Turns a reported problem into one of six decided verdicts, backed by a failing test and cited code. Treats the reporter's words as untrusted data, and stops at a draft for a human to promote. | A bug report, support ticket or complaint that needs deciding before anyone builds |

They compose, and they cover three different moments:

- **`triage-it`** decides what a report actually is. Someone complained.
- **`do-it-right`** builds and reviews the fix. A human promoted the verdict.
- **`shakedown`** hunts what nobody reported yet, before anyone gets the chance.

A `reproduced` verdict from `triage-it` hands `do-it-right` a failing test that is
already written, which is the start of its red-green cycle. `shakedown` hands each
fix it finds back to `do-it-right` at its gate, and uses the bug path bundled there
([`diagnosing-bugs`](do-it-right/references/diagnosing-bugs.md)) to reproduce before
fixing, so a phantom is dismissed with evidence rather than patched.

Each still works alone. Installed on its own, `shakedown` applies its own fix
discipline inline rather than delegating.

## Install

Clone the whole set into your skills directory:

```bash
git clone https://github.com/toshodin/claude-skills.git /tmp/claude-skills
cp -r /tmp/claude-skills/do-it-right /tmp/claude-skills/shakedown /tmp/claude-skills/triage-it ~/.claude/skills/
```

Or take a single skill by copying just its folder. A skill is plain markdown, so
there is nothing to build and nothing to install beyond the files themselves.

Verify it registered by asking Claude Code to list your skills, or by calling it
directly with `/shakedown`.

## Why the local and remote versions differ

A skill earns its keep by encoding what *your* work keeps getting wrong. My local
copies name my repos, my review tooling, my deployment targets and the specific
mistakes my sessions keep repeating. That specificity is the point, and it is also
exactly what makes them useless to anyone else.

So the versions here keep the method and drop the particulars. Each skill marks the
places worth filling in, and the sections below are the ones that repay it most.

## Making them yours

Two things turn a generic skill into one that actually catches your bugs.

**1. Name your seams.** Every skill here refers to roles rather than tools: an
independent reviewer, a saved end-to-end suite, a real-browser walk, a project
record. Decide what each one is in your world and say so, either in the skill file
or in your `CLAUDE.md`:

- **Independent reviewer** - a subagent in a fresh context, or a different model
  reached over an API. Independence from the author's context is the whole point,
  so self-review does not count.
- **End-to-end suite** - whatever command runs your saved flows.
- **Real-browser verification** - a deployed, authenticated session you actually
  watch. Deployed is not the same as verified.
- **Project record** - your build ledger, ADR log, or capability index, if you keep
  one. If you keep none, the skill's own findings report stands in.
- **Environment** - which environment probes may run against. Never production
  unless you have said so explicitly.

**2. Feed your own failures back in.** The highest-value content is not generic
best practice, it is the corrections your reviews keep making. After each pass, keep
the findings, cluster the repeats into themes, write each theme as a short rule with
a stable id and a one-line smell-and-fix, then hand that set to the next review so
findings cite your rules by id. Rules that never fire get dropped. The set compounds,
and within a few cycles it is catching things no generic checklist would.

## Licence

MIT. Use them, fork them, rewrite them to fit how you work.
