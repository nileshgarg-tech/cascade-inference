# Calibration-Aware Parameter Inference in Magic-Angle Twisted Bilayer Graphene

Machine Learning for Microscopy Hackathon 3 · December 15–17, 2026 · Challenge 2.3, [Cascade Hunters](https://omniscale-ai.github.io/cascade-hunters/)

Our objective is to infer twist angle θ, dielectric screening ε and tunnelling ratio w₀/w₁ from spectroscopy maps while accounting for uncertainty in the bias and gate-to-filling calibrations.

**Phase 2 is complete.** The [scientific audit and confirmation report](notes/phase2/report.md) recommends the frozen `a4/direct` pipeline after a tie with `a1/extension` on weighted near hits. See the [aggregate tables](results/curated/phase2/README.md), [comparative figures](figures/curated/phase2/README.md) and [formal freeze](evaluation/freezes/phase2.json). The single confirmation cohort is spent. Blind inference and submission remain pending separate authorization.

Read [AGENTS.md](AGENTS.md) and the [evaluation and freeze protocol](docs/protocol.md) first. Prepared agent worktrees skip dataset setup and use only their local Python and shared read-only theory.

## Reproduce Phase 0 in the lead checkout

Use a clean main checkout on Linux x86-64 with Landlock ABI ≥ 4. From the provisioned project root run the following offline.

```bash
source env.sh
uv lock --offline --check
uv sync --offline --locked --check
uv pip check --offline
.venv/bin/python -m evaluation.check .
.venv/bin/python tests/smoke.py
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python -m evaluation.run dev baseline/official
```

Use the printed run directory in `.venv/bin/python -m cascade_hunters.score runs/<id>/baseline.official.csv`. The two [reviewed repeats](results/curated/baseline/) match the pinned example byte for byte. Each of the 60 predictions came from the starter's Baseline class.

| Dev level | Exact | Near |
| --- | ---: | ---: |
| Easy | 18/20 | 19/20 |
| Medium | 11/20 | 15/20 |
| Hard | 14/20 | 17/20 |

Weighted near-hit rate **0.833333**. Repeats on the same observations check reproducibility only.

## Repository map

| Path | Purpose |
| --- | --- |
| src/, evaluation/, scripts/, tests/ | Shared simulator utilities, official scoring harness, provisioning and checks |
| approaches/, configs/, notes/ | One namespace per assignment for code, variant JSON and lab records |
| runs/, scratch/, artifacts/ | Local immutable run evidence, temporary work and hash-pinned training products |
| results/curated/, figures/curated/ | Reviewed aggregate records and figures |
| docs/, notebooks/, submission/ | Protocol, shared notebooks and lead-only local final packaging |

## Parallel sessions

The primary tree stays on main. The lead can add another slot from a verified commit with `scripts/add-agent a5 "$(git rev-parse HEAD)"` from the primary root. Run provisioning serially. It creates a new agent/a5 branch and sibling ../cascade-agents/a5, copies the pinned environment from the offline uv cache and links only the shared read-only theory mirror. Use a fresh slug each time. Reassign resources before exceeding four active slots. Worktrees share Git internals. Review any requested permission for a local commit and limit it to the assigned branch and paths.

For every current or future `agent/<slug>`, save one completed [assignment](GOAL_TEMPLATE.md) at `../cascade-agents/<slug>/GOAL.md` relative to the primary checkout. This is the agent worktree's root. Git ignores only the root handoff so it stays local and keeps the evaluator's clean-checkout check intact. The agent commits the approved text under `notes/<slug>/GOAL.md` for reproducibility. Keep it suitable for version control. New clones need a fresh handoff.

Start one command per terminal from the main repository root. These prompts authorize autonomous work on the current goal. For an existing session, send the corresponding prompt directly. If the goal is missing or inconsistent, the agent stops. Each revision requires fresh authorization.

```bash
(cd ../cascade-agents/a1 && taskset -c 0,12 codex -s workspace-write -a on-request 'Read AGENTS.md and ./GOAL.md. I authorize autonomous research on this goal in agent/a1 within the agreed limits.')
(cd ../cascade-agents/a2 && taskset -c 2,13 codex -s workspace-write -a on-request 'Read AGENTS.md and ./GOAL.md. I authorize autonomous research on this goal in agent/a2 within the agreed limits.')
(cd ../cascade-agents/a3 && taskset -c 4,14 codex -s workspace-write -a on-request 'Read AGENTS.md and ./GOAL.md. I authorize autonomous research on this goal in agent/a3 within the agreed limits.')
(cd ../cascade-agents/a4 && taskset -c 6,15 codex -s workspace-write -a on-request 'Read AGENTS.md and ./GOAL.md. I authorize autonomous research on this goal in agent/a4 within the agreed limits.')
```

These CPU masks suit this 16-logical-CPU, 46 GiB host. No working GPU was detected. Per agent allow one job, two logical CPUs, 6 GiB RAM, 8 GiB new files and 45 compute minutes. Run `source env.sh` in each shell. It limits numerical library threads to one. Use `.venv/bin/python -m evaluation.check theory` in agent trees. The full snapshot and smoke checks are lead-only.

## Initial lead setup on a new machine

Run from the repository root in Bash with Git and uv installed. The lockfile pins the [official starter with Jupyter](https://github.com/omniscale-ai/cascade-hunters/tree/8939a6f1ddae4e637b2b1c8d1a9452294f72674d). The [December 15 dataset](https://huggingface.co/datasets/omniscale-ai/cascade-hunters/tree/1f0c22f34ede1c57dea3ca6ab28fa1e456cfeefc) occupies about 299 MB under `data/`.

```bash
source env.sh
uv sync --locked --python 3.12
uv pip check
uv run --locked hf download omniscale-ai/cascade-hunters --repo-type dataset \
  --revision "$CASCADE_REVISION" --local-dir "$CASCADE_HUNTERS_DATA" --max-workers 8
uv run --locked hf cache verify omniscale-ai/cascade-hunters --repo-type dataset \
  --revision "$CASCADE_REVISION" --local-dir "$CASCADE_HUNTERS_DATA" \
  --fail-on-missing-files --fail-on-extra-files
uv run --locked --offline python tests/smoke.py
```

In each new shell, run `source env.sh` before starting `uv run --locked jupyter lab`. This directs the starter to the pinned local snapshot. Without that setting, its loaders can fetch the latest revision.

The smoke test loads one development example, one mirrored IPT cascade and one Wong 2020 panel. Blind data checks cover file integrity and counts only. Skip the upstream notebooks’ install commands to preserve the pinned environment. Notebook 02 processes blind data and notebook 03 runs the solver.

## Credits

Andrey Ustyuzhanin (Constructor) organized the challenge with Tim Wehling, Alexander Lichtenstein and Lorenzo Crippa (University of Hamburg). Crippa provided the CT-QMC references. Follow the dataset READMEs for citations and reuse terms. Xiao 2026 and Yu 2022 require author permission for redistribution.
