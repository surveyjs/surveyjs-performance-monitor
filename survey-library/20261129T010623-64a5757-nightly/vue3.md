# survey-library · vue3 · 29.11.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46209576316

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 715 | = today | 0% | +1% |
| complexLogic/answer/type | 641 | = today | −2% | +5% |
| complexLogic/load/paint | 2716 | = today | −1% | 0% |
| expressions/load/paint | 4704 | = today | −4% | −4% |
| large/load/paint | 620 | = today | −6% | −8% |
| manyPages/load/paint | 776 | = today | −3% | 0% |
| manyPages/pages/next10 | 292 | = today | −2% | −1% |
| records-10k/load/paint | 1433 | = today | +3% | 🟢 **−19%** |
| records-10k/records/edit-cell@orders | 325 | = today | +2% | +3% |
| records-10k/records/sort-header@orders | 285 | = today | +2% | 🟢 **−55%** |
| records-1k/load/paint | 792 | = today | 0% | 🟢 **−8%** |
| records-plain/records/sort-header@orders30 | 175 | = today | −2% | 🟢 **−76%** |
| records-plain/records/sort-header@ordersPaged | 50.7 | = today | −2% | 🟢 **−72%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | listenerGrowth | 0 | — | = | 🟢 **6520** |
|  | nodeGrowth | 0 | — | = | 🟢 **21628** |
|  | jsHeapGrowth | 624.725 | — | 🔴 **316.72** | 🟢 **50160.21** |
|  | blinkHeapGrowth | -25.055 | — | -25.15 | 🟢 **7081.66** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | — | = | 🟢 **6000** |
|  | nodeGrowth | 0 | — | = | 🟢 **20772** |
|  | jsHeapGrowth | 164.515 | — | 161.49 | 🟢 **35235.25** |
|  | blinkHeapGrowth | 36.12 | — | = | 🟢 **6318.1** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | — | = | 🟢 **2000** |
|  | nodeGrowth | 0 | — | = | 🟢 **6925** |
|  | jsHeapGrowth | 92.6 | — | 89.31 | 🟢 **11900.12** |
|  | blinkHeapGrowth | 8.86 | — | = | 🟢 **2109.49** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −19% | −20%..−17% | −18% | −19% | −19% | −18% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −55% | −58%..−51% | −55% | −53% | −54% | −55% | −57% | 🟢 |
| records-1k/load/paint | −8% | −16%..−3% | −9% | −8% | −8% | −8% | −15% | 🟢 |
| records-plain/records/sort-header@orders30 | −76% | −77%..−75% | −76% | −76% | −76% | −76% | −75% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −72% | −73%..−72% | −72% | −72% | −72% | −72% | −73% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (7D): jsHeapGrowth 337.16 → 346.55 (heap)
- complexLogic/answer/type (30D): jsHeapGrowth 313.81 → 349.16 (heap), blinkHeapGrowth -2.17 → -2.3 (heap)
- expressions/load/paint (30D): layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (7D): jsHeapGrowth 134.89 → 135.13 (heap), blinkHeapGrowth -0.4 → -48.67 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 139.2 → 135.87 (heap), blinkHeapGrowth 0.67 → -34.13 (heap)
- records-10k/load/paint (30D): conditionRuns 40125 → 40080 (work), expressionRuns 81030 → 80940 (work)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 60.33 → 64.24 (heap)
- records-10k/records/edit-cell@orders (30D): jsHeapGrowth 68.16 → 63.12 (heap)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 4080 (work), expressionRuns 9030 → 8940 (work)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
