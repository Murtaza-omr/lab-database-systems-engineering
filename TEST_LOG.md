# LAB 75 — Test log

المطور مرتضى / Developer Mortada. Builder self-tests 2026-12-31 (local only,
not published). **20-agent test: DONE** — bugs fixed locally by the fixer
and re-tested (see "20-agent test" section below); still not published.

## Passed (builder self-tests)
- `node --check` on all 6 extracted scripts — OK.
- Pure-logic Node run of defaults (extracted `/*PURE-START*/…/*PURE-END*/`):
  no errors, two warnings by design (deadlock present, BCNF violation);
  all 14 KPIs match an independent Python calculation (63 tuples/page,
  130.039808 MB, B+ height 3, lookup 2 accesses, LRU 33.3333%,
  est. rows 20, cheapest join 4,200, serializable 1, deadlock 1,
  redo 6, candidate keys 1, BCNF 0, CSV p95 52 ms, CSV buffer hit
  88.0939%) — exact values in PUBLISH_NOTES.md. Python independently
  reproduced tuple/pages arithmetic, B+ fanout/levels and the
  educational insertion tree (`[40,70]` / `[10,20,30] [40,50,60]
  [70,80,90]`, 2 splits) with its own B+ implementation, LRU/FIFO/CLOCK
  hits and final frames, Cardenas pages-touched and break-even
  bisection, join costs, precedence edges/topo order, WAL
  winners/losers/redo/undo/final page values, candidate keys and the
  exact BCNF/3NF violating-subset counts (12/12), and the synthetic CSV
  stats/regression (R² 0.997340).
- Headless DOM simulation (custom Node shim, 390px phone-class viewport,
  DPR capped 1.5): 37/37 assertions PASS — 14 KPI cards with default
  values, hero canvas sized at DPR≤1.5 with >1,000 draw calls over
  3 frames, event-log entry, module results + LRU step table + lock
  matrix + BCNF violations rendered, language toggle AR RTL → EN LTR →
  AR with inputs and CSV preserved, invalid input (frames=0) explicit
  error with KPIs — and export blocked then recovered, user CSV clears
  SYNTHETIC label with 4 rejected rows (lines 3–6: −0 query_ms, bad
  timestamp, missing field, Infinity query_ms), header mismatch refuses
  analysis, synthetic sample restores (24 rows), Sabouna local answers
  (greeting/name/maker/KPIs with live values/deadlock/B+ tree), general
  question NOT hijacked locally and POSTed to the Sabouna assistant
  endpoint with {message, project, lang, history≤10} and no local
  project data in the payload (fetch stubbed), JSON export generated
  (synthetic flag, exact KPI values, lang), CSV export formula-injection
  cell neutralised (`'=2+2+cmd`) with credit line, reduced-motion run
  also passes 37/37.
- Pure edge cases (36/36 PASS): tuple larger than usable page, no
  columns, impossible fanout, B+ duplicate keys at order 2, bad
  insertion token, frames ≥ distinct pages (hits = refs − distinct for
  all three policies), reference-string cap, histogram sum ≠100%
  rejected, range/histogram predicate estimates, index-dearer warning,
  sorted-side sort-merge cheapest, hash join fits memory, recursive
  Grace partitioning warning, cyclic schedule detected, schedule bad
  token / op after commit rejected, non-recoverable schedule, compatible
  waiting request flagged, conflicting held locks warning, bad lock
  mode rejected, aborted transaction excluded from undo,
  flushed-through LSN reduces redo, LSN order enforced, BCNF relation,
  two candidate keys, 10-attribute cap honest error, FD with unknown
  attribute rejected, concatenated FD form, CSV 10,001-row cap, Feb-30
  timestamp rejected, scientific-notation query_ms rejected, leading
  space rejected (no silent normalisation), huge values (1e12 rows /
  1e15 keys) finite without freeze, per-module invalidation (invalid
  module nulls only itself, all KPIs —).
- Text checks: no API-key field/text (0 matches), no provider/model
  names (0 matches for Claude/Anthropic/OpenAI/Gemini/ChatGPT), footer
  contact @hd34 + both tel: links present, credit «المطور مرتضى /
  Developer Mortada» ×9, SYNTHETIC ×19, prefers-reduced-motion CSS+JS,
  27 data-ar / 27 data-en static pairs, FIELDS/MODULES/KPI_META
  bilingual completeness checked programmatically (0 gaps), 0 external
  scripts/CDN (only Instagram/platform anchor links),
  simplified/educational/heuristic/synthetic models labelled in both
  languages in every module + § model section.

## Not tested
- Real iPhone/browser rendering (DOM
  shim is not a browser; canvas draw calls stubbed, static data-ar/
  data-en text swap checked by counts and code path, not visually),
  live Sabouna endpoint reply (fetch stubbed; server {error} display
  path code-reviewed only), GitHub Pages (not published by builder).

## Known limits (by design, labelled in UI)
- Slotted-page layout simplified; VARCHAR average + 2B prefix; heap
  arithmetic, clustered qualitative only.
