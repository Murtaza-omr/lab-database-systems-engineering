# LAB 75 — Database Systems Engineering Lab
# مختبر هندسة أنظمة قواعد البيانات

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA ·
MURTAZA ENGINEERING & TECHNOLOGY LABS

- Preview / المعاينة (after publishing / بعد النشر):
  https://murtaza-omr.github.io/lab-database-systems-engineering/
- Repository / المستودع:
  https://github.com/Murtaza-omr/lab-database-systems-engineering
- Unified platform / المنصة الموحدة:
  https://murtaza-omr.github.io/murtaza-engineering-labs/
- Developer platform / منصة المطور مرتضى: https://murtaza-omr.github.io/

> **Educational calculation lab / مختبر حسابي تعليمي:** it does not
> connect to any real database, measure your system, or replace
> EXPLAIN/production measurement. Simplified/educational/heuristic models
> are explicitly labelled in both languages; the built-in CSV sample and
> the default reference string / schedule / lock snapshot / WAL log are
> SYNTHETIC. لا يتصل بأي قاعدة بيانات حقيقية ولا يقيس نظامك ولا يعدّ
> بديلاً عن EXPLAIN أو قياس إنتاج. النماذج المبسّطة/التعليمية/الإرشادية
> موسومة صراحة باللغتين، وعيّنة CSV الافتراضية وسلسلة المراجع والجدول
> ولقطة الأقفال وسجل WAL الافتراضية اصطناعية SYNTHETIC.

## What it does / ماذا يفعل

Ten interactive modules with live calculations and a prominent 14-KPI
dashboard: (1) storage & pages — tuple size from typed columns
(INT 4B, BIGINT 8B, VARCHAR average + 2B length prefix labelled
simplified — average 0 means no VARCHAR column — BOOL 1B, TIMESTAMP 8B), alignment, slot-directory overhead,
tuples/page with fill factor, pages and table size, heap vs clustered
labelled note; (2) B+ tree index — fanout from page size/key/pointer,
height for N keys at a user-entered average fill (labelled simplified),
point-lookup accesses with root-cached option, range-scan leaf pages,
index size, educational insertion step-through with real splits on a
small key set you edit (labelled educational order, duplicates allowed);
(3) buffer pool — real LRU vs FIFO vs CLOCK (second chance) simulation
on a page reference string you edit (labelled synthetic default), hits/
misses/hit ratio, LRU step table, final frames; (4) query cost &
selectivity — equality 1/NDV, range fraction, labelled simplified
histogram buckets you edit (must sum to 100%, no silent normalisation),
estimated rows, sequential vs index vs index-only scan cost in weighted
page accesses (your cost weights; Cardenas-style pages touched labelled
simplified, no correlation), break-even selectivity by bisection;
(5) join algorithms — block nested loop both directions, Grace hash
join (partitioning/recursive levels), sort-merge with external-sort
passes, cheapest highlighted, output rows from join selectivity
(labelled simplified textbook formulas); (6) transactions &
serializability — edit a schedule, precedence graph built for real from
conflicts, DFS cycle detection, conflict-serializable verdict +
topological order, labelled simplified recoverability/strictness checks;
(7) locking & deadlock — wait-for graph from edited lock requests
(txn, resource, S/X, held/waiting), compatibility matrix, deadlock
cycle detection, victim by your entered cost / fewest locks / youngest
(labelled heuristic); (8) WAL & recovery — edited log records (LSN,
txn, page, before/after, COMMIT/ABORT/CHECKPOINT), labelled simplified
educational ARIES-lite (analysis, redo repeating history, undo losers in
reverse, checkpoint effect) — explicitly not full ARIES;
(9) normalization — attributes + FDs you enter, attribute closure,
candidate keys by subset search (max 10 attributes, honest explicit
limit), prime attributes, 2NF/3NF/BCNF violations with offending FDs
plus exact subset scan for implied FDs; (10) strict CSV query-log
analysis (exact header
`timestamp,query_ms,rows_returned,buffer_hits,buffer_reads`, analysis
automatic on paste/type/upload, strict validation, 10,000-row /
2,000,000-char caps, query_ms ≤1e9 and counters ≤2^53−1, −0 rejected,
years 0000–0099 literal, fractional seconds up to 6 digits truncated to
ms, naive timestamps treated as UTC, header mismatch refuses analysis,
rejected rows with line+reason, never silently normalised, SYNTHETIC
sample labelled and restorable) with mean/p50/p95/p99 query time, total
rows returned, buffer hit ratio, throughput = queries (valid CSV rows)/span,
query_ms~rows_returned regression and CSV/JSON export (machine format:
English keys, `lang` field, per-module synthetic/simplified/educational/
heuristic flags, warnings, timestamp and credit in both formats;
formula-injection cells neutralised). Invalid inputs show — in the
affected module's results/charts (never extrapolated numbers), with
per-module bilingual errors and allowed ranges. Bilingual Arabic RTL /
English LTR, Sabouna AI assistant (local live-data answers — never sent
to the server — plus general questions), event log, Animation System v2
living hero.

