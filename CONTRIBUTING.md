# Contributing

المطور مرتضى / Developer Mortada welcomes issues and pull requests.

- Keep everything bilingual (Arabic RTL / English LTR) and in the single
  `index.html` with no external libraries/CDN.
- Every simplified/educational/heuristic model must stay labelled in
  both languages; never present ARIES-lite as full ARIES, the
  educational B+ insertion order as a production index, or synthetic
  defaults (reference string, schedule, locks, WAL, CSV) as real data.
- CSV rows and text-module inputs must never be silently normalised;
  bad rows/tokens are rejected with line/token and reason, header
  mismatch refuses the whole CSV analysis, and synthetic data stays
  labelled SYNTHETIC wherever shown or exported.
- Validate inputs, never leak NaN/Infinity, KPIs show — on invalid
  input, export blocked with a reason.
- Test formula changes headlessly (pure-logic extraction + independent
  calculation) and record them in `TEST_LOG.md`.
