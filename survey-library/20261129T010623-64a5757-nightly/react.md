# survey-library · react · 29.11.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46209576316

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 541 | = today | 0% | −1% |
| complexLogic/answer/first | 236 | = today | −5% | −1% |
| complexLogic/answer/type | 588 | = today | −7% | 0% |
| complexLogic/load/paint | 2894 | = today | 0% | +2% |
| expressions/load/paint | 4470 | = today | −5% | −3% |
| large/load/paint | 746 | = today | −4% | −8% |
| manyPages/load/paint | 466 | = today | −1% | −1% |
| manyPages/pages/locale | 57.4 | = today | −2% | −6% |
| manyPages/pages/next10 | 200 | = today | −1% | −1% |
| manyPages/pages/preview | 6834 | = today | +1% | 🟢 **−28%** |
| records-10k/load/paint | 2393 | = today | +2% | 🟢 **−18%** |
| records-10k/records/add-row@orders | 527 | = today | +4% | +2% |
| records-10k/records/edit-cell@orders | 423 | = today | +2% | −5% |
| records-10k/records/filter-set@orders | 822 | = today | +2% | −6% |
| records-10k/records/last@orders | 342 | = today | +2% | 🟢 **−49%** |
| records-10k/records/next@orders | 229 | = today | +2% | 🟢 **−56%** |
| records-10k/records/sort-header@orders | 265 | = today | +2% | 🟢 **−50%** |
| records-1k/load/paint | 734 | = today | −1% | 🟢 **−9%** |
| records-1k/records/next@ordersPanel | 50 | = today | −1% | 🟢 **−76%** |
| records-plain/records/next@panelsPaged | 53.3 | = today | +2% | 🟢 **−70%** |
| records-plain/records/sort-1@panels30 | 184 | = today | −2% | 🟢 **−72%** |
| records-plain/records/sort-1@panelsPaged | 50.6 | = today | +1% | 🟢 **−71%** |
| records-plain/records/sort-header@orders30 | 100 | = today | 0% | 🟢 **−73%** |
| records-plain/records/sort-header@ordersPaged | 59.2 | = today | +3% | 🟢 **−65%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/first | jsHeapGrowth | 292.235 | — | 🟢 **404.09** | 327.11 |
| complexLogic/answer/type | jsHeapGrowth | 379.59000000000003 | — | 314.76 | 🔴 **245.41** |
| manyPages/pages/preview | blinkHeapGrowth | 6.32 | — | 6.33 | 🟢 **79.95** |
| records-10k/records/add-row@orders | listenerGrowth | 0 | — | = | 🟢 **1704** |
|  | nodeGrowth | 0 | — | = | 🟢 **10417** |
|  | jsHeapGrowth | 257.735 | — | 252.41 | 🟢 **23376.83** |
|  | blinkHeapGrowth | 3.82 | — | = | 🟢 **5440.8** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 89.86 | — | 88.65 | 🟢 **138.86** |
| records-10k/records/filter-set@orders | listenerGrowth | 0 | — | = | 🟢 **1200** |
|  | nodeGrowth | 0 | — | = | 🟢 **7162** |
|  | jsHeapGrowth | 273.365 | — | 271.18 | 🟢 **15565.85** |
|  | blinkHeapGrowth | -1.65 | — | = | 🟢 **3676.83** |
| records-10k/records/last@orders | listenerGrowth | 0 | — | = | 🟢 **1140** |
|  | nodeGrowth | 0 | — | = | 🟢 **6934** |
|  | jsHeapGrowth | 502.41999999999996 | — | 🔴 **302.26** | 🟢 **15512.25** |
|  | blinkHeapGrowth | 40.1 | — | 40.04 | 🟢 **3583.23** |
| records-10k/records/next@orders | listenerGrowth | 0 | — | = | 🟢 **1200** |
|  | nodeGrowth | 0 | — | = | 🟢 **7162** |
|  | jsHeapGrowth | 176.01 | — | 169.54 | 🟢 **15654.75** |
|  | blinkHeapGrowth | 31.51 | — | = | 🟢 **3662.47** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | — | = | 🟢 **1704** |
|  | nodeGrowth | 0 | — | = | 🟢 **10392** |
|  | jsHeapGrowth | 473.66499999999996 | — | 🔴 **271.48** | 🟢 **23058.06** |
|  | blinkHeapGrowth | 30.83 | — | 30.9 | 🟢 **5371** |
| records-1k/records/next@ordersPanel | listenerGrowth | 0 | — | = | 🟢 **940** |
|  | nodeGrowth | 0 | — | = | 🟢 **4878** |
|  | jsHeapGrowth | 104.275 | — | 103.65 | 🟢 **8927.53** |
|  | blinkHeapGrowth | 18.44 | — | 18.43 | 🟢 **2272.82** |
| records-plain/records/next@panelsPaged | listenerGrowth | 0 | — | = | 🟢 **1020** |
|  | nodeGrowth | 0 | — | = | 🟢 **5010** |
|  | jsHeapGrowth | 112.74 | — | 108.91 | 🟢 **5416.31** |
|  | blinkHeapGrowth | 13.88 | — | = | 🟢 **2153.46** |
| records-plain/records/sort-1@panels30 | listenerGrowth | 0 | — | = | 🟢 **3060** |
|  | nodeGrowth | 0 | — | = | 🟢 **15044** |
|  | jsHeapGrowth | 154.19 | — | 151.83 | 🟢 **15682.99** |
|  | blinkHeapGrowth | 41.745000000000005 | — | 40.34 | 🟢 **6452.42** |
| records-plain/records/sort-1@panelsPaged | listenerGrowth | 0 | — | = | 🟢 **1020** |
|  | nodeGrowth | 0 | — | = | 🟢 **5012** |
|  | jsHeapGrowth | 115.18 | — | 110.88 | 🟢 **5400.18** |
|  | blinkHeapGrowth | 17.58 | — | 17.69 | 🟢 **2154.23** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | — | = | 🟢 **1740** |
|  | nodeGrowth | 0 | — | = | 🟢 **9984** |
|  | jsHeapGrowth | 135.53 | — | 129.9 | 🟢 **10943.68** |
|  | blinkHeapGrowth | 1.05 | — | 0.89 | 🟢 **4748.48** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | — | = | 🟢 **580** |
|  | nodeGrowth | 0 | — | = | 🟢 **3330** |
|  | jsHeapGrowth | 102.315 | — | 97.51 | 🟢 **3777.9** |
|  | blinkHeapGrowth | -1.94 | — | -1.72 | 🟢 **1581.8** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| manyPages/pages/preview | −28% | −30%..−26% | −28% | −26% | −28% | −28% | −29% | 🟢 |
| records-10k/load/paint | −18% | −19%..−16% | −16% | −18% | −18% | −17% | −17% | 🟢 |
| records-10k/records/last@orders | −49% | −50%..−49% | −49% | −49% | −50% | −49% | −49% | 🟢 |
| records-10k/records/next@orders | −56% | −57%..−55% | −57% | −56% | −56% | −56% | −56% | 🟢 |
| records-10k/records/sort-header@orders | −50% | −55%..−47% | −51% | −50% | −51% | −50% | −54% | 🟢 |
| records-1k/load/paint | −9% | −11%..−7% | −9% | −8% | −10% | −9% | −10% | 🟢 |
| records-1k/records/next@ordersPanel | −76% | −77%..−74% | −75% | −76% | −75% | −77% | −75% | 🟢 |
| records-plain/records/next@panelsPaged | −70% | −72%..−67% | −70% | −70% | −70% | −67% | −71% | 🟢 |
| records-plain/records/sort-1@panels30 | −72% | −73%..−71% | −71% | −71% | −72% | −72% | −72% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −71% | −74%..−69% | −72% | −72% | −72% | −70% | −71% | 🟢 |
| records-plain/records/sort-header@orders30 | −73% | −73%..−72% | −73% | −73% | −73% | −73% | −73% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −65% | −66%..−64% | −65% | −65% | −64% | −64% | −66% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): layoutCount 19 → 5 (render), recalcStyleCount 20 → 6 (render)
- complexLogic/answer/first (7D): blinkHeapGrowth -37.3 → -34.59 (heap)
- complexLogic/answer/first (30D): recalcStyleCount 3 → 2 (render), blinkHeapGrowth -2.19 → -32.21 (heap)
- complexLogic/answer/type (30D): layoutCount 6 → 1 (render), recalcStyleCount 7 → 1 (render), blinkHeapGrowth -2.22 → -2.29 (heap)
- expressions/load/paint (30D): layoutCount 14 → 4 (render), recalcStyleCount 15 → 5 (render)
- large/load/paint (30D): recalcStyleCount 4 → 3 (render)
- manyPages/pages/locale (7D): jsHeapGrowth 42.37 → 40.72 (heap), blinkHeapGrowth 2.47 → 2.32 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 52.92 → 40.71 (heap), blinkHeapGrowth 2.67 → 2.47 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 116.64 → 114.33 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 121.23 → 116.62 (heap), blinkHeapGrowth 0.1 → 0.11 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 582.19 → 576.39 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 543.8 → 577.24 (heap)
- records-10k/load/paint (30D): conditionRuns 40125 → 40080 (work), expressionRuns 81030 → 80940 (work)
- records-10k/records/add-row@orders (30D): layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render)
- records-10k/records/edit-cell@orders (30D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), blinkHeapGrowth 8.09 → 0.67 (heap)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 4080 (work), expressionRuns 9030 → 8940 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 89 → 1 (render), recalcStyleCount 89 → 1 (render)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 92 → 1 (render), recalcStyleCount 92 → 1 (render)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 154 → 2 (render), recalcStyleCount 154 → 2 (render)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 53 → 2 (render), recalcStyleCount 53 → 2 (render)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
