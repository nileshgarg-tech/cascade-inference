# Lead ledger

User authorization 2026-12-17, base `ca6fcd3a7e34149b7dd669f27f21a0db5a8ad178`,
[assignment](GOAL.md) and [plan](plan.md) committed at `8e7af75`.
The lead works locally on main. All timestamps UTC. Commands below use
`source env.sh`, `umask 077`, single-thread libraries, offline mode,
`TMPDIR=$PWD/scratch`, CPU affinity 0,12 and 6 GiB address-space cap.
Runs use the pinned dataset and lock recorded in each local plan and
record. Outer command timeouts supplement the worker timeout. No research
jobs in the historical experiment directories. The initial read-only
environment check passed. An initial affinity shell quoting issue during
source review was fixed and checked before any research operation.

## Inventory

- `p4-8c4ba4ebf73849f3877fd5d44b0ee025` started 21:49:16 at
  `ed7a882a527a38855fef29455ea4acddacceb0cc`. Command
  `timeout 120 .venv/bin/python -m approaches.phase4.prepare`.
  The two array-custody fixtures passed before this job. Status complete.
  0.84 s in the ledger (about 4.2 s including tests and startup),
  102,568 KiB maximum process RSS, 2.2 MB private outputs.
  All four selected panels were usable. The other modalities and
  limited or non-AA scans are excluded per plan. Only shuffled transport
  used system entropy. The source key remains private.
- Shapes and unlinked physical ranges justified the support and unit
  scenarios in [the numerical lock](methods.md). No pre-fit visual
  inspection of maps. Theory text headers indicated occupation or signed
  filling in the first column, depending on group. No result selection.

## Controls, prediction and disclosure order

- Numerical addendum and configuration committed at `450721a`. Initial
  unittest discovery with `-s approaches/phase4 -t .` failed at import
  because this is a namespace directory. Calling both test modules by name
  passed 10/10 fixtures (0.068 s). No fit on a failing test invocation.
- `p4-23d53b7fedc94be4a876a0d281eb2139`, 21:56:12,
  `9ccfd6df7908509db2897e857a85b47f9a4f13c6`,
  `timeout 600 .venv/bin/python -m approaches.phase4.run controls`,
  complete, 36.16 s, 172,192 KiB max process RSS. 60 training controls
  [48000, 48060), all included. P exact 20/20, 18/20, 12/20 by level.
  Median ρ 0.938. Quantiles describe the simulator, with no decision
  threshold, empirical experimental coverage or changes to the lock.
- `p4-98cf34eb6c1e46b2b32a9e15c4438be8`, 21:56:56, same revision,
  `timeout 1200 .venv/bin/python -m approaches.phase4.run fit --prepared p4-8c4ba4ebf73849f3877fd5d44b0ee025`,
  complete in 81.79 s, 204,936 KiB max process RSS. All four anonymous
  profiles including alternatives, three A1 and A3, two A4 with two scale
  stress cases each. No extrapolation for unavailable comparators. No
  failed, repeated or partial prediction jobs. Empirical controls and
  primary job used random order and no random prediction choices.
- At 21:58:23 or earlier ran
  `.venv/bin/python -m approaches.phase4.seal p4-98cf34eb6c1e46b2b32a9e15c4438be8`.
  [Freeze](freeze.json) committed as `d69907e675889bb73c5af3acfb0dd845ab304bc8`
  at 21:58:36. Verified at 21:58:42. First unfiltered panel documentation
  and metadata review at 21:58:48. The prompt disclosed the intended
  Wong–Oh pairing, and nominal simulator settings and recognizable physical
  ranges were known. The randomized key stayed out of human review. No
  measured angle or answer was seen before the freeze. The original
  simulator used Wong instrument priors. The pipeline has no claim to
  being independent of instrument design, or to adversarial isolation.
- Documentation conflict found after sealing. Oh Methods, sample preparation,
  links Oh B to Wong A, but supplied Oh Fig. 1c,d are Oh A. Compare them
  as different devices. Wong low and high provide the repeat. Choi Fig.
  4a is AB according to its panel metadata. Retain its frozen results as
  an out-of-domain extension, without claiming AA comparability. No new
  estimates after disclosure.

## QMC input investigation

The three comparison fixtures passed. The first theory-only job
`p4-ea6ee21e905b477ba629e77e4ade6133` at `1ae0a2b` failed in 0.44 s,
104,284 KiB maximum process RSS. Group 1 had a repeated axis. No
comparison was computed. Check coordinate multiplicity, repeat agreement
and rectangularity of all five sources in a separate logged job before
deciding whether a representation is defensible.

At 22:02 UTC and before computing solver comparisons, audit
`p4-d2257567646e45518efabde85e1881a9` found 223 exactly repeated
frequency coordinates (largest range 2.72 × 10⁻¹³) and two distinct
spectra at ν = −2 in group 1. Amendment for the rerun only concerns
input layout. Coalesce frequencies agreeing to 9 decimal places in meV,
requiring spectral spread ≤10⁻⁸ for every row, and keep one copy.
Analyze **both** ν = −2 spectra as separate alternatives (1, 1b)
with no averaging or preference. They are one reference group. Group 5
actually extends slightly past zero, so restrict to nonpositive native
fillings. The other three sources are rectangular with unique pairs.
The locked comparison metrics and all experimental outputs stay fixed.
