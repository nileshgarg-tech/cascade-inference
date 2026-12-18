# Phase 4 handoff

The pause checkpoint `38939b7` was pushed to the private origin on
17 December 2026 at the user's request. The user resumed the work for a
local finish. The final scientific text and the submission materials
are in the files below. The ledger records the renderer correction and
verification runs. [Assignment](GOAL.md) · [Plan](plan.md) · [Numerical lock](methods.md) · [Run ledger](log.md)

- [Report](report.md) and [numerical supplement](../../results/curated/phase4/tables.md)
- [Three figures and captions](../../figures/curated/phase4/README.md)
- [Experimental paragraph for the submission](submission-paragraph.md)
- [One-slide summary and speaker note](presentation.md)
- [Public reproducibility checklist](public-reproduction.md)

All four experimental fits and their alternatives were sealed at
`d69907e675889bb73c5af3acfb0dd845ab304bc8` before disclosure. Angles and
device associations are now known. The launch prompt identified the
proposed Wong–Oh comparison. Nominal Wong instrument priors and
unlabeled support ranges were visible before sealing. Keep that
qualification and the record of the failed theory checks with the
results. [Freeze](freeze.json) · [Custody and disclosure order](log.md#controls-prediction-and-disclosure-order)

## Verify from the original checkout

The corrected render and private parameter alternatives are in
`runs/p4-f4373d2bbecd4974b95ac592e0e71ea8/`. The original post-disclosure
comparison is in
`runs/p4-f6253f37d01547f38d830b20f5facdd4/comparison.json`.
The `review` command needs the original ignored runs, pinned theory and
STM inputs, and the frozen A4 artifact. The input manifest and aggregate
provenance cover the study through the paired theory sensitivity check.
The review appends a new private run and reads the original sealed
evidence. It does not execute the experimental fit, train any model or
access the official blind cohort. [Review input digests](../../configs/phase4/review.json) · [Aggregate provenance](../../results/curated/phase4/provenance.json)

```bash
pwd
git branch --show-current
git status -sb
source env.sh
umask 077
export TMPDIR="$PWD/scratch" UV_OFFLINE=1 HF_HUB_OFFLINE=1
ulimit -v 6291456
taskset -pc 0,12 "$$"
.venv/bin/python -m unittest discover -s approaches/phase4 -t . -v
timeout 120 .venv/bin/python -m approaches.phase4.review --check
```

The CPU mask is specific to the lead machine. Use two available logical
CPUs on another machine. A clone without the original private inputs can
read the tracked figures and aggregate tables. Use the release checklist
for independent reproduction. Preserve the submission pipeline and its
private outputs as recorded in Phase 3. [Release checklist](public-reproduction.md) · [Phase 3 submission handoff](../phase3/handoff.md)
