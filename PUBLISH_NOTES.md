# LAB 75 — Publish notes (parent finalizes after live verification)

المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS
Repo: `lab-database-systems-engineering`
Preview: https://murtaza-omr.github.io/lab-database-systems-engineering/
Folder: `2026-12-31-1400-lab-database-systems-engineering` (built locally, NOT published by builder)

## Verified default KPIs (Node pure-logic run + independent Python calc — identical)
Defaults: 8,192 B page, 24 B page header, 4 B slot, 24 B tuple header,
4×INT + 1×BIGINT + VARCHAR avg 40 B + 2×BOOL + 2×TIMESTAMP, align 8,
fill factor 90%, 1,000,000 rows · index page 8,192 B, header 32 B,
key/RID/ptr 8 B, avg fill 70%, 1,000,000 keys, range 1,000 keys, root
cached, educational order 4, keys 10..90 · 4 frames, reference string
`1 2 3 4 1 2 5 1 2 3 4 5` (SYNTHETIC) · table 15,874 pages /
1,000,000 rows, NDV 50,000, equality predicate, seq cost 1, random
cost 4, height 3, leaf entries 357 · R 1,000 pages/50,000 rows,
S 400 pages/20,000 rows, B=52 buffer pages, join selectivity 0.00002 ·
schedule `R1(A) R2(B) W2(C) C2 W1(B) R3(A) W3(C) C1 C3` (SYNTHETIC) ·
locks T1 A X held / T2 B X held / T1 B S waiting / T2 A S waiting,
costs T1=10, T2=4 (SYNTHETIC) · WAL 8 records, checkpoint LSN 4,
flushed-through LSN 0 (SYNTHETIC) · R(A,B,C,D,E), FDs A->B, B->C,
C,D->E, closure of A.

| # | KPI | Exact value | Displayed |
|---|---|---|---|
| 1 | Tuples per page | 63 (tuple 112 B, payload 84 B, usable-at-fill 7,351 B; 70 without fill factor; 15,874 pages) | 63 |
| 2 | Table size | 130.039808 MB (124.015625 MiB, efficiency 86.1275%) | 130.04 |
| 3 | B+ tree height | 3 (fanout 510, eff 357; leaf cap 510, eff 357; levels 2,802·8·1; index 2,811 pages = 23.027712 MB) | 3 |
| 4 | Point-lookup accesses | 2 (root cached; 3 with heap fetch; range 1,000 keys = 3 leaf pages, 4 total) | 2 |
| 5 | LRU hit ratio | 33.333333% (LRU 4 hits/8 misses; FIFO 2/10 = 16.6667%; CLOCK 2/10 = 16.6667%) | 33.33 |
| 6 | Estimated rows (equality) | 20 (sel 0.00002; heap pages touched 19.988035; seq 15,874, index 91.952141, index-only 13; break-even sel 0.456252% = 4,562.52 rows; histogram ≤25 sel 0.35 = 350,000 rows; range 2% = 20,000 rows) | 20 |
| 7 | Cheapest join cost | 4,200 page accesses (Grace hash, 8 partitions, 1 level; BNL R-outer 9,000 / S-outer 8,400; sort-merge 7,000 = sort R 4,000 + sort S 1,600 + 1,400; output 20,000 rows / 400 pages) | 4,200 |
| 8 | Conflict-serializable (1=yes) | 1 (edges T2→T1, T2→T3; 2 conflict pairs; serial order T2 → T1 → T3; recoverable ✓, strict ✓ simplified) | 1 |
| 9 | Deadlock present (1=yes) | 1 (cycle T1 → T2 → T1; victim by cost T2, fewest locks T1 tie-break lowest id, youngest T2, recommended T2 heuristic) | 1 |
| 10 | WAL redo actions | 6 (winners T1, losers T2·T3, dirty P1 recLSN1/P2 recLSN2/P3 recLSN3/P4 recLSN7, undo 4 reverse: LSN8 P2→7, LSN7 P4→1, LSN5 P1→20, LSN2 P2→5; final P1=20 P2=5 P3=9 P4=1; analysis scanned 5 of 8 from checkpoint) | 6 |
| 11 | Candidate keys | 1 ({A,D}; prime A,D; closure A⁺={A,B,C}; 2NF violations A->B, A->C partial) | 1 |
| 12 | BCNF (1=yes) | 0 (highest 1NF; BCNF/3NF offending FDs A->B, B->C, C,D->E; exact subset scan 12 BCNF-violating and 12 3NF-violating subsets) | 0 |
| 13 | CSV query p95 (SYNTHETIC) | 52 ms | 52.0 |
| 14 | CSV buffer hit ratio (SYNTHETIC) | 88.093938% (hits 8,065 / reads 1,090) | 88.09 |

Educational B+ insertion (order 4, keys 10..90): height 2, leaves 3,
splits 2, levels `[40,70]` / `[10,20,30]  [40,50,60]  [70,80,90]` —
reproduced by an independent Python B+ implementation.

