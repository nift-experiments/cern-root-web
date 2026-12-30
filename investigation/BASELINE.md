# Baseline — ROOT main website (faithful)

- Upstream repository: https://github.com/root-project/web
- Pinned commit: `9483c2b9478aa9c6a9c1cadc8398cfe54d3dab5f`
- Upstream technology: Jekyll 4.2 + Minimal Mistakes + Liquid
- Licence/rights: ROOT software LGPL-2.1-or-later; website content and third-party material retain upstream notices; upstream content is fetched by pinned revision rather than redistributed here.
- Source model: Direct source-native conversion of pinned Jekyll Markdown/HTML/Liquid, blog posts, releases collection and publications collection.
- Corpus counts: 530 routes: 168 content pages, 69 blog posts, 275 releases, 86 publications + home/blog/404; exact parity with archived upstream sitemap snapshot (530 routes).
- Nift version: v4.24.0 (certified release; binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`)

## Reproduction boundary

Generation/verification commands are listed in the repository README. Upstream source is acquired at the pinned commit and never modified. Outputs, generated contexts and local toolchains are gitignored. Where upstream generators are retained (Doxygen XML for C++, MkDocs baseline for CMS comparison), their role and measured cost are documented in the campaign report.

## Verification evidence

0 issues across 528 compared pages, 557 source-derived code block checks, internal links/anchors, search membership, sitemap and metadata; negative controls 12/12 detected. Upstream Jekyll local baseline was not reproducible because Ruby native build headers were unavailable on this host; route parity uses archived upstream sitemap snapshot 2026-12-30 and source-derived checks. Production CI command is documented in BASELINE.md.

## Benchmark evidence (local workstation; not Linode-certified)

Local workstation medians: cold full 3.389 s (prepare 3.244 s, build 0.144 s), settled no-change 0.431 s (0 pages on settled runs; first post-cold pass rebuilt 275 release pages, recorded honestly), single doc edit 0.367 s (1 page), template edit 0.493 s (530 pages).
