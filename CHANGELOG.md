# Changelog

Phase-level changes to this page only. The private notebook has its own history and is not
mirrored.

## 2026-12-11

- The reading question closed on the target. A page can ask the system for the contents of
  memory at an address it computes, and the system returns them; the value that came back was
  independently recognisable as the current session's own start time, matched on a second
  request, and the page exited normally. The page says the result is measured on the target and
  publishes no value, address, or route.
- Two supporting facts are recorded: the layout answer now holds under two independent methods
  that agree and is re-drawn at every start, and the reading route is narrow — it assembles its
  address one piece per run because a session does not survive setting every piece at once.
  Measured, a session survives one to three such events, so the single-run design that assumed
  four was retired rather than retried.
- The writing side is unchanged: a page can set the content of one particular system value to a
  value it chooses, reproduced every start, but not at a position it chooses. The page states the
  remaining step plainly and does not claim it.
- Two negatives and one cost are recorded. A consolidated single-run design failed at its own
  scripting before it reached the target, twice, and both defects are fixed. One attempt lost the
  session mid-run and the result came only after a fresh start; nothing was inferred from the lost
  run.
- No stage changed state. Stage 5 carries the result, stage 6 stays paused with its catalogue as
  it stood, stage 3 is unchanged with one line still held by an environment constraint, and
  stage 4 remains gated behind stage 3. No new content was published, and the public artefact
  remains none.

## 2026-12-10

- The longest-standing assumption in the notebook was replaced by a measurement taken on the
  target. Where the system's memory sits had been taken as given; every reading that relied on
  it came back empty, and the assumption is now recorded as wrong by a wide margin. The page
  says the question closed and that the work computes from the measured figure, and publishes
  no figure.
- The second line narrowed from content to reuse: a page can make the system hold a block of a
  size and content it chooses and keep it alive, which is measured on the target, but the block
  released earlier is not the block offered again. One shape lands the copy reliably (it rejects
  its own contents only after copying them) and is the shape being driven now; a placement lever
  that would have forced the two onto one processor was measured shut, so only volume remains.
- Five directions closed as negatives in the period, each on its own measurement: a socket
  option that copies a page buffer in and is then refused, a trace route the target does not
  implement, a buffer-vector import refused before it copies, and a pair of writers that run only
  at start-up.
- The target answered throughout the period, so the surviving lines are target-side results for
  the first time. No stage changed state, stage 6 paused, stage 3 unchanged with its one line
  still held by an environment constraint, stage 4 still gated behind stage 3. No new content
  was published, and the public artefact remains none.

## 2026-11-26

- Stage 5 spent the period closing directions instead of surveying them: candidate lines were
  split into single steps and each step measured on its own. Several closed, one closed as a
  correction to the 18 November reading, and no stage changed state or gained a demonstration
  on the target.
- The period's work was bench-side only. The target was free and returned no measurements, so
  both surviving lines are blocked on a target-side run rather than on a question; the page says
  so rather than leaving the gap to be inferred.
- Stage 6 paused with its catalogue as it stood, stage 3 unchanged with its one line still held
  by an environment constraint, stage 4 still gated behind stage 3. No new content was
  published, and the public artefact remains none.

## 2026-11-18

- [`README.md`](README.md) is now the status page: the stage view, what each state means, and a
  note on what moved are on the front page, and [`STATUS.md`](STATUS.md) carries the same text
  as a single file. Both are generated from one source, so they cannot drift apart.
- Stage 5 recorded as the bulk of current work, stage 6 as widening, stage 3 unchanged with one
  line paused on an environment constraint, stage 4 still gated behind stage 3. No stage
  changed state, and no new content was published.
- Retired the older five-row table, which duplicated the stage view under different labels. One
  view, one vocabulary.
- Stage table reduced to two columns, stage and status. The extra columns made a mechanical
  reader take the stage number as the name and the research area as the status, so the whole
  view read as six untouched stages.

## 2026-11-06

- Added a component-survey stage to the stage view, where attention now sits. No detail
  beyond the phase name and its state.
- Repeated the stage table in [`README.md`](README.md) so the current state is readable and
  parseable from the front page.

## 2026-11-05

- The system-software stage moved to in progress. No other change, and no new content.

## 2026-11-03

- Added a stage view of the research arc to [`STATUS.md`](STATUS.md), from boot path through the
  browser engine to system software, so progress is legible without disclosing capability.
- Repository created as a status page.
- Scope, jurisdiction, and withholding policy stated in [`DISCLAIMER.md`](DISCLAIMER.md).
- Publication path narrowed to curated status text with automated review.
