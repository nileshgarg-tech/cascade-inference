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
