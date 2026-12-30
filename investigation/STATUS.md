# Migration status — ROOT main website

**Status:** complete for declared campaign scope; verified, with Round 2 temporary-Linode benchmark samples and documented limitations.

- Faithful/agent mode: faithful
- Corpus: 530 routes: 168 content pages, 69 blog posts, 275 releases, 86 publications + home/blog/404; exact parity with archived upstream sitemap snapshot (530 routes).
- Verification: Round 2: source-derived verifier 0 issues on both variants; negative controls 12/12; route parity 530/530 exact; Jekyll baseline route/title parity 512/530 titles, 433/530 heading sequences, 10 code mismatches documented; upstream Jekyll baseline built on Linode (10.67-12.59 s wall, 8.60-8.69 s internal).
- Limitations: Linode samples are raw (no 95% CI); expanded ROOT Reference has one known TOC anchor issue; Open Data batch maintenance has 2-3/31,671 route divergences; upstream rights/scope caveats in `KNOWN-DIVERGENCES.md`; no generated `public/` artifacts committed.
