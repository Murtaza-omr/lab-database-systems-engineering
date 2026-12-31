# LAB 75 — Model notes / ملاحظات النموذج

المطور مرتضى / Developer Mortada · Developer: MURTAZA

Educational calculation lab only — it does not connect to a real
database, measure your system, or replace EXPLAIN/production
measurement. Simplified/educational/heuristic/synthetic items are
labelled in both languages in the UI, README and here.
مختبر حسابي تعليمي فقط.

## Equations
1. Storage & pages: payload = INT×4 + BIGINT×8 + (VARCHAR average
   payload + 2-byte length prefix, **labelled simplified**; average 0 =
   no VARCHAR column at all) + BOOL×1 +
   TIMESTAMP×8. Tuple = align(tuple header + payload). Usable =
   page − page header; usable at fill factor = ⌊usable × ff⌋;
   tuples/page = ⌊usable_ff / (tuple + slot entry)⌋ (slotted-page
   layout, **labelled simplified**: no free-space pointers, compression,
   TOAST/overflow, detailed null bitmap). Pages = ⌈rows /
   tuples-per-page⌉; table MB = pages×page/10⁶, MiB = /2²⁰. Heap
   arithmetic; clustered index is a **labelled qualitative note** only.
2. B+ tree: internal node header + k·key + (k+1)·ptr ≤ page ⇒
   fanout = ⌊(page−header−ptr)/(key+ptr)⌋+1; leaf capacity =
   ⌊(page−header)/(key+RID)⌋. Effective fanout/leaf at one
   user-entered average fill (**labelled simplified**; no key/prefix
   compression or overflow pages). Leaf pages = ⌈keys/eff-leaf⌉,
   height from successive level counts ⌈level/eff-fanout⌉. Point
   lookup = height − (1 if root cached); range = ⌈range keys/eff-leaf⌉
   leaf pages + descent. Range keys above indexed keys are a strict
   explicit error (no silent cap). Empty range (0 keys) uses
   descend-and-inspect semantics: total = height − (1 if root cached)
   (descent includes the starting leaf), leaf pages scanned = 0. Educational insertion (**labelled
   educational order**, max keys/node = order, duplicates allowed as a
   non-unique index): real splits — leaf split copies the separator up,
   internal split promotes the median.
3. Buffer pool: **real simulation** of LRU, FIFO and CLOCK
   (second-chance, one reference bit, hand sweeps clearing bits) on the
   entered reference string (default **labelled synthetic**). Hit ratio
   = hits/refs. No pinning, write-back cost or prefetching.
4. Query cost & selectivity: equality selectivity = 1/NDV; range =
   entered fraction; histogram selectivity for ≤ value with **labelled
   simplified** uniform-within-bucket interpolation, buckets must sum
   to exactly 100% (no silent normalisation). Estimated rows =
   rows × selectivity. Heap pages touched = P(1−(1−1/P)^est),
   **labelled simplified** Cardenas-style, assuming uniform random
   placement and no index/heap correlation, capped at min(P, est) so
   fractional est < 1 never touches more pages than rows fetched. Seq cost = P·c_seq; index
   scan = (height + touched)·c_rand; index-only = height·c_rand +
   ⌈est/leaf entries⌉·c_seq. Cost weights are user inputs (defaults 1
   and 4 in PostgreSQL style, labelled). Break-even selectivity by
   numeric bisection (null when index scan is cheaper at every
   selectivity; 0 when it is never cheaper; an exact tie at selectivity
   1 gives break-even 100%, and bisection dust on a flat curve snaps
   to 0). Histogram bounds/percentages must be finite and bounded
   (|bound| ≤ 1e12); -0 bounds are rejected.
5. Joins (**labelled simplified** classic textbook page-access
   formulas, no CPU cost or hash skew): block nested loop
   R + ⌈R/(B−2)⌉·S in both directions; Grace hash join R+S if the
   smaller relation fits in B−2, else (2·levels+1)(R+S) with
   partitions = ⌈build/(B−2)⌉ and recursive levels when partitions
   exceed B−1; external sort 2N(1+⌈log_{B−1}⌈N/B⌉⌉) per side
   (Ramakrishnan & Gehrke), sort-merge = sort(R)+sort(S)+R+S; a
   user-claimed "sorted" side pays no sort cost. Output rows =
   |R|·|S|·join selectivity; output pages at R's rows/page density
   (labelled assumption, surfaced in the UI). Log ceilings use an
   epsilon guard so exact powers of B−1 are not overcounted. The
   cheapest algorithm is highlighted and every tied algorithm (and a
   BNL outer-direction tie) is listed, never silently dropped.
6. Transactions: precedence edge Ti→Tj iff conflicting operations on
   the same item (different transactions, at least one write) appear in
   that order. Conflict-serializable ⇔ precedence graph acyclic (DFS
   cycle detection; Kahn topological order, smallest id first). Not
   view-serializability. The graph, verdict and serial order use the
   **committed projection**: aborted transactions are excluded (their
   effects are undone). Read-from walks back from each read — the first
   write decides: the reader's own intervening write means it reads its
   own value, and an aborted writer is skipped as a source (the walk
   continues to the earlier writer). Recoverability (reader commits
   before its writer) and strictness (access to a written item before
   the writer ends) are **labelled simplified** checks on the whole
   entered schedule (default **labelled synthetic**), with duplicate
   violations deduplicated before any cap. Transaction ids start at 1
   with no leading zeros (R0/R01 rejected); operations after C/A for
   the same transaction are an explicit error.
