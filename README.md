# Cascade Hunters

**Inferring material parameters from magic-angle graphene tunnelling spectra**

Submission for Challenge 2.3 of the [Machine Learning for Microscopy Hackathon 3](https://kaliningroup.github.io/mic_hackathon_3/) (15–17 December 2026).

[Official challenge](https://omniscale-ai.github.io/cascade-hunters/) · [Dataset](https://huggingface.co/datasets/omniscale-ai/cascade-hunters/tree/1f0c22f34ede1c57dea3ca6ab28fa1e456cfeefc) · [Reproduce](#reproduce-the-selected-pipeline) · [Detailed results](notes/README.md)

## In brief

We tested four ways to recover material parameters from noisy, distorted tunnelling spectra. Our selected simulation-trained classifier achieved **97.50% weighted near hits** and **234/240 exact recoveries** on an independent synthetic holdout, versus 85.00% weighted near hits for the baseline on that same cohort.

However, the real experimental spectra were poorly matched by the theory grid. We find strong synthetic recovery but limited experimental identifiability.

**Official blind score: unknown.** The 240 official predictions were generated separately in one frozen pass.

## Four ways to read a cascade

The electronic cascade is a fingerprint of correlated electrons in magic-angle graphene. Its shape changes with material parameters, but also with gate calibration, broadening and noise.

**Input:** a bias-by-gate differential-conductance map.  
**Output:** twist angle θ (degrees), effective dielectric constant ε, and interlayer tunnelling ratio w₀/w₁.

Using 86 iterated perturbation theory (IPT) templates and synthetic measurement distortions, we compared:

| Approach | Idea | Implementation |
| --- | --- | --- |
| A1 · Calibration-aware matching | Fit the gate-to-filling calibration while matching the spectrum to each template. | [Code](approaches/a1/) · [Report](notes/a1/REPORT.md) |
| A2 · Weighted template inference | Combine nearby template candidates instead of choosing only the best match. | [Code](approaches/a2/) · [Report](notes/a2/report.md) |
| A3 · Physical feature matching | Match physically meaningful observables: peak energies, resets and pinning. | [Code](approaches/a3/) · [Report](notes/a3/report.md) |
| **A4 · Simulation-trained classifier** | Train on synthetic distortions; compress normalized conductance features with PCA and classify among the 86 parameter triples using a residual network. | [Code](approaches/a4/) · [Report](notes/a4/report.md) |

Each predictor sees one map at a time. Models were fitted on synthetic training maps and selected on a separate 60-map tuning set. The official development set was diagnostic only; it had no selection weight. [Evaluation protocol](docs/protocol.md) · [Synthetic generator](src/synthetic.py)

## Task 2 · Independent synthetic confirmation

All methods were [frozen](evaluation/freezes/phase2.json) before testing on 240 fresh synthetic maps (80 per difficulty). Near hits require θ within 0.02°, ε within one unit and the correct w₀/w₁, subject to the [scorer's tolerances](docs/protocol.md#evidence-and-comparison). Difficulty weights are 1:2:3.

| Frozen method | Points / 480 | Weighted near | Near / 240 | Exact / 240 |
| --- | ---: | ---: | ---: | ---: |
| Official baseline | 408 | 85.00% | 213 | 175 |
| A1 extension | 468 | 97.50% | 236 | 220 |
| A2 window2 | 410 | 85.42% | 214 | 173 |
| A3 core | 431 | 89.79% | 220 | 184 |
| **A4 direct** | **468** | **97.50%** | **236** | **234** |

![Synthetic recovery across five pipelines. A1 and A4 tie on weighted near hits; A4 has the highest exact recovery.](figures/curated/phase2/01-recovery.png)

**Why A4?** A1 and A4 tied on weighted near hits, both +12.50 percentage points over baseline. The adjusted 99% paired interval for A4 minus A1 was −4.38 to +4.38 percentage points. A4's higher exact recovery broke the tie. Its four misses were hard cases with the wrong tunnelling ratio.

This tests new distortions of known templates, not unseen materials or real samples. A4 provides no calibrated parameter uncertainties.

[Statistical report](notes/phase2/report.md) · [Aggregate results](results/curated/phase2/README.md) · [Selection audit](notes/phase2/audit.md) · [Official prediction record](notes/phase3/handoff.md)

## Tasks 1 and 3 · Where simulation falls short

We fitted four experimental scanning tunnelling microscopy (STM) maps using the IPT grid, allowing a separate monotone quadratic gate calibration for each candidate. These fits were [sealed](notes/phase4/freeze.json) before comparing with the reported twist angles and device assignments.

| STM panel | Grid θ | Grid ε | Grid w₀/w₁ | Reported θ | Best correlation |
| --- | ---: | ---: | ---: | ---: | ---: |
| Wong Fig. 1c, low resolution | 1.04° | 10 | 0.7 | 1.06° | 0.144 |
| Wong Fig. 1c, high resolution | 1.02° | 8 | 0.7 | 1.06° | 0.219 |
| Oh Fig. 1c, AA site | 1.06° | 10 | 0.8 | 1.13° | 0.065 |
| Choi Fig. 4a, AB site, scaled gate | 1.04° | 10 | 0.7 | 1.06° | 0.155 |

![Measured and modeled peak energies versus fitted filling for four STM scans. Several theoretical returns to the Fermi level are absent in the measured dominant peaks.](figures/curated/phase4/ridges.png)

- **Features:** Some branch energies and short pinned intervals agree, but no measured jump met the confirmed-return criterion. Real correlations (0.065–0.219) are below every synthetic training control (0.793–0.999, n = 60). The 5–20 meV band drove the preference in both Wong scans.
- **Repeat measurements:** The two Wong scans favor different triples, with three alternatives within 0.01 correlation of both maxima. The supplied Oh panel is a different device; see [device evidence](notes/phase4/report.md#which-device-was-repeated).
- **IPT vs. CT-QMC:** At 11.6 K, the symmetric CT-QMC reference has 70% of dominant peaks within 4 meV of zero on each side, vs. 50% for the closest total IPT spectrum. The energy window changes the preferred screening from ε = 6 to 10; solver and material effects are confounded.

**Conclusion:** These are grid matches, not confident measurements of dielectric screening or tunnelling. No off-grid solver sweep was performed.

[Experimental report](notes/phase4/report.md) · [Fit agreement figure](figures/curated/phase4/agreement.png) · [IPT vs. CT-QMC](notes/phase4/report.md#ipt-versus-ct-qmc) · [Numerical supplement](results/curated/phase4/tables.md)

## Reproduce the selected pipeline

Clone this repository with its full history. The verified setup uses Linux x86-64, Bash, Git, GNU Make, uv 0.9.3 and CPython 3.12.3.

```bash
git clone https://github.com/nileshgarg-tech/cascade-inference.git
cd cascade-inference
make install
make check
make figures
```

These commands verify the locked software, check the published aggregate evidence and regenerate all eight main comparison figures without raw datasets, weights or private holdout information. Installation needs network access or a populated dependency cache.

For tests requiring the pinned theory data, review the [data terms](NOTICE.md), then run:

```bash
make theory
make test
```

The frozen-worker integration test requires the verified A4 model binary (otherwise it skips); isolation requires Linux Landlock ABI 4+.

| To reproduce… | Start here |
| --- | --- |
| Selected A4 model weights | [Deterministic rebuild](docs/reproduction.md#rebuild-a4) · [Frozen configuration](configs/a4/direct.json) |
| Official Task 2 CSV | [One-pass reproduction procedure](docs/reproduction.md#task-2-official-procedure) · [Inference script](scripts/blind.py) |
| Experimental fits | [Experimental replication procedure](docs/reproduction.md#tasks-1-and-3-experimental-provenance) · [Fit code](approaches/phase4/) |
| Full method and evaluation history | [Research archive](notes/README.md) · [Reproduction guide](docs/reproduction.md) |

The submission CSVs, private records, raw data and trained weights are not distributed in Git. The model can be rebuilt from the pinned public theory library; the original spent synthetic holdout requires its private key.

## Attribution and reuse

We thank the [Cascade Hunters organizers](https://omniscale-ai.github.io/cascade-hunters/), contributors to the IPT library, Lorenzo Crippa for the CT-QMC references, and Wong, Oh, Choi and collaborators for the STM measurements. See [notices, source citations and reuse terms](NOTICE.md). The repository's original material does not have a project-wide license; upstream and data licenses apply to their respective material.
