# A3 ledger of training, exploratory and failed jobs outside the runner (append-only)

Common fields unless stated: owner a3; data revision `1f0c22f34ede1c57dea3ca6ab28fa1e456cfeefc`; lock SHA-256
`49076b577022edcd26ab0c19927475c5fa533cfce9039e9b3201ef892fd1b7c9`; CPU mask 4,14; single-thread BLAS via env.sh.
Wall time and peak RSS come from `/usr/bin/time` in the ignored wrapper `scratch/a3/timed.sh`.

## E1 · 5ff950cdbda145e1b7be50360bfd6107 · theory exploration

- Plan (written 2026-12-17T08:36:17Z, before computing): exploratory, theory only. Hypothesis: clean nominal
  renders show resolvable low-energy ridges, resets near integer fillings and pinned windows whose geometry
  varies with (theta, eps, r). Purpose: choose extraction support and thresholds. No training, tune, dev or blind
  data. Comparator: none. Command `.venv/bin/python approaches/a3/explore_theory.py`. Seeds: none (deterministic).
  Git SHA: commit containing `approaches/a3/explore_theory.py` (recorded below).
- Git SHA `9fab03d8fad69fb63d359f0e61318f4ef08fa6e3`. Status complete, 4.4 s wall, < 190 MiB.
- Result (descriptive, theory only): 86 cascades; theta 1.00-1.10 step 0.02; r=0.8 has eps 4-10 step 1 (7 values),
  r=0.7/0.9 have eps {4,6,8,10}; (1.10, 0.7) absent. Energy grid -300..300 meV step 0.25; nu grid step 0.1,
  mirrored to |nu| <= 3.7-4.0 (nu_max varies by cascade). In clean nominal renders, the dominant peak pins near
  E_F (|E| < 3 meV) after each reset, drifts to negative energy, then jumps back to E_F. Resets lie at
  nu ~ 1.3-1.45, 2.3-2.6 and 3.0-3.75 and move with all three parameters (e.g. th1.04 r0.8: eps4 1.42/2.58/3.63,
  eps10 1.32/2.48/3.21; th1.04 eps6: r0.7 1.32/2.27/3.00, r0.9 1.42/2.58/3.74). Excursion depth before reset is
  ~ -45 meV at eps4 and ~ -25 meV at eps10. Argmax tracking also flips sign at nu=0 (symmetric pair), which must not
  be mistaken for a reset. Interpretation: geometry alone is likely degenerate across (theta, eps, r); energy
  depth adds an eps-dominated axis. Follow-up: E2 visual inspection of clean and distorted maps.
