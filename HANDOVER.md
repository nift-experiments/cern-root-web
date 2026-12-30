# HANDOVER — ROOT main website (faithful)

## Status: verified migration complete for declared scope

- Pinned upstream: https://github.com/root-project/web @ `9483c2b9478aa9c6a9c1cadc8398cfe54d3dab5f`.
- Nift: certified v4.24.0, binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`, no core modifications.
- Verification: Round 2: source-derived verifier 0 issues on both variants; negative controls 12/12; route parity 530/530 exact; Jekyll baseline route/title parity 512/530 titles, 433/530 heading sequences, 10 code mismatches documented; upstream Jekyll baseline built on Linode (10.67-12.59 s wall, 8.60-8.69 s internal).
- Performance (Linode Round 2 raw samples; no 95% CI): Round 2 Linode (raw samples, no 95% CI): cold 6.61 s vs Jekyll 10.67-12.59 s wall; settled no-change 0.802 s with 0 rebuilt in all 5 samples; doc edit 0.905 s (1 page); template edit 0.955 s (530 pages). Public 119.33 MB; generated 7.04 MB; search 1.67 MB. The Round 1 275-page first no-change rebuild was fixed and is no longer observed.
- Evidence files: `verification/` (committed reports) and campaign `evidence/provenance.json`, `evidence/benchmarks_*.json`, `evidence/incremental_tests.json`.

## Entry points

- Preparation/publication scripts are under `scripts/` (see README reproduce commands).
- `mode.json` distinguishes faithful vs agent-optimised repository.
- `source/upstream.json` records pinned revision and scope.

## Current limitations / handover notes

- Round 2 timings are raw samples on one temporary Linode g6-dedicated-4 (no 95% confidence certification); Round 1 local measurements are retained in campaign evidence. The Linode was deleted and cleanup verified; see campaign PROGRESS/HANDOVER for exact cost. A future round can add ABBA repetitions and confidence intervals.
- Generated output and upstream source can be recreated from the pinned revision; large outputs are gitignored.
- See `investigation/KNOWN-DIVERGENCES.md` for explicit scope boundaries and divergences.
- Do not modify Nift core; report any core issue with a minimal reproduction separately.

## Round 3
See `ROUND3.md` and `verification/` for Round 3 exact-reconciliation, zero-defect verification and Linode raw-sample results. Live report: https://lab.nift.dev/sites/cern/.