7. Locking: S/S compatible, S/X and X/X conflict. Wait-for edges from
   each waiting request to conflicting holders of the same resource;
   deadlock ⇔ cycle; **every** separate deadlock cycle is reported
   (one representative cycle per strongly-connected component, capped
   at 10), not just the first. Victim by entered abort cost, fewest
   held locks, or youngest = highest transaction id (**labelled**
   start-order assumption) — all **labelled heuristic** (including the
   recommended victim row), on a static snapshot (default **labelled
   synthetic**; no fair queueing or deadlock prevention; a transaction
   holding S and waiting for X on the same resource appears as a lock
   upgrade in the snapshot and is treated as an ordinary waiting
   request). Abort costs must be finite, ≤ 1e15, one line per
   transaction (duplicates are an error, never silent last-wins);
   transaction ids start at 1 with no leading zeros. A waiting request
   compatible with all holders is flagged; conflicting held locks are
   flagged as an inconsistent snapshot.
8. WAL & recovery: **labelled simplified educational ARIES-lite — not
   full ARIES**. Analysis: winners (committed), losers (active at
   crash), aborted; dirty pages with recLSN (first update LSN). Redo
   repeating history for updates with LSN above a **labelled
   simplified** flushed-through LSN (no per-page pageLSN check, no
   dirty-page table stored in the checkpoint). Undo losers in reverse
   LSN order restoring before-images, one CLR per undo (**simplified**;
   no full CLR chaining). Final page values are built in order: seed
   from first before-images, apply the flushed baseline (updates with
   LSN ≤ flushed-through are already on disk, not redo actions), redo,
   restore aborted transactions' before-images in reverse LSN order
   (assumed already undone before the crash, **labelled**; not counted
   as loser undo/CLR), then loser undo. The dirty-page list/recLSN and
   redo-start come from whole-log analysis, independent of the
   flushed-through simplification. Because the checkpoint stores no
   dirty-page table, analysis uses the whole log; "records scanned"
   counts records from the checkpoint onward (hypothetical, for
   illustration). Before/after values must be finite and ≤ 1e15 in
   magnitude (-0 rejected); transaction ids start at 1 with no leading
   zeros (T0/T01 rejected, so T01 never merges into T1). Default log
   **labelled synthetic**.
9. Normalization: closure X⁺ under the entered FDs; candidate keys by
   subset search in increasing size (attributes capped at 10, **honest
   explicit limit** because the search is 2ⁿ); prime = in some
   candidate key. 2NF violations: non-prime attribute determined by a
   proper subset of a candidate key. 3NF/BCNF: offending given FDs
   listed, plus an **exact subset scan** for implied FDs (a subset X
   that is not a superkey with X⁺∖X nonempty violates BCNF; if it
   determines a non-prime attribute it violates 3NF). 1NF assumed
   (atomic attributes, labelled); no multivalued/join dependencies
   (4NF/5NF out of scope). FD sides accept `A,B` or single-letter `AB`
   form (documented); an exact attribute name always wins over the
   concatenated reading (with R(A,B,AB), `AB` is attribute AB and
   `A,B->AB` is nontrivial — write `A,B` for the pair). Attribute names:
   Latin letters, digits and underscore, starting with a letter, max
   16 characters. Duplicate FD lines are deduplicated so offenders are
   never listed twice.
10. Strict CSV: exact header
    `timestamp,query_ms,rows_returned,buffer_hits,buffer_reads`; real
    ISO timestamps, strict decimals, integer counters ≥0; caps 10,000
    rows / 2,000,000 chars, query_ms ≤1e9, counters ≤2^53−1, −0
    rejected; naive timestamps treated as UTC, fractional seconds up
    to 6 digits truncated to ms, years 0000–0099 literal; header
    mismatch refuses all; rejected rows with line+reason (over-cap
    values name the cap: query_ms > 1e9, counters > 2^53−1); trailing
    blank lines are not data rows (interior blank lines are rejected);
    nearest-rank percentiles; buffer hit ratio = hits/(hits+reads);
    throughput = queries (valid CSV rows)/span in seconds; totals that
    exceed 2^53 are labelled approximate in the UI; OLS
    query_ms~rows_returned regression with R²; **labelled synthetic**
    sample.

## References
Bayer & McCreight (1972) B-trees, Acta Informatica 1; Comer (1979) the
ubiquitous B-tree, ACM Comput. Surv. 11(2); Codd (1970) relational
model, CACM 13(6); Bernstein, Hadzilacos & Goodman (1987) Concurrency
Control and Recovery in Database Systems; Gray & Reuter (1993)
Transaction Processing; Mohan et al. (1992) ARIES, ACM TODS 17(1);
Ramakrishnan & Gehrke, Database Management Systems (join costs,
external sort); Shapiro (1986) join algorithms, ACM Comput. Surv.
18(3); Selinger et al. (1979) System R access paths, SIGMOD; Cardenas
(1975) pages touched; Denning (1968) working set; Corbato (1969)
CLOCK/second chance; Elmasri & Navathe, Fundamentals of Database
Systems (normalization).

## General limits
An educational calculation lab — it does not connect to a real
database, measure your system, or replace EXPLAIN/production
measurement. Every simplified/educational/heuristic/synthetic item is
labelled in both languages. CSV/JSON export is a machine format:
English keys, a `lang` field for the UI language, per-module flags,
formula-injection cells neutralised. Invalid inputs show — and block
export; nothing is extrapolated or silently normalised.