- Single average B+ node fill; educational insertion order; duplicates
  allowed (non-unique index).
- Cardenas pages-touched without correlation; histogram uniform within
  bucket; cost weights are user inputs.
- Join formulas textbook page accesses; no CPU cost or hash skew.
- Conflict-serializability only; recoverability/strictness simplified
  checks; deadlock victim heuristic on a static snapshot.
- ARIES-lite educational simplified — not full ARIES (no checkpoint
  dirty-page table, no per-page pageLSN, simplified CLR).
- Normalization: 1NF assumed, max 10 attributes, no 4NF/5NF.

## 20-agent test (2026-12-31) — results, fixes, re-test

Agents that passed clean (minor notes only): **11 dashboard, 13 Sabouna,
17 docs, 20 truth/UX**. Bugs were found by agents 1–10, 12, 14–16,
18–19 (and wording notes from 17/20). All fixes below were applied
locally only — nothing published, LOG/SCHEDULE/queues/platforms/profile
untouched. Default KPIs re-confirmed unchanged after fixes (displayed
[63, 130.04, 3, 2, 33.33, 20, 4200, 1, 1, 6, 1, 0, 52, 88.09]).

Fixes by agent:
- **1 (M1):** chart is now single-basis per-tuple (free-by-fill divided
  by tuples/page, `freePerTupleBytes`, note says so); payload displayed
  with 2 decimals (84.50-style values no longer round to integers).
- **2 (M2):** `range_keys > idx_keys` is a strict bilingual module
  error (no silent cap); empty range documented as descend-and-inspect
  (total = height − root-cached, leaf pages scanned = 0) in UI limits,
  MODEL section and MODEL_NOTES.
- **3 (M3):** `-0` rejected as a page reference (leading `-` when
  lo ≥ 0 in `parseIntList`; `-0` normalised where negatives are legal).
- **4 (M4):** break-even exact tie at selectivity 1 returns 100%
  (`>=`), bisection dust on a flat curve snaps to 0 (P=1 case gives a
  clean break-even of 1 row, not 3.94e-31); Cardenas pages-touched
  capped at min(P, est) so fractional est < 1 never exceeds est.
- **5 (M5):** `ceilEps` for hash levels and sort merge passes (exact
  powers of B−1 no longer overcount); cheapest row(s) highlighted
  (`.row.cheapest`), all tied algorithms listed bilingually with a
  "(tie)" marker, BNL outer-direction tie noted; output-pages
  assumption (R rows/page density) surfaced in UI limits, result label,
  MODEL section and MODEL_NOTES.
- **6 (M6):** read-from walks back — reader's own intervening write =
  reads own value (no false violation); aborted writers skipped as
  source (walk continues); aborted transactions excluded from the
  precedence graph, serializable verdict and serial order (committed
  projection, documented in UI/MODEL_NOTES); recoverability/strictness
  violations deduplicated before the cap.
- **7 (M7):** invalid input shows — for held/waiting/edge counts (not
  0); duplicate transaction costs and non-finite/huge (>1e15) costs are
  module errors; all separate deadlock cycles reported (one per SCC,
  capped 10: count + list rows + extra note); recommended victim row
  labelled "(heuristic)"; limits wording fixed — S held + X waiting on
  the same resource is a lock upgrade in the snapshot (both languages).
- **8 (M8):** final page values seed from first before-images, apply
  the flushed baseline (LSN ≤ flushed_lsn), redo, restore aborted
  before-images in reverse LSN (not counted as loser undo/CLR), then
  loser undo — flushed_lsn=5 now gives P3=9, minimal flushed case
  P1=10, aborted-only case P1=0; dirty-page list/recLSN documented as
  whole-log analysis; before/after must be finite, |value| ≤ 1e15,
  -0 rejected; T0/leading-zero txn ids (T01) rejected consistently in
  M6/M7/M8 (incl. R0/R01); checkpoint wording clarified — analysis
  uses the whole log (no dirty-page table in checkpoint), "scanned" =
  records from checkpoint onward (both languages + docs).
- **9 (M9):** exact attribute-name match wins in `parseAttrSide`
  (R(A,B,AB): `A,B->AB` is nontrivial, `AB` = attribute AB, write
  `A,B` for the pair — documented); duplicate FD lines deduplicated,
  offenders unique; attribute charset/length rule (Latin
  letters/digits/underscore, start with a letter, ≤16) in field label,
  error text and limits, both languages.
- **10 (M10):** trailing blank lines no longer count toward the
  10,000-row cap (9,999 rows + blank lines is not `too_many`; interior
  blank lines still rejected); totals above 2^53 flagged
  `totalsApprox` and labelled approximate in the UI; over-cap rejection
  reasons name the cap (`query_ms_cap`, `*_cap` for 2^53−1).
