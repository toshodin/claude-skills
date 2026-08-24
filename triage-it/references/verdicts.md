# The six verdicts

Exactly one per report. The value of a fixed vocabulary is that a reader knows
what each word cost you, so do not invent new ones and do not hedge between two.

## `reproduced`

You have a failing test, in the repo's own framework, that fails today for the
reason the reporter described. Not a click-through, not a trace, not a careful
read.

Carry with it: the test, the file and line of the cause, and one sentence saying
how that cause produces their exact symptom. If you cannot write that sentence,
this is not your verdict.

## `not-reproduced`

You looked properly and the described behaviour does not occur. This is a real
result, not a failure to try, and it must show its work: what you exercised, on
what version, with what data.

The commonest cause is a fix that already shipped. Check the history before you
conclude anything, and name the commit if you find it. The second commonest is
that you tested a different environment from the one they used.

## `needs-info`

You cannot decide without something only the reporter can supply. Ask for the
smallest thing that would break the tie, not a questionnaire: the exact time, the
account, a screenshot of the error, the URL they were on.

This is also the honest home for a nearby-but-not-matching finding. If you found a
real defect that does not produce their symptom, record it under
`adjacent_findings`, and let the verdict stay `needs-info` for the complaint you
were actually asked about.

## `user-error`

The software behaved correctly and the expectation was wrong. Say what it did,
why that is correct, and what they expected instead.

Two cautions. First, a `user-error` that keeps recurring is usually a design
problem wearing a disguise, so note the pattern if you have seen it before.
Second, this verdict is read by a human who may forward it to the reporter, so
write it without any suggestion that they were foolish.

## `duplicate-of`

A known issue already covers this. Name it explicitly, always, with an id or a
link. A `duplicate-of` with nothing to point at is not a verdict, it is a hunch,
and it is the easiest of the six to assert lazily.

"Similar to" is not "duplicate of". If the root cause differs, it is a separate
report even when the symptom looks identical.

## `blocked`

Something stopped you triaging at all: no access to the repo, no credentials, a
service down, an attachment you could not open, a test suite that will not run.

Say precisely what, so the human knows what to unblock. Never soften a `blocked`
into a `needs-info` to look more productive. They mean different things: one asks
the reporter for something, the other asks your own side.

## The gaps between them

Most wrong verdicts live in these three gaps:

- **`reproduced` when it should be `needs-info`.** You proved *a* defect, not
  *their* defect. The symptom gate exists for exactly this.
- **`not-reproduced` when it should be `blocked`.** You could not properly
  exercise it, so absence of evidence became evidence of absence.
- **`needs-info` when it should be `user-error`.** You did have enough to decide
  and asking a question felt safer than delivering an unwelcome answer.
