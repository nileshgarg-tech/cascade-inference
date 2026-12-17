# Cascade Hunters · Inferring material parameters from tunnelling spectra

Near the magic angle, scanning tunnelling spectroscopy of twisted bilayer graphene reveals cascades in the electronic spectrum as the carrier density changes. Twist angle affects the bands, dielectric screening changes the interaction scale, and the ratio of interlayer tunnelling amplitudes changes the shape of the bands. Bias and gate calibration, broadening and noise can obscure these signatures. We estimate the twist angle θ in degrees, the dielectric constant ε and the tunnelling ratio w₀/w₁ from one bias-by-gate map.

This project addresses Challenge 2.3 of the December 2026 Machine Learning for Microscopy Hackathon. We use the organizer’s self-consistent iterated perturbation theory (IPT) library and scoring rules. [Challenge](https://omniscale-ai.github.io/cascade-hunters/) · [Pinned starter](https://github.com/omniscale-ai/cascade-hunters/tree/8939a6f1ddae4e637b2b1c8d1a9452294f72674d) · [Pinned dataset](https://huggingface.co/datasets/omniscale-ai/cascade-hunters/tree/1f0c22f34ede1c57dea3ca6ab28fa1e456cfeefc)

## Four approaches

| Finalist | Hypothesis and finding |
| --- | --- |
| A1 · Calibration-aware template matching | Profiling a monotone quadratic gate-to-filling law per template should recover features shifted by calibration. Training controls support correcting the gate scale. They leave the incremental benefit of curvature unresolved. [A1 report](notes/a1/REPORT.md) |
| A2 · Weighted multi-template inference | Similarity weights can quantify ambiguity and improve the choice of grid point. The selected two-template rule gained 0.42 percentage points in weighted near hits and lost two exact hits versus baseline. Full-grid spreads ranked error risk descriptively and covered θ and ε jointly on 225/240 holdout maps within ±2 reported sigmas. [A2 report](notes/a2/report.md) |
| A3 · Physics-based feature matching | Energy differences across resets and within a filling cycle should carry material information despite gate shifts. Relative energies were more discriminating than gate geometry in training diagnostics. The method gained on hard miscalibrated maps and lost hits under broadening. [A3 report](notes/a3/report.md) |
| A4 · Simulation-trained classification | A classifier trained on distorted spectra can learn to recognize the underlying IPT class. It uses pooled, normalized interior conductance, a 112-dimensional PCA projection and an 86-class residual classifier. All four holdout near misses involved the tunnelling ratio. [A4 report](notes/a4/report.md) |

## Evidence and selection

The four independent studies fitted transforms and models on labeled synthetic training draws and selected configurations on a fixed 60-map synthetic tuning set. The lead audited and replayed the locked configurations, then evaluated each finalist once on the 60 official development maps with zero selection weight. A single independent 240-map synthetic cohort was drawn after the formal freeze. Each method received the same maps in randomized order. An isolated worker received only physical arrays and frozen training products. The lead kept identifiers, labels and keys outside the worker. [Protocol](docs/protocol.md) · [Independent audit](notes/phase2/audit.md) · [Formal freeze](evaluation/freezes/phase2.json)

| Frozen pipeline | Weighted near | Near / 240 | Exact / 240 | Paired gain vs baseline |
| --- | ---: | ---: | ---: | ---: |
| Official baseline | 85.00% | 213 | 175 | — |
| A1 extension | 97.50% | 236 | 220 | +12.50 pp |
| A2 window2 | 85.42% | 214 | 173 | +0.42 pp |
| A3 core | 89.79% | 220 | 184 | +4.79 pp |
| **A4 direct** | **97.50%** | **236** | **234** | **+12.50 pp** |

**Independent synthetic holdout.** Near recovery requires θ within 0.02°, ε within one unit and the correct tunnelling ratio, subject to the pinned scorer’s numerical tolerances. Difficulty weights 1, 2 and 3 give a denominator of 480 points. A1 and A4 both met their preregistered gain and adjusted evidence requirements against baseline. The paired A4–A1 weighted difference was 0.00 pp with a 99% Bonferroni bootstrap interval of [−4.38, +4.38] pp. The interval leaves practically meaningful effects in both directions plausible. A4 was selected by the first tie-breaker, exact recovery of all three coordinates. A1 and A4 missed different hard cases. [Full comparison and statistical analysis](notes/phase2/report.md) · [Aggregate tables](results/curated/phase2/README.md)

![Weighted near and exact recovery on the independent synthetic holdout](figures/curated/phase2/01-recovery.png)

![Paired weighted score differences with pointwise and adjusted intervals](figures/curated/phase2/02-paired.png)

The cohort contains fresh distortions of the same 86 IPT entries available to the pipelines, with 81 distinct triples observed. Paired uncertainty estimates condition on this library, simulator and fixed fits. The scores give no direct evidence for unseen material parameters, independent solvers or real measurements. A4’s fitted classifier reached its planned optimizer iteration cap. Its calibration temperature does not alter its class decision, and it exports no uncertainty estimates. The official blind CSV is a separate, locally retained prediction product. Its ground truth and score are unavailable.

## Reproduce the selected pipeline

Use a clean lead or independently cloned main checkout on Linux x86-64 with Landlock ABI 4 or later. The verified environment used CPython 3.12.3 and uv 0.9.3. Provision the locked packages and the pinned dataset from the project root.

```bash
source env.sh
uv sync --locked --python 3.12.3
uv run --locked hf download omniscale-ai/cascade-hunters --repo-type dataset \
  --revision "$CASCADE_REVISION" --local-dir "$CASCADE_HUNTERS_DATA" --max-workers 8
```

After provisioning, use the local pinned interpreter and a single numerical-library thread. The rebuild uses cascade-v1 training parents 0–4127, seed 31 and a separate calibration partition at indices 24000–24239. It works in ignored scratch and checks the product against the frozen SHA-256. On a fresh clone use `--install` to place the verified binary at `artifacts/a4/direct_s31.npz`. Omit that flag to verify regeneration while preserving an existing model.

```bash
source env.sh
umask 077
mkdir -p scratch
export TMPDIR="$PWD/scratch" UV_OFFLINE=1 HF_HUB_OFFLINE=1
uv lock --offline --check
uv sync --offline --locked --check
uv pip check --offline
.venv/bin/python -m scripts.rebuild_a4 --install
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python -m unittest -v approaches.a4.test_a4 notes.phase2.test_stats
```

The frozen model SHA-256 is `b1ba3d7943a9ee598b4965f4cbbfa0f4b3d04f107b6e195f942074ceabee8f9f`. Bitwise regeneration depends on the numerical stack and can be sensitive to hardware. The verifier stops on any mismatch.

The format tests run on synthetic fixtures. For a separately authorized blind reproduction with no prior attempt in that checkout, use the same environment and execute the following once. The script verifies the snapshot as bytes, checks the freeze, invokes the same isolated predictor and validates all 240 rows with the official `id,theta,eps,w0w1` header. The CSV and private provenance stay under ignored `submission/`. Preserve the attempt record, including failures. [Local execution and verification record](notes/phase3/handoff.md)

```bash
.venv/bin/python -m scripts.blind --authorized-once
```

## Repository guide

| Path | Contents |
| --- | --- |
| `approaches/`, `configs/`, `notes/a1/`–`notes/a4/` | Four independent methods, configurations, assignments and full research records |
| `src/`, `evaluation/`, `tests/` | Synthetic generator, isolated evaluation, official scoring and software tests |
| `notes/phase2/`, `evaluation/freezes/` | Scientific decisions, provenance, paired analysis and original freeze |
| `scripts/`, `notes/phase3/` | Artifact reproduction, blind CSV packaging and handoff |
| `results/curated/`, `figures/curated/` | Reviewed aggregate data and reproducible figures |

The [figure guide](figures/curated/phase2/README.md) includes commands to regenerate the graphics from aggregate data alone. The independent synthetic cohort is spent. The repository records the official blind format and inference procedure. Challenge submission and any public release require separate authorization. [Governance](AGENTS.md) · [Official submission instructions](https://github.com/omniscale-ai/cascade-hunters/blob/8939a6f1ddae4e637b2b1c8d1a9452294f72674d/submissions/README.md)

## Attribution and reuse

Andrey Ustyuzhanin (Constructor) organized the challenge with Tim Wehling, Alexander Lichtenstein and Lorenzo Crippa (University of Hamburg). Crippa provided the CT-QMC reference spectra. See G. Rai, L. Crippa et al., *Phys. Rev. X* **14**, 031045 (2024), and D. Călugăru et al., arXiv:2303.03429 for solver and parameter provenance. [Theory and figure credits](figures/curated/phase2/README.md)

The official starter uses the MIT license. The dataset card identifies generated IPT and pseudo-experiment data as CC BY 4.0. Experimental source files have separate terms and may require permission for redistribution. Consult the pinned dataset card and the relevant source README before reusing any dataset files. This repository ships aggregate statistics and original figures. [Dataset card and terms](https://huggingface.co/datasets/omniscale-ai/cascade-hunters/blob/1f0c22f34ede1c57dea3ca6ab28fa1e456cfeefc/README.md)
