# Calibration-Aware Parameter Inference in Magic-Angle Twisted Bilayer Graphene

Machine Learning for Microscopy Hackathon 3 · December 15–17, 2026 · Challenge 2.3, [Cascade Hunters](https://omniscale-ai.github.io/cascade-hunters/)

Our objective is to infer twist angle θ, dielectric screening ε and tunnelling ratio w₀/w₁ from spectroscopy maps while accounting for uncertainty in the bias and gate-to-filling calibrations. This repository currently contains only the research environment and data checks.

## Setup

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
