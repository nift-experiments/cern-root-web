# HANDOVER — ROOT main website (faithful)

## Status: verified migration complete for declared scope

- Pinned upstream: https://github.com/root-project/web @ `9483c2b9478aa9c6a9c1cadc8398cfe54d3dab5f`.
- Nift: certified v4.24.0, binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`, no core modifications.
- Verification: 0 issues across 528 compared pages, 557 source-derived code block checks, internal links/anchors, search membership, sitemap and metadata; negative controls 12/12 detected. Upstream Jekyll local baseline was not reproducible because Ruby native build headers were unavailable on this host; route parity uses archived upstream sitemap snapshot 2026-12-30 and source-derived checks. Production CI command is documented in BASELINE.md.
- Performance (local host, NOT Linode-certified): Local workstation medians: cold full 3.389 s (prepare 3.244 s, build 0.144 s), settled no-change 0.431 s (0 pages on settled runs; first post-cold pass rebuilt 275 release pages, recorded honestly), single doc edit 0.367 s (1 page), template edit 0.493 s (530 pages).
- Evidence files: `verification/` (committed reports) and campaign `evidence/provenance.json`, `evidence/benchmarks_*.json`, `evidence/incremental_tests.json`.

## Entry points

- Preparation/publication scripts are under `scripts/` (see README reproduce commands).
- `mode.json` distinguishes faithful vs agent-optimised repository.
- `source/upstream.json` records pinned revision and scope.

## Current limitations / handover notes

- All published timings in this campaign are local exploratory measurements. No Linode instance was provisioned; estimated Linode expenditure for this campaign is US$0.00. A future round should repeat the benchmark matrix on a Linode per campaign protocol.
- Generated output and upstream source can be recreated from the pinned revision; large outputs are gitignored.
- See `investigation/KNOWN-DIVERGENCES.md` for explicit scope boundaries and divergences.
- Do not modify Nift core; report any core issue with a minimal reproduction separately.
