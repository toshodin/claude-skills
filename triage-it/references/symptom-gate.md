# The symptom gate

Apply this **before** you write the verdict. It is the step that catches a
confident, well-evidenced, entirely wrong answer, and it is the most valuable
thing in this skill.

## The gate

**Name what the reporter said went wrong, in their words, then ask whether your
root cause explains THAT.** If it does not, you have not reproduced their report,
however good your evidence is.

1. Write the reported symptom as one sentence, quoting them, and keep it in the
   output as `reported_symptom`.
2. In your root cause, say **how your cause produces exactly that symptom**. If
   you cannot write that sentence, you do not have the verdict you think you have.
3. If your cause produces something *adjacent* instead, that belongs under
   `adjacent_findings`, and the verdict answers the original complaint on its own
   merits. Usually that is `needs-info`, because you could not establish their
   cause.

Promoting a nearby defect to root cause is the most plausible-looking way this
whole loop goes wrong: every individual field stays true while the headline is
false. It survives review precisely because nothing in it is a lie.

## A failing test is necessary, never sufficient

A failing test proves *a* defect exists. It does not prove it is the one they hit.

Fast code search makes this worse rather than better. You can now prove
*something* within minutes, so the pull towards the provable thing rather than
the asked thing is stronger than it used to be. Notice that pull when you feel it.
The moment you think "well, this is definitely broken too" is the moment to
re-read their sentence.

## "Not a bug" is the likeliest single outcome, and you are biased against it

A large share of reported problems are never fixed, because they were never
defects: expectation mismatches, stale caches, permissions working as designed,
someone looking at the wrong environment. Track your own rate and you will
probably find it is higher than feels comfortable.

Everything about a triage task pulls the other way. The skill is named for
producing a bug, its hard rule is a failing test, and it ends in a draft that
looks like a ticket. A blank result feels like failure. It is not.

`not-reproduced` and `user-error` are **successful** outcomes. They are often the
most valuable ones, because they stop a team building a fix for something that was
never broken.

## Before you commit to the verdict

Ask yourself, in order:

- Can I quote the reported symptom in one sentence?
- Does my root cause produce **that** symptom, specifically?
- Would the reporter recognise their problem in my summary?
- Am I choosing this verdict because the evidence says so, or because I found
  something and want it to count?

If the last one gives you pause, the answer is usually `needs-info`.