- **12 (bilingual):** M5 cheapest join name via T() pair; Sabouna
  button label data-ar/data-en; Hash/Sort-merge translated in
  dashboard + M5 charts and Sabouna join answer; ms units via
  `unitText`; Arabic equation strip (`eqar`) for all 10 modules;
  hero canvas caption localised by language (redrawn on toggle);
  numeric inputs `dir="ltr"`, `#sabInput` `dir="auto"`; drawChart
  axis note translates the unit.
- **14 (motion):** dynamic reduced-motion toggle-on stops the hero rAF
  loop (`animFrame` returns when `reduced`), static frame drawn.
- **15 (export):** CSV export has UTF-8 BOM, `text/csv;charset=utf-8`,
  CRLF rows; raw M10 CSV text included in JSON `inputs.csvText` /
  `csv.csvText` and as a formula-guarded `csv_text` CSV section;
  blocked-export log entries are clean bilingual pairs, deduplicated.
- **16 (numeric hygiene):** finiteness/magnitude checks with module
  errors for M4 histogram buckets (|bound| ≤ 1e12), M7 costs, M8 WAL
  values; `fmt` never displays exactly 100 unless value ≥ 100
  (extends decimals to 6, then renders `<100.…`); `-0`/`-0.0` rejected
  in numeric fields consistently with CSV.
- **18 (accessibility):** Sabouna modal has a Tab focus trap plus
  `inert` background where supported; focus restored to the input when
  busy clears; sections `tabindex="-1"` (skip link/nav move focus);
  `<main>` landmark and `aria-labelledby` on dashboard/model/module
  sections; language toggle has bilingual `aria-label` and `lang`
  attribute; error/warning live regions only rewritten when text
  changes.
- **19 (prototype safety):** `Object.create(null)` for identifier
  dictionaries across M6/M7/M8/M9 (schedule/lock/cost/WAL/FD maps,
  dirty pages, final pages, closure/prime sets) and graph helpers —
  WAL page `constructor` and M9 attribute `constructor` now work, and
  `Object.lastLsn` is never written.
- **17/20 (docs wording):** README step 4 distinguishes educational
  examples (B+ insertion keys, FD example) from synthetic defaults
  (reference string, schedule, locks, WAL); MODEL_NOTES §10 throughput
  = queries (valid CSV rows)/span; VARCHAR average 0 = no VARCHAR
  column documented in README, MODEL_NOTES, UI field label and limits.

Re-test (fixer, local):
- `node --check` on all 6 extracted scripts — OK.
- Pure-logic regression harness (extracted PURE block): **53/53 PASS**
  — defaults KPIs exact/displayed, plus every repro above (M1 free
  per-tuple, M2 range error/empty range, M3 -0, M4 tie at 100% / P=1
  clean / touched cap, M5 exact-power levels+passes / all-tie list /
  BNL tie, M6 own-write / aborted source / committed projection /
  dedupe / R0/R01, M7 two cycles / duplicate+400-digit costs / T0,
  M8 flushed baseline / aborted restore / 400-digit / T01/T0/-0 /
  `constructor` page, M9 exact-match AB / duplicate FDs /
  `constructor` attribute, M10 blank-line cap / totalsApprox / cap
  reasons, M4 histogram Infinity/-0).
- DOM simulation harness (custom Node shim, no jsdom available):
  **38/38 PASS** — KPI cards, 10 module sections with
  tabindex/aria-labelledby, payload 84.00, cheapest highlight, Arabic
  join name/equation/chart labels, `fmt` false-100 guard, M7 invalid
  counts —, blocked-export log once + bilingual, CSV BOM/charset/
  CRLF/raw csv_text, JSON csvText, Sabouna inert + Tab trap + busy
  refocus, Sabouna Arabic join/ms answers, EN/AR toggle (Sabouna
  label, join name, equation, langBtn aria/lang), reduced-motion
  toggle stops rAF loop, Arabic hero caption, static main/tabindex/
  dir checks.
- Bilingual completeness grep/programmatic check: FIELDS/MODULES/
  KPI_META 0 gaps, `eqar` 10/10, data-ar/data-en 28/28,
  data-aria-ar/data-aria-en 5/5.

Still untested: real iPhone/browser rendering (DOM shim is not a
browser; inert/focus-trap behaviour verified in shim only), live
Sabouna endpoint reply (fetch stubbed/not called), GitHub Pages
(not published).

## Re-check (4 agents) + final parent check — 2026-12-31
- Re-check A (modules 1–5): PASS, 30/30. B (6–8): PASS, 50/50. C (9–10/export/security): PASS, 67/67.
- Re-check D (bilingual/a11y/docs): near-PASS with 3 minor residuals — all fixed by parent: Arabic eq strip RTL CSS override, change-only live-region guards for export/CSV status, skip link made inert with Sabouna modal.
- Parent final check: node --check 6/6 scripts OK; default KPIs [63, 130.039808, 3, 2, 33.333…, 20, 4200, 1, 1, 6, 1, 0, 52, 88.0939…], errors [], warnings deadlock+BCNF by design.
