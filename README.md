# ROOT main website — Nift migration (faithful)

**Operation Hadron Banana · unofficial Nift Labs experiment · primary Nift v4.25.0; v4.24.0 compatibility retained**  
_Nift binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`; no Nift core changes._  
Not affiliated with, authorised by, sponsored by or endorsed by CERN or the upstream project.

## Pinned inputs and licences

- Upstream: https://github.com/root-project/web @ `9483c2b9478aa9c6a9c1cadc8398cfe54d3dab5f`
- Stack: Jekyll 4.2 + Minimal Mistakes + Liquid
- Rights: ROOT software LGPL-2.1-or-later; website content and third-party material retain upstream notices; upstream content is fetched by pinned revision rather than redistributed here.
- See `ATTRIBUTION.md`, `source/upstream.json`, `investigation/BASELINE.md` and `LICENSE`.

## Architecture

Direct source-native conversion of pinned Jekyll Markdown/HTML/Liquid, blog posts, releases collection and publications collection.

- Routes/corpus: 530 routes: 168 content pages, 69 blog posts, 275 releases, 86 publications + home/blog/404; exact parity with archived upstream sitemap snapshot (530 routes).
- Verification: Round 2: source-derived verifier 0 issues on both variants; negative controls 12/12; route parity 530/530 exact; Jekyll baseline route/title parity 512/530 titles, 433/530 heading sequences, 10 code mismatches documented; upstream Jekyll baseline built on Linode (10.67-12.59 s wall, 8.60-8.69 s internal).
- Performance (faithful, Round 2 Linode raw samples; no 95% CI; local Round 1 archive in campaign evidence): Round 2 Linode (raw samples, no 95% CI): cold 6.61 s vs Jekyll 10.67-12.59 s wall; settled no-change 0.802 s with 0 rebuilt in all 5 samples; doc edit 0.905 s (1 page); template edit 0.955 s (530 pages). Public 119.33 MB; generated 7.04 MB; search 1.67 MB. The Round 1 275-page first no-change rebuild was fixed and is no longer observed.

## Reproduce

```sh
pip install -r requirements.txt   # Python-Markdown/pymdownx/PyYAML/bs4/lxml as needed
PYTHONPATH=<deps> python3 scripts/publish.py --source-dir <pinned-root-web> --all --force; python3 scripts/verify.py --site public --source-dir <pinned-root-web> --sitemap-snapshot verification/upstream-sitemap-2026-12-30.xml
```

Generated contexts and output trees are gitignored. Upstream source is fetched at the pinned revision; see `investigation/BASELINE.md`.

## Known limitations

- Round 2 benchmarks were measured on a temporary Linode g6-dedicated-4 as raw samples without 95% CI; Round 1 local measurements are archived. See campaign `evidence/round2/` and `HANDOVER.md`. Expanded ROOT Reference has one known TOC anchor; Open Data batch maintenance differs on 2-3 of 31,671 routes for batches >=10. No generated output is committed.
- This is an experimental migration of the stated scope, not a claim of complete upstream replacement (see `investigation/KNOWN-DIVERGENCES.md`).
- No official CERN endorsement or production deployment is implied.

## Licence

Experiment tooling/templates Apache-2.0. Upstream content and scientific data remain under upstream terms/notices.

## Round 3
See `ROUND3.md` and `verification/` for Round 3 exact-reconciliation, zero-defect verification and Linode raw-sample results. Live report: https://lab.nift.dev/sites/cern/.


## Round 5

See [ROUND5.md](ROUND5.md) for Round 5 performance, exact 1–25,000 operation certification, task runner and browser results.

## Round 5.1

See [ROUND5.1.md](ROUND5.1.md) for the Round 5.1 performance, task-graph and verification changes.

## Round 6

See [ROUND6.md](ROUND6.md) for the Round 6 optimisation, adaptive maintenance and certification work.
