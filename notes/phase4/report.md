# Experimental cascades in twisted bilayer graphene

**Checkpoint draft.** The [handoff](handoff.md) lists the remaining writing
and verification. The [numerical supplement](../../results/curated/phase4/tables.md)
contains the frozen comparisons. All estimates describe the closest available
IPT grid points. The data do not support calibrated experimental uncertainties.

## Findings to carry into the report

- The primary spectral correlations span 0.065–0.219 across four measured
  maps, below the minimum of 0.793 on 60 synthetic training controls.
  Near-zero energies contribute negatively in each case.
- The actual repeat is Wong Fig. 1c at two resolutions. Its optima differ
  by 0.02° and two ε units. Three triples lie within 0.01 of both maxima.
  The [Oh Fig. 1 caption](https://arxiv.org/pdf/2109.13944#page=12)
  assigns panels c and d to Oh device A. Its
  [sample preparation section](https://arxiv.org/pdf/2109.13944#page=16)
  identifies Oh **B** as Wong **A**. The supplied Oh scan cannot serve
  as a cross-paper repeat. Treat Choi at an AB site as a stress test.
- In symmetric 11.6 K CT-QMC group 2 the dominant peak is within 4 meV of
  zero at 70% of sampled fillings on each side. The nearest IPT total gives
  50%. Its first departure coincides with QMC but its return is later.
  Widening the energy range changes the best total-spectrum ε from 6 to
  10. The reference material triple is unverified. A solver-only correction
  or a measured dielectric constant would be unwarranted.

## Figures from the first review

[Peak energies](../../figures/curated/phase4/ridges.png) compare the dominant
branch on 30 points per covered side for four STM scans with the selected
IPT spectrum. [Fit agreement](../../figures/curated/phase4/agreement.png)
shows correlations, the full range and median for 60 controls and the
14 of 86 triples within 0.03 of both Wong optima.
[Screening](../../figures/curated/phase4/screening.png) compares group 2
with 86 IPT totals. Shading shows grid extent or stated thresholds.
No shading or range is a confidence interval. All figures are derived
summaries from the [review code](../../approaches/phase4/review.py) at
`4842f9b`, run `p4-bbf9bf9e3ab443c7a350cff62776b6d8`.

## Data credits

The [pinned dataset](https://huggingface.co/datasets/omniscale-ai/cascade-hunters/blob/1f0c22f34ede1c57dea3ca6ab28fa1e456cfeefc/README.md)
supplies converted spectra. The three STM sources and generated IPT
data use [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
We normalized and smoothed spectra, extracted peaks and compared them
at common energies and calibrated fillings. No input spectra are distributed.

- D. Wong et al., [Nature 582, 198 (2020)](https://doi.org/10.1038/s41586-020-2339-0)
  and [Zenodo data](https://doi.org/10.5281/zenodo.3653524).
- M. Oh et al., [Nature 600, 240 (2021)](https://doi.org/10.1038/s41586-021-04121-x)
  and [Zenodo data](https://doi.org/10.5281/zenodo.5722484).
- Y. Choi et al., [Nature Physics 17, 1375 (2021)](https://doi.org/10.1038/s41567-021-01359-0)
  and [Zenodo data](https://zenodo.org/records/5173159).
- [Cascade Hunters IPT](https://github.com/omniscale-ai/tbg-ipt), THF parameters
  from [Călugăru et al.](https://arxiv.org/abs/2303.03429). CT-QMC
  supplied by Lorenzo Crippa, University of Hamburg. See
  [Rai, Crippa et al. (2024)](https://doi.org/10.1103/PhysRevX.14.031045)
  and [Datta et al. (2023)](https://doi.org/10.1038/s41467-023-40754-4)
  for the eight-band comparison.
