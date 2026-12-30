# Migration status — ROOT main website

**Status:** complete for declared campaign scope; verified and benchmarked locally.

- Faithful/agent mode: faithful
- Corpus: 530 routes: 168 content pages, 69 blog posts, 275 releases, 86 publications + home/blog/404; exact parity with archived upstream sitemap snapshot (530 routes).
- Verification: 0 issues across 528 compared pages, 557 source-derived code block checks, internal links/anchors, search membership, sitemap and metadata; negative controls 12/12 detected. Upstream Jekyll local baseline was not reproducible because Ruby native build headers were unavailable on this host; route parity uses archived upstream sitemap snapshot 2026-12-30 and source-derived checks. Production CI command is documented in BASELINE.md.
- Limitations: local (non-Linode) timings; upstream rights/scope caveats in `KNOWN-DIVERGENCES.md`; no generated `public/` artifacts committed.
