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

Round 2: source-derived verifier 0 issues on both variants; negative controls 12/12; route parity 530/530 exact; Jekyll baseline route/title parity 512/530 titles, 433/530 heading sequences, 10 code mismatches documented; upstream Jekyll baseline built on Linode (10.67-12.59 s wall, 8.60-8.69 s internal).

## Benchmark evidence (temporary Linode Round 2 raw samples; R1 local in archive)

Round 2 Linode (raw samples, no 95% CI): cold 6.61 s vs Jekyll 10.67-12.59 s wall; settled no-change 0.802 s with 0 rebuilt in all 5 samples; doc edit 0.905 s (1 page); template edit 0.955 s (530 pages). Public 119.33 MB; generated 7.04 MB; search 1.67 MB. The Round 1 275-page first no-change rebuild was fixed and is no longer observed.
