# Lead protocol for Phase 2

Approved by the user in the Phase 2 launch on 2026-12-17. Lead checkout main, starting at
`fa18a9f236b0fe132e334d579085e25d02b9063a`. The project protocol v1 and user instruction govern.
No agent writes, blind inference, real measurements, retraining, new candidate, external transfer or submission.
Use `source env.sh`, `.venv/bin/python`, CPU 0,12, one job, single-thread math, 6 GiB RAM,
8 GiB additional disk, 2,700 elapsed compute seconds, worker timeout 1,800 s inside that budget.
Inspect timings, process peak RSS and storage between stages. Stop on material defects,
inconsistent evidence, leakage, loss of isolation, ownership conflict or budget. Keep all failures.

## Ordered gates

1. Read-only provenance and integrity checks against the four clean worktrees. Check the approved
   snapshots, commits, complete tuning records, hashes and decisions against the registered rules.
   Verify pinned dependency state and snapshot. The full checksum treats restricted files as opaque bytes.
   Omit tests/smoke.py because it loads real data. Run the shared unittest suite including its isolated fixtures.
2. If eligible, integrate the four reviewed tips without rewriting them. Verify existing A4 products by digest
   and numerical structure, install identical ignored copies in main. Audit the A2 fitted scalar and A3 config
   against training products. Run each method's tests. No scientific code or configuration edits.
3. Reproduce the locked tuning matrix in historical order A1, A2, A3, A4 with the canonical runner on
   the fixed 60. Use one shared baseline replay and one per distinct locked spec, including negative controls
   (27 method specs and one baseline). Compare full metric dictionaries and sorted CSV digests to the original
   randomized transports. Only aggregates and cryptographic digests, no reading tuning rows or reconstructing
   truth. No selection or changes. Investigate mismatches before advancing.
4. With complete checks, one canonical official development diagnostic per locked approach, in fixed order
   a1/extension, a2/window2, a3/core, a4/direct. Use the two identical Phase 0 official baseline runs
   reverified by checksum and scoring. Record all outcomes, no reranking, debugging or experimentation.
5. Only after these gates commit a formal five-way freeze under evaluation/freezes. Test whether weighted
   near hits improve over baseline on 240 fresh cascade-v1 draws (80 per level). Minimum gains of
   0.03/0.02/0.02/0.02 respectively. Secondary A1 vs A4. Use paired stratified bootstrap
   (20,000 replicates, seed 3102), adjust across five contrasts and distinguish practical from
   statistical support. Exact hits, parameter errors and time in that order resolve ties.
   One invocation only. Keep the private file in the runner's protected, ignored directory. No retry or
   inspection before completion. Stop on failure. See the formal freeze for the full decision and analysis.

## Initial lead ledger

Job `fc9db83b16c74fe6bc86878d113ccd08` covers the Phase 0 verification and pre-integration record audit.
Use the commit containing this plan. Run uv lock --offline --check, uv sync --offline --locked --check,
uv pip check --offline, evaluation.check . and unittest discover -s tests -v, then check the existing
records against the fixed roster. No new scientific comparisons. Expect identical pins and unchanged evaluator.
For all stages use dataset `1f0c22f34ede1c57dea3ca6ab28fa1e456cfeefc`, lock SHA-256
`49076b577022edcd26ab0c19927475c5fa533cfce9039e9b3201ef892fd1b7c9`,
starter `8939a6f1ddae4e637b2b1c8d1a9452294f72674d`. Job logs in ignored scratch/phase2.
