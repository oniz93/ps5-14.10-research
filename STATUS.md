# Status

**Last updated:** 2026-11-26

Private notebook; this page carries phase-level status only.

## Where the work stands

The programme runs from the platform's boot path, through the browser engine, to the
system software underneath it. Three of its six stages are open at once and none changed
state this period. The interval was spent on the analysis bench rather than on the target:
candidate directions were split into single steps and each step measured on its own, which
turned several of them from open questions into closed ones.

| Stage | Status |
|---|---|
| 1. Boot-chain and container format | complete |
| 2. Read-only inspection tooling | complete |
| 3. Browser-engine memory safety | in progress |
| 4. Process isolation on the target | not started |
| 5. System software behaviour | in progress |
| 6. Component survey (read-only) | in progress |

Where attention is, in the same order: stage 5 carries the bulk of the work and is closing
directions faster than it opens them, stage 6 is paused with its catalogue as it stood,
stage 3 is unchanged with one line held by an environment constraint, and stage 4 stays
shut until stage 3 produces something worth building on.

**What moved since 18 November.** The interval subtracted from the list of open questions
rather than adding to it. Stage 5 took the direction that looked most alive in the last
update, drove it one step at a time instead of end to end, and closed it: the earlier
positive reading depended on a step that never completes on the bench, and measured on
their own every step ends the same way. That corrects the previous update's reading, and it
is recorded because the previous reading was wrong.

What survives the closure is narrower and more interesting: whether memory released by the
system still holds what was written to it after the reference is gone. That is the only
question left in the lane, it is one measurement, and it is blocked rather than answered. A
second line, run in parallel, no longer stops at an anonymous condition but at one that can
be named, which is progress in diagnosis and not in capability; it too waits on one
measurement. Four other directions closed plainly in the same period: an access route
through a capability field, a group of driver-side branches, and a family of writers, each
with its measurement in the notebook. The target itself was free the whole time and
returned no measurements, so every result here is bench-side and each surviving line still
wants a target-side run.

At the level this page tracks, five lines of enquiry are open inside stage 5. Every one is
measured to a position and none is finished; none has been demonstrated on the target. That
is activity inside an in-progress stage, not a new state for the page. Stage 6 paused this
period with its catalogue as it stood, stage 3 stayed where it was, and stage 4 remains not
started.

### How to read the states

States record research activity, never capability. A stage can sit *in progress* for
months while a dozen directions close inside it, and a stage that finishes its work is not a
stage that produced something usable.

| State | What it means |
|---|---|
| complete | the question the stage asks has been answered; what remains is engineering, not research |
| in progress | attention is on it now, and the notebook is being written |
| not started | nothing done beyond what an earlier stage required |

Notes, measurements, and tooling stay in the private notebook. Nothing here is derived from
them in a form that could be reproduced.

**Public artefact: none.** No stage publishes notes, measurements, tooling, or data.
See [`DISCLAIMER.md`](DISCLAIMER.md) for why.
