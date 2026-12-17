# Resume Phase 4 here

Paused by request on 17 December 2026 at 22:17 UTC. Roughly 32 minutes of
the 75-minute working window elapsed. No jobs are running. The original
[assignment](GOAL.md), [plan](plan.md), [numerical lock](methods.md),
[freeze](freeze.json) and [ledger](log.md) are on main. The user authorized
this checkpoint push only. Keep subsequent work local unless instructed.

**Resume writing and verification from this checkout.** The experimental
fit is finished. All four maps and their alternatives were sealed at
`d69907e675889bb73c5af3acfb0dd845ab304bc8` before disclosure. Angles and
device associations are now known. Never repeat preparation or fitting,
use official blind or spent holdout files, retrain candidates, or alter
the submission. No new experimental predictions or retrospective tuning.

## Where to pick up

1. Read [the draft](report.md) and [numerical supplement](../../results/curated/phase4/tables.md).
   The first render and private parameter alternatives are in
   `runs/p4-bbf9bf9e3ab443c7a350cff62776b6d8/`. The frozen post-disclosure
   comparison is `runs/p4-f6253f37d01547f38d830b20f5facdd4/comparison.json`.
   Only this original checkout has the ignored runs and weights needed for
   exact verification. On a fresh clone use the tracked summaries and
   request the original workspace for private verification. Do not
   recreate missing private records. [Input digests](../../configs/phase4/review.json)
   and [aggregate provenance](../../results/curated/phase4/provenance.json)
   cover all study jobs through the paired sensitivity check.
2. Finish the report, including per-study estimates, calibration, competing
   fits, controls, A1/A3/A4 applicability, physical successes and failures,
   the device correction, solver limitations, recommendations and reproduction
   instructions. Write the concise presentation slide and submission paragraph.
   Do not upload, publish or submit them.
3. Move the right legend off the upper-right point in `agreement.png`
   in [the renderer](../../approaches/phase4/figures.py). Check all three
   figures and captions. Commit renderer changes before running the review
   command on clean main. Inspect only the five allowlisted outputs,
   then copy changed exports from the new review run and record the job.
   Never commit the private alternatives or prediction files.
4. Verify the reviewed exports on a clean tree. Log the verification,
   inspect the diff against `ca6fcd3` and commit the remaining work locally.

The following commands use the original environment. For a changed
renderer omit `--check` on the first render only. Every review invocation
creates a new private run and checks the existing freeze without fitting.

```bash
pwd
git branch --show-current
git status -sb
source env.sh
umask 077
export TMPDIR="$PWD/scratch" UV_OFFLINE=1 HF_HUB_OFFLINE=1
ulimit -v 6291456
taskset -pc 0,12 $$
.venv/bin/python -m unittest discover -s approaches/phase4 -t . -v
timeout 120 .venv/bin/python -m approaches.phase4.review --check
```

The launch prompt identified the proposed Wong–Oh comparison. Nominal
Wong instrument priors and unlabeled support ranges were visible before
sealing. The ledger records the sequence. Preserve that qualification
and the two failed theory checks when writing the final account.
