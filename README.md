# PS5 boot-chain research — status

A personal research programme on the boot path of a PlayStation 5 I own, run to understand how
the platform starts and how its software is put together.

**This repository is a status page. It publishes no research content.**

<!-- status:begin -->
**Last updated:** 2026-12-11

## Where the work stands

Two of the four things this project set out to reach are now measured on the target.
The interval closed the reading question: a page can ask the system for the contents of memory
at an address it computes, and the system returns them, reproducibly, on the target itself.
The writing side is unchanged and still one step short, and the two remaining questions are
untouched and depend on both.

| Stage | Status |
|---|---|
| 1. Boot-chain and container format | complete |
| 2. Read-only inspection tooling | complete |
| 3. Browser-engine memory safety | in progress |
| 4. Process isolation on the target | not started |
| 5. System software behaviour | in progress |
| 6. Component survey (read-only) | in progress |

Where attention is, in the same order: stage 5 carries the bulk of the work and has just
produced the reading result, stage 6 is paused with its catalogue as it stood, stage 3 is
unchanged with one line held by an environment constraint, and stage 4 stays shut until
stage 3 produces something worth building on.

**What moved since 10 December.** The reading side closed. A page can now ask the system
for the contents of memory at an address the page computes, and the system returns them —
measured on the target, end to end, with the value that came back independently recognisable:
it was the current session's own start time to the second, it read identically on a second
request, and the page finished normally instead of faulting. That is the first time this
notebook has recovered content rather than a yes-or-no about whether something is there, and
it is the second of the four things the project set out to reach.

Two supporting facts came with it. The layout question is now answered twice over by
independent methods that agree, and the figure changes at every start, which is the mechanism
behaving as designed and the reason the work recomputes rather than remembers. And the reading
route is narrow: the address is assembled one piece per run across several separate runs,
because a session does not survive a single run that tries to set every piece at once. Measured,
it survives one to three such events; the design that assumed all of them could be had in one
run was retired, and the split design is what produced the result.

The change side did not move. A page can still set the content of one particular system value
to a value it chooses, reproduced on every start, but not at a position it chooses. That is the
same one step short it was before, and the reading result does not supply it: reading from a
position and writing to one are different capabilities, and only the first is now measured.

Two negatives and one cost. A consolidated single-run design failed at its own scripting before
it reached the target, twice in the period, and both defects are now fixed; the four-in-one-run
shape it replaced was measured impossible on this session and has been dropped rather than
retried. Separately, one attempt lost the session mid-run: the target stopped answering and
stayed dark, and the result was obtained only after a fresh start. Nothing was inferred from the
lost run, which is why the successful one carried its own controls and was repeated.

States are unchanged. Stage 5 carries this and is where the target is answering; stage 6 stays
paused with its catalogue as it stood; stage 3 is unchanged with one line still held by an
environment constraint; stage 4 remains not started, gated behind stage 3.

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
