# Cascade Hunters working agreement

## Scope and ownership

* Start by reading README.md, docs/protocol.md and your approved goal. Check `pwd`, `git branch --show-current`, `git status -sb`. On `agent/<slug>`, work only on that assignment in that worktree. Without a goal, stop before research. Choose methods, internal design, diagnostics and ablations freely within the objective and budget.
* Own `approaches/<slug>/` (including method tests and notebooks), `configs/<slug>/`, `notes/<slug>/`, `results/curated/<slug>/` and `figures/curated/<slug>/`. Use only this tree's ignored runs, scratch, artifacts and caches. No writes through symlinks, to siblings or to upstream checkouts. Request lead integration for shared changes, dependencies, cross-method reuse or hybrids.
* The lead owns main, root files, src, evaluation, tests, scripts, shared docs, pins, data, baseline, freezes and submission. Never weaken guards, change benchmarks, install into pinned environments, fetch replacement data or inspect another checkout. Report blockers and suspected contamination promptly.
* Inspect staged paths and diffs. Stage explicit owned paths only. Make small local commits including configs before running. Keep history append-only. No branch switching, merges, rebases, reset, clean, forced staging, history edits, stash operations, worktree management or shared Git config changes by agents. Never undo others' edits. No remote writes, publication, uploads, visibility changes, submission or spawning additional agents. Stop on unexpected ownership conflicts.

## Evidence and leakage

* Predeclare hypotheses, comparison, seeds, budget, selection and stopping rule. Keep all trials, failures, exclusions, negative results and failed replications. Record any deviations and when they occurred. Never invent or edit measurements, suppress cases, select lucky seeds, exploit scorer tolerances or compare unequal protocols as equivalent. Label speculation and exploratory work.
* Fit on theory and labeled synthetic training draws only. Select on the fixed tuning split within the approved look budget. Do not reconstruct tuning answers, fit transforms on evaluation cases, pool across examples, adapt during prediction, or reuse cached predictions as features. One map in isolation plus frozen training products and theory. Report sensitivity and uncertainty honestly.
* Infer only from physical observables. No identifiers, order, paths, metadata, published answers or fits, measured angles, difficulty, seeds, generator inversion to recover random state, lookup by array fingerprints, rounding, file layout, missingness or simulator artifacts as shortcuts. Physical use of measured axes is permitted. Do not search for leaked labels. No reading, hashing or exploring blind files by agents.
* Only the lead runs dev checks, full snapshot checks, real-data work or frozen holdout. Never tune to dev. Report all comparisons. Treat any viewed holdout as spent for subsequent design. Freeze again and confirm independently. On leakage, quarantine affected results, document scope and notify the lead before proceeding.
* Use the canonical runner and the recording rules in docs/protocol.md. No unrecorded experiments. Distinguish synthetic, dev, holdout and real claims. Cite sources and respect dataset terms.

## Limits

Source env.sh at the worktree root. Use .venv/bin/python. Per session allow one job, up to two logical CPUs, single-thread BLAS, 6 GiB RAM, 8 GiB additional storage and 45 minutes total compute unless the lead reallocates. Prediction timeout is 30 minutes within this budget. CPU only. Avoid solver sweeps, network downloads and unbounded jobs. Monitor time, memory and disk. Stop at the first budget or goal limit and log partial work. Never commit raw inputs, row-level predictions, private keys, credentials, environments, outputs embedded in notebooks, model binaries or large files. Review every export and keep individual tracked artifacts under 1 MiB.