عشرة أقسام تفاعلية بحسابات حية ولوحة 14 مؤشراً بارزة: (1) التخزين
والصفحات — حجم صف من أعمدة مكتوبة الأنواع (INT ‏4B، BIGINT ‏8B،
VARCHAR متوسط + بادئة طول 2B مبسّطة موسومة — متوسط 0 يعني لا عمود VARCHAR — BOOL ‏1B، TIMESTAMP ‏8B)،
محاذاة وخانة دليل مواضع، صفوف/صفحة بعامل امتلاء، صفحات وحجم جدول،
وملاحظة heap مقابل clustered موسومة؛ (2) فهرس B+ tree — مروحة من حجم
الصفحة والمفتاح والمؤشر، ارتفاع لعدد مفاتيح بمتوسط امتلاء تدخله
(مبسّط موسوم)، وصولات بحث نقطي مع خيار جذر مخزّن، صفحات ورقة لمسح
نطاق، حجم فهرس، وإدراج تعليمي بانقسامات حقيقية على مفاتيح تحررها
(ترتيب تعليمي موسوم، مكررات مسموحة)؛ (3) مخزن مؤقت — محاكاة حقيقية
LRU/FIFO/CLOCK على سلسلة مراجع تحررها (افتراضية اصطناعية موسومة)
وإصابات/إخفاقات ونسبة إصابة وجدول خطوات LRU وإطارات نهائية؛ (4) كلفة
استعلام وانتقائية — مساواة 1/NDV ونطاق وهيستوغرام مبسّط موسوم تحرر
حزمته (مجموع 100% بلا تطبيع صامت)، صفوف مقدّرة، كلفة متسلسل/فهرس/
فهرس فقط بوصول صفحات مرجّح بأوزانك (صفحات ملموسة بأسلوب Cardenas
مبسّطة موسومة بلا ارتباط)، وانتقائية تعادل بالتنصيف؛ (5) خوارزميات
ربط — حلقي كتلي بكلا الاتجاهين وتجزئة Grace (تقسيم/مستويات تكرارية)
وفرز ودمج بمراحل فرز خارجي، الأرخص مميز، وصفوف إخراج من انتقائية
الربط (صيغ كتابية مبسّطة موسومة)؛ (6) معاملات وقابلية تسلسل — حرّر
جدولاً فيُبنى مخطط الأسبقية فعلياً من التعارضات، كشف دورة DFS، حكم
قابلية تسلسل تعارضي وترتيب طوبولوجي، وفحصا استرداد/صرامة مبسّطان
موسومان؛ (7) أقفال وجمود — مخطط انتظار من طلبات تحررها (معاملة، مورد،
S/X، held/waiting)، مصفوفة توافق، كشف دورة جمود، وضحية بكلفة تدخلها/
أقل أقفال/الأحدث (إرشادي موسوم)؛ (8) WAL واسترداد — سجل تحرره (LSN،
معاملة، صفحة، قبل/بعد، COMMIT/ABORT/CHECKPOINT)، ARIES-lite تعليمي
مبسّط موسوم (تحليل، redo بتكرار التاريخ، undo للخاسرين بترتيب عكسي،
أثر نقطة الحفظ) — صراحة ليس ARIES كاملاً؛ (9) تطبيع — سمات واعتماديات
تدخلها، إغلاق سمات، مفاتيح مرشحة ببحث مجموعات جزئية (حتى 10 سمات بحد
صريح صادق)، سمات أولية، وانتهاكات 2NF/3NF/BCNF مع الاعتماديات
المخالفة ومسح مجموعات جزئية دقيق للضمنية؛ (10) CSV صارم لسجل
الاستعلامات (تحليل تلقائي عند اللصق/الكتابة/الرفع، ترويسة دقيقة، تحقق
صارم، حدا 10,000 صف/2,000,000 حرف، query_ms ≤1e9 وعدادات ≤2^53−1
ورفض −0، سنوات 0000–0099 حرفية، كسور ثانية حتى 6 أرقام تُقطع لمللي
ثانية، طابع بلا منطقة يُعامل UTC، اختلاف الترويسة يرفض الكل، مرفوضات
بسطر وسبب، بلا تطبيع صامت، عيّنة اصطناعية موسومة وقابلة للاستعادة)
بمتوسط/p50/p95/p99 ومجموع صفوف مرجعة ونسبة إصابة مخزن وإنتاجية = استعلامات (صفوف CSV الصالحة)/مدى وانحدار query_ms~rows_returned وتصدير CSV/JSON (صيغة آلية:
مفاتيح إنجليزية وحقل lang وأعلام لكل قسم وتحذيرات وطابع زمني واعتماد
في الصيغتين، وتحييد خلايا حقن الصيغ). المدخلات غير الصالحة تعرض — في
نتائج/رسوم القسم المتأثر بلا أرقام مستقرأة، مع أخطاء ثنائية اللغة لكل
قسم والنطاقات المسموحة. ثنائي اللغة عربي RTL/إنجليزي LTR، صابونة AI
(إجابات محلية حية لا تُرسل للخادم أبداً + أسئلة عامة)، سجل أحداث،
أنيميشن v2.

