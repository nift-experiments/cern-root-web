# ROOT main website — Nift migration (faithful)

**Operation Hadron Banana · unofficial Nift Labs experiment · certified Nift v4.24.0**  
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
- Verification: 0 issues across 528 compared pages, 557 source-derived code block checks, internal links/anchors, search membership, sitemap and metadata; negative controls 12/12 detected. Upstream Jekyll local baseline was not reproducible because Ruby native build headers were unavailable on this host; route parity uses archived upstream sitemap snapshot 2026-12-30 and source-derived checks. Production CI command is documented in BASELINE.md.
- Performance (faithful, local workstation, **not Linode-certified**): Local workstation medians: cold full 3.389 s (prepare 3.244 s, build 0.144 s), settled no-change 0.431 s (0 pages on settled runs; first post-cold pass rebuilt 275 release pages, recorded honestly), single doc edit 0.367 s (1 page), template edit 0.493 s (530 pages).

## Reproduce

```sh
pip install -r requirements.txt   # Python-Markdown/pymdownx/PyYAML/bs4/lxml as needed
PYTHONPATH=<deps> python3 scripts/publish.py --source-dir <pinned-root-web> --all --force; python3 scripts/verify.py --site public --source-dir <pinned-root-web> --sitemap-snapshot verification/upstream-sitemap-2026-12-30.xml
```

Generated contexts and output trees are gitignored. Upstream source is fetched at the pinned revision; see `investigation/BASELINE.md`.

## Known limitations

- Benchmarks were measured on a local Linux workstation, not a dedicated Linode; they are exploratory comparisons, not statistically certified Linode publication results. See campaign `evidence/provenance.json` and `HANDOVER.md`.
- This is an experimental migration of the stated scope, not a claim of complete upstream replacement (see `investigation/KNOWN-DIVERGENCES.md`).
- No official CERN endorsement or production deployment is implied.

## Licence

Experiment tooling/templates Apache-2.0. Upstream content and scientific data remain under upstream terms/notices.
