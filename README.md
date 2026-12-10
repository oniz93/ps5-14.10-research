# PS5 boot-chain research — status

A personal research programme on the boot path of a PlayStation 5 I own, run to understand how
the platform starts and how its software is put together.

**This repository is a status page. It publishes no research content.**

<!-- status:begin -->
**Last updated:** 2026-12-10

## Where the work stands

The programme runs from the platform's boot path, through the browser engine, to the
system software underneath it. Three of its six stages are open at once and none changed
state this period. The interval was spent with the target answering rather than only the
bench: one long-standing assumption was replaced by a measurement taken on the target itself,
and a second line narrowed to a single missing step.

| Stage | Status |
|---|---|
| 1. Boot-chain and container format | complete |
| 2. Read-only inspection tooling | complete |
| 3. Browser-engine memory safety | in progress |
| 4. Process isolation on the target | not started |
| 5. System software behaviour | in progress |
| 6. Component survey (read-only) | in progress |

Where attention is, in the same order: stage 5 carries the bulk of the work and is the stage
the target is now answering, stage 6 is paused with its catalogue as it stood, stage 3 is
unchanged with one line held by an environment constraint, and stage 4 stays shut until
stage 3 produces something worth building on.

**What moved since 26 November.** Two questions moved, and both moved the hard way. The
first was the oldest unexamined assumption in the notebook: where the system's memory
actually sits. Every earlier measurement had taken that as given, and every one that did
came back empty, which is what an assumption that is wrong by a wide margin looks like.
This period it was asked directly, as a bisection run against the target itself, and it
closed. The layout is now measured at a granularity fine enough to compute with, the work
that needs an address computes it from the measured figure instead of the assumed one, and
the old figure is recorded as wrong.

The second line moved the other way, from a question about content to a question about
reuse. A page can now make the system hold a block of memory of a size it chooses, filled
with bytes it chooses, and keep it alive while it acts; that half is measured on the target,
not argued from the bench. What does not happen is the hand-back. The block released earlier
is not the block offered again, and the two orderings tried so far end the same way. One
shape does land the copy reliably — an import that rejects its own contents, but only after
copying them — and that is the shape being driven now. The lever that would have forced the
released block and the new one onto a single processor was measured shut — the target refuses
the request outright — so the remaining route is volume rather than placement.

Five other directions closed plainly in the same period, each on its own measurement rather
than on a survey: a socket option that copies a page buffer into the system and is then
refused, a trace route the target does not implement, a buffer-vector import refused before
it copies anything, and a pair of writers that turned out to run only at start-up. Every one
is a negative, and every one removes a family rather than a variant, which is the only kind
of progress this page can report while the last step stays unmeasured.

The target is no longer the constraint it was. It answered throughout this period, and for
the first time in this notebook the surviving lines are target-side results rather than
bench-side ones. Stated plainly: one of the four things this project set out to reach is now
measured on the target, two sit one step short of it, and the remaining two are untouched and
depend on the others. No stage changed state, stage 6 paused with its catalogue as it stood,
stage 3 stayed where it was, and stage 4 remains not started.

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
<!-- status:end -->

## What is here

| File | What it is |
|---|---|
| `README.md` | this page — the status itself, kept current as stages move |
| `STATUS.md` | the same status as a single file, for anything that reads one document |
| `DISCLAIMER.md` | scope, jurisdiction, and what is withheld |
| `SECURITY.md` | how to reach me about this repository |
| `CONTRIBUTING.md` | why this repository does not accept code |
| `CHANGELOG.md` | dated, phase-level changes to this page |
| `LICENSE`, `NOTICE.md` | terms and attribution |

## What is not here

No firmware, update package, or extracted image. No key or signing material. No tooling,
measurement data, source excerpts, crash logs, addresses, memory layout, or procedure of any kind.
No artefact intended to gain access to a device, an account, or paid content.

The working notebook — notes, measurements, and the tooling that produced them — is kept in a
private repository. Nothing from it is mirrored here, and nothing here is derived from it in a
form that could be used to reproduce the work.

## Why

Distributing circumvention technology is restricted where this project is run from: 17 U.S.C.
§1201 in the United States, and Copyright Act s.41.1 in Canada, which carries no
security-research exception. Writing about a platform is one thing; publishing a reproducible
route into one is another. This project is a personal notebook, not a disclosure channel, so
the notebook stays closed and this page carries the status only.

If you are looking for a way to modify a console, this repository will never be that, and the
absence is deliberate.

## Scope

Personal research on hardware I own, unaffiliated with Sony Interactive Entertainment. No
warranty of any kind; see [`LICENSE`](LICENSE).
