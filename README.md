# Cascade Hunters

**Can a single tunnelling map identify the material parameters of twisted bilayer graphene?**

Near the magic angle, the strongest features in a tunnelling spectrum move, linger near the Fermi level, then jump as electrons fill the bands. These *cascades* carry information about band structure and interactions. A shift in the gate calibration can also move an apparent jump. We tested how much of the material information survives calibration errors, broadening and noise.

Given a bias-by-gate differential conductance map, we estimate twist angle θ (degrees), effective dielectric constant ε and interlayer tunnelling ratio w₀/w₁. This repository covers Tasks 1–3 of [Cascade Hunters, ML for Microscopy Hackathon 3](https://github.com/omniscale-ai/cascade-hunters/tree/8939a6f1ddae4e637b2b1c8d1a9452294f72674d).

| Question | Finding |
| --- | --- |
| **Task 2** · Can we recover a known simulated material? | A4 and A1 each scored **97.50% weighted near hits on an independent synthetic holdout**. A4 recovered 234 of 240 triples exactly. **The official blind score is unknown.** |
| **Task 1** · What does the theory explain? | The model captures some branch energies and short intervals of pinning. The observed peak sequence and electron–hole asymmetry are harder to reproduce. |
| **Task 3** · Can we identify a real sample? | All four scanning tunnelling microscopy (STM) fits fell below the synthetic control range in spectral correlation. Two scans of the same device favored different triples. The grid matches leave the physical parameters poorly identified. |

[Reproduce the results](#reproduce-the-selected-pipeline) · [Synthetic study](notes/phase2/report.md) · [Experimental study](notes/phase4/report.md) · [Research archive](notes/README.md)

## Four ways to read a cascade

We used the organizer's library of 86 spectra calculated with iterated perturbation theory (IPT). The [simulator](src/synthetic.py) turns these clean spectra into synthetic measurements. Each method receives one map in isolation. Training draws determine fitted transforms and models. A common 60-map tuning set determined the four finalists. The official 60-map development set served as a diagnostic with zero selection weight.

| Approach | What the method uses | What we learned |
| --- | --- | --- |
| [A1 · Calibration-aware matching](notes/a1/REPORT.md) | Fits a monotone quadratic gate-to-filling law for each template. | Correcting gate scale helped. The additional contribution of curvature remains unresolved. |
| [A2 · Weighted templates](notes/a2/report.md) | Uses similarity weights to choose a grid point covering likely neighbors. | On synthetic confirmation, the two-template rule gained two weighted points over baseline and lost two exact hits. |
| [A3 · Physical features](notes/a3/report.md) | Matches peak energies, resets and pinned intervals. | Relative energies were informative in training. A3 gained near hits under miscalibration and lost them under broadening. |
| [A4 · Simulation-trained classifier](notes/a4/report.md) | Pools normalized conductance, projects 1,476 features onto 112 principal components and classifies 86 triples with a residual network. | All four synthetic holdout misses were hard cases with the wrong tunnelling ratio. The fit reached its iteration cap. It provides no calibrated uncertainty. |

## Task 2 · Independent synthetic confirmation

After the [freeze](evaluation/freezes/phase2.json), all five pipelines saw the same 240 fresh simulations, 80 at each difficulty. A near hit requires θ within 0.02°, ε within one unit and the right tunnelling ratio, subject to the [scorer's numerical tolerances](docs/protocol.md#evidence-and-comparison). Easy, medium and hard hits earn one, two and three points. Exact recovery requires agreement on all three coordinates.

| Frozen method | Points / 480 | Weighted near | Near / 240 | Exact / 240 |
| --- | ---: | ---: | ---: | ---: |
| Official baseline | 408 | 85.00% | 213 | 175 |
| A1 extension | 468 | 97.50% | 236 | 220 |
| A2 window2 | 410 | 85.42% | 214 | 173 |
| A3 core | 431 | 89.79% | 220 | 184 |
| **A4 direct** | **468** | **97.50%** | **236** | **234** |

![Synthetic recovery across five pipelines. A1 and A4 tie on weighted near hits, while A4 has the highest exact recovery.](figures/curated/phase2/01-recovery.png)

Both leaders gained 12.50 percentage points over baseline and passed the prespecified evidence checks. They missed different maps. Their paired weighted difference was zero, with a Bonferroni-adjusted 99% bootstrap interval from −4.38 to +4.38 percentage points. **Exact recovery broke the tie in favor of A4.** The interval still allows meaningful differences in either direction.

The holdout sampled fresh distortions of known templates, with 81 distinct triples represented. Its uncertainty estimates condition on the generator, library and fitted models. Performance on unseen materials, other solvers and real devices remains open. The separate official run produced a private 240-row prediction file. No blind answers were available.

[Aggregate counts and paired comparisons](results/curated/phase2/README.md) · [Selection audit](notes/phase2/audit.md) · [Difficulty and failure analysis](figures/curated/phase2/README.md) · [Official prediction record](notes/phase3/handoff.md)

## Tasks 1 and 3 · Where simulation falls short

For real STM maps, the predeclared primary method profiled gate calibration independently for each IPT template. It maximized Pearson correlation on normalized, smoothed maps over ±36 meV. We [sealed the fits](notes/phase4/freeze.json) before comparing them with reported angles and device assignments. The proposed Wong–Oh comparison, nominal instrument priors and unlinked scan ranges were known beforehand.

| STM panel | Grid θ | Grid ε | Grid w₀/w₁ | Reported θ | Best correlation |
| --- | ---: | ---: | ---: | ---: | ---: |
| Wong Fig. 1c, low resolution | 1.04° | 10 | 0.7 | 1.06° | 0.144 |
| Wong Fig. 1c, high resolution | 1.02° | 8 | 0.7 | 1.06° | 0.219 |
| Oh Fig. 1c, AA site | 1.06° | 10 | 0.8 | 1.13° | 0.065 |
| Choi Fig. 4a, AB site, scaled gate | 1.04° | 10 | 0.7 | 1.06° | 0.155 |

![Measured and modeled peak energies against fitted filling for four STM scans. Several predicted returns to the Fermi level are missing in the measurements.](figures/curated/phase4/ridges.png)

The best real-map correlations range from **0.065 to 0.219**, compared with **0.793 to 0.999** on 60 synthetic training controls. No measured jump passed the confirmed-return rule. For both Wong scans, the 5–20 meV band contributed most to the lead over the runner-up.

- **Device consistency.** The two Wong scans are the repeat. Three grid points lie within 0.01 correlation of both optima. The supplied Oh panel shows a different device, with a reported angle beyond the 1.10° grid limit. Choi's fit assumes a tenfold gate rescaling at an AB site. [Device evidence](notes/phase4/report.md#which-device-was-repeated)
- **Solver dependence.** In the symmetric 11.6 K continuous-time quantum Monte Carlo (CT-QMC) reference, the dominant peak lies within 4 meV of zero at 70% of sampled fillings on each side. The nearest total IPT spectrum gives 50%. Widening the energy window from ±36 to ±60 meV shifts the best total-spectrum ε from 6 to 10. Model and material differences prevent isolating a solver-only correction. [Comparison](notes/phase4/report.md#ipt-versus-ct-qmc)
- **Interpretation.** These are descriptive grid maxima. Correlation gaps have no calibrated coverage. We cannot identify a unique dielectric constant or tunnelling ratio from these scans. [Numerical supplement](results/curated/phase4/tables.md)

![The four real correlations fall below the synthetic controls. The two Wong scans have several competitive grid points in common.](figures/curated/phase4/agreement.png)

## Reproduce the selected pipeline

From the root of a Git clone, use Bash, GNU Make, Git, uv and Python 3.12. The tested stack used uv 0.9.3 and CPython 3.12.3 on Linux x86-64. Isolated prediction tests require Landlock ABI 4 or later. The first step needs upstream package access or a populated cache.

```bash
make install
make check
make figures
```

These steps check the locked dependencies, verify the aggregate evidence and regenerate all eight Phase 2 and Phase 4 figures in ignored scratch. They require no dataset, model binary or private key.

For the software tests, first review the [dataset terms](NOTICE.md). The following downloads only the pinned theory subtree if absent, verifies its digest and runs the fixture suites. The full frozen-worker test skips when the verified A4 binary is absent.

```bash
make theory
make test
```

For an authorized model reconstruction on a clean, full-history `main` clone containing the original freeze, use the [rebuild instructions](docs/reproduction.md#rebuild-a4). The [reproduction guide](docs/reproduction.md) also covers input acquisition, experimental replication, platform limits and the separately gated official CSV procedure. The spent synthetic cohort and the original private records remain under lead custody.

## Attribution and reuse

The [research archive](notes/README.md) connects methods, configs, plans, logs, negative results, figures and frozen records. The [protocol](docs/protocol.md) and [working agreement](AGENTS.md) document the evaluation boundaries.

We thank the Cascade Hunters organizers and the authors of the IPT library, Lorenzo Crippa for the CT-QMC references, and Wong, Oh, Choi and collaborators for the underlying STM data. See [notices, citations and reuse terms](NOTICE.md) for the pinned software license, source datasets and transformations.