## How to use / طريقة الاستخدام

### English
1. Open the preview link above after publishing (works on phone and
   desktop, no install).
2. Read the 14 live KPIs at the top — computed from the defaults
   (8 KiB pages, 1,000,000 rows/keys, classic reference string, and more).
3. Edit any input in Modules 1–10; KPIs, results, tables and charts
   update immediately. Invalid inputs show an explicit error and KPIs
   display —, never NaN; export is blocked with a reason.
4. Try the text modules: B+ insertion keys (Module 2), reference string
   (3), schedule (6), lock requests (7), WAL log (8), FDs (9) — formats
   are documented on each field. The B+ insertion keys and the FD example
   are educational examples; the reference string, schedule, lock
   snapshot and WAL log defaults are labelled synthetic.
5. In Module 10, paste or upload CSV with the exact header
   `timestamp,query_ms,rows_returned,buffer_hits,buffer_reads`, or
   analyse the labelled SYNTHETIC sample. Bad rows are listed with line
   and reason.
6. Export results as CSV or JSON from the dashboard. Ask Sabouna AI
   (red sphere) about live KPIs or any module, in Arabic or English.
7. Toggle language with the top-bar button — everything switches,
   inputs and CSV are preserved.

### العربية
1. افتح رابط المعاينة أعلاه بعد النشر (يعمل على الهاتف والحاسوب، بلا
   تثبيت).
2. اقرأ المؤشرات الأربعة عشر الحية في الأعلى — محسوبة من القيم
   الافتراضية (صفحات 8 KiB، مليون صف/مفتاح، سلسلة مراجع كلاسيكية).
3. عدّل أي مدخل في الأقسام 1–10 وستتحدث المؤشرات والنتائج والجداول
   والرسوم فوراً. المدخلات غير الصالحة تعرض خطأ صريحاً والمؤشرات —،
   أبداً لا NaN، والتصدير يُمنع مع ذكر السبب.
4. جرّب أقسام النصوص: مفاتيح إدراج B+ ‏(2)، سلسلة المراجع (3)، الجدول
   (6)، طلبات الأقفال (7)، سجل WAL ‏(8)، الاعتماديات (9) — الصيغ
   موثقة على كل حقل. مفاتيح إدراج B+ ومثال الاعتماديات أمثلة تعليمية؛
   وسلسلة المراجع والجدول ولقطة الأقفال وسجل WAL الافتراضية اصطناعية
   موسومة.
5. في القسم 10 الصق أو ارفع CSV بالترويسة الدقيقة
   `timestamp,query_ms,rows_returned,buffer_hits,buffer_reads` أو حلّل
   العيّنة الاصطناعية الموسومة SYNTHETIC. الصفوف السيئة تُعرض مع السطر
   والسبب.
6. صدّر النتائج CSV أو JSON من لوحة التحكم. اسأل صابونة AI (الكرة
   الحمراء) عن المؤشرات الحية أو أي قسم، بالعربية أو الإنجليزية.
7. بدّل اللغة من الزر في الشريط العلوي — كل شيء يتبدل والمدخلات وCSV
   محفوظة.

## Model notes / ملاحظات النموذج

Equations, references and limits: [`docs/MODEL_NOTES.md`](docs/MODEL_NOTES.md).
Test record: [`TEST_LOG.md`](TEST_LOG.md).

## Contact / التواصل

Instagram [@hd34](https://instagram.com/hd34) ·
[+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada · MIT License