SYNTHETIC CSV sample (24 rows, 2026-12-31 10:00→11:55, 5-min steps):
valid 24, rejected 0, mean query 24.208333 ms, p50 19 ms, p95 52 ms,
p99 68 ms, min 9 / max 68 ms, total rows returned 2,219, mean rows
92.458333, buffer hits 8,065, reads 1,090, hit ratio 88.093938%,
span 6,900 s, throughput 0.003478 queries/s, regression
query_ms~rows_returned slope 0.219507 ms/row, intercept 3.913046 ms,
R² 0.997340.

Default warnings shown by design: deadlock present, BCNF violation.

## X post (243 chars, ≤280)
LAB 75 🗄️ مختبر هندسة أنظمة قواعد البيانات: تخزين وصفحات، B+ tree، مخزن مؤقت، كلفة استعلام، ربط، تسلسل معاملات، جمود، WAL، تطبيع وBCNF، CSV صارم. نماذج مبسّطة موسومة. المطور مرتضى https://murtaza-omr.github.io/lab-database-systems-engineering/

## YouTube title
LAB 75 | Database Systems Lab — مختبر هندسة أنظمة قواعد البيانات | المطور مرتضى

## YouTube description draft
مختبر هندسة أنظمة قواعد البيانات (LAB 75) — عشرة أقسام تفاعلية بحسابات حية: التخزين والصفحات، فهرس B+ tree بانقسامات تعليمية حقيقية، مخزن مؤقت LRU/FIFO/CLOCK، كلفة استعلام وانتقائية وهيستوغرام، خوارزميات ربط، معاملات وقابلية تسلسل بمخطط أسبقية فعلي، أقفال وجمود، WAL واسترداد ARIES-lite تعليمي، تطبيع بمفاتيح مرشحة وBCNF، وCSV صارم لسجل الاستعلامات. نماذج مبسّطة/تعليمية موسومة، عيّنات اصطناعية موسومة.
المعاينة: https://murtaza-omr.github.io/lab-database-systems-engineering/
المستودع: https://github.com/Murtaza-omr/lab-database-systems-engineering
منصة المطور مرتضى: https://murtaza-omr.github.io/
تواصل: إنستغرام https://instagram.com/hd34 (@hd34) · +17633422732 · +447576061496
المطور مرتضى / Developer Mortada

Database Systems Engineering Lab (LAB 75) — ten interactive modules with live calculations: storage and pages, B+ tree index with real educational splits, LRU/FIFO/CLOCK buffer pool, query cost, selectivity and histogram, join algorithms, transactions and serializability with a real precedence graph, locking and deadlock, WAL and educational ARIES-lite recovery, normalization with candidate keys and BCNF, strict query-log CSV. Simplified/educational models labelled, synthetic samples labelled.
Preview: https://murtaza-omr.github.io/lab-database-systems-engineering/
Repository: https://github.com/Murtaza-omr/lab-database-systems-engineering
Mortada Platform: https://murtaza-omr.github.io/
Contact: Instagram https://instagram.com/hd34 (@hd34) · +17633422732 · +447576061496
المطور مرتضى / Developer Mortada
#قواعد_بيانات #هندسة #Database #BTree #Engineering #SQL

## Video generation (make_cartoon.py; field choices: drone/security/python/ai/computer → computer)
```bash
python3 ~/workspace/daily-projects/youtube/make_cartoon.py \
  --slug lab-database-systems-engineering \
  --name "LAB 75 Database Systems Engineering Lab" \
  --what "Storage and pages, B+ tree index, buffer pool policies, query cost and selectivity, join algorithms, transaction serializability, locking and deadlock, WAL recovery, normalization and BCNF, strict query-log CSV" \
  --how "Open the preview link, edit any input in the ten modules and watch the 14 live KPIs and charts update, edit the schedule, locks, WAL log and FDs, analyse the labelled synthetic CSV sample or your own file, then export CSV or JSON" \
  --field computer \
  --arabic "مختبر هندسة أنظمة قواعد البيانات"
```

## GitHub profile card snippet
```html
<a href="https://murtaza-omr.github.io/lab-database-systems-engineering/">
  <strong>LAB 75 — Database Systems</strong><br>
  مختبر هندسة أنظمة قواعد البيانات · المطور مرتضى / Developer Mortada
</a>
```

## Integration reminders for parent (not done by builder)
- Publish repo + Pages, verify live, update unified platform (75/75), Mortada
  Platform, GitHub profile card, LABS_SCHEDULE, LOG, X queue/post, YouTube queue/video.
- 20-agent test: DONE — all reported bugs fixed locally and re-tested
  (see TEST_LOG.md); default KPIs above re-confirmed unchanged after
  fixes (displayed [63, 130.04, 3, 2, 33.33, 20, 4200, 1, 1, 6, 1, 0,
  52, 88.09]). Still NOT published by builder/fixer.
  Builder did NOT publish anything and did not touch LOG.md /
  LABS_SCHEDULE.md / queues / platforms / profile.
- README preview link is marked "after publishing" — remove that qualifier
  only after live verification if desired.
