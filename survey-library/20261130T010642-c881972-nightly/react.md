# survey-library · react · 30.11.2026 01:06 UTC

> cancelled: 1 scenario not measured · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46332857862

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 380 | 0% | 0% | −1% |
| complexLogic/answer/first | 298 | +1% | −6% | 0% |
| complexLogic/answer/type | 501 | −1% | −3% | +2% |
| complexLogic/load/paint | 1575 | 0% | 0% | +2% |
| expressions/load/paint | 3613 | 0% | −5% | −4% |
| large/load/paint | 1020 | 0% | −4% | −8% |
| manyPages/load/paint | 454 | 0% | 0% | −1% |
| manyPages/pages/locale | 61.4 | −1% | 0% | −7% |
| manyPages/pages/next10 | 348 | 0% | 0% | +1% |
| manyPages/pages/preview | 4514 | +1% | 0% | 🟢 **−28%** |
| records-10k/load/paint | 1653 | 0% | +1% | 🟢 **−15%** |
| records-10k/records/add-row@orders | 303 | 0% | +2% | 0% |
| records-10k/records/edit-cell@orders | 426 | −1% | +1% | −6% |
| records-10k/records/filter-set@orders | 608 | 0% | +2% | −6% |
| records-10k/records/last@orders | 250 | 0% | +3% | 🟢 **−53%** |
| records-10k/records/next@orders | 243 | +1% | +4% | 🟢 **−55%** |
| records-10k/records/sort-header@orders | 470 | −1% | +2% | 🟢 **−46%** |
| records-1k/load/paint | 736 | 0% | 0% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 49.8 | −5% | −1% | 🟢 **−76%** |
| records-plain/records/next@panelsPaged | 49.5 | 0% | +3% | 🟢 **−72%** |
| records-plain/records/sort-1@panels30 | 113 | +2% | 0% | 🟢 **−76%** |
| records-plain/records/sort-1@panelsPaged | 86.8 | −1% | +1% | 🟢 **−67%** |
| records-plain/records/sort-header@orders30 | 175 | +1% | −3% | 🟢 **−68%** |
| records-plain/records/sort-header@ordersPaged | 42.3 | 0% | +1% | 🟢 **−69%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/first | jsHeapGrowth | 293.97 | 294.2 | 🟢 **406.17** | 331.65 |
| complexLogic/answer/type | jsHeapGrowth | 375.23 | 374.82 | 311.99 | 🔴 **242.4** |
| records-10k/records/add-row@orders | listenerGrowth | 0 | = | = | 🟢 **1704** |
|  | nodeGrowth | 0 | = | = | 🟢 **10417** |
|  | jsHeapGrowth | 256.39 | 257.98 | 252.15 | 🟢 **23368.59** |
|  | blinkHeapGrowth | 2.66 | 2.9 | 2.54 | 🟢 **5439.57** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 88.84 | 88.89 | 89.88 | 🟢 **140.15** |
| records-10k/records/filter-set@orders | listenerGrowth | 0 | = | = | 🟢 **1200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 273.44 | 273.97 | 271.75 | 🟢 **15568.77** |
|  | blinkHeapGrowth | -1.64 | = | = | 🟢 **3676.78** |
| records-10k/records/last@orders | listenerGrowth | 0 | = | = | 🟢 **1140** |
|  | nodeGrowth | 0 | = | = | 🟢 **6934** |
|  | jsHeapGrowth | 509.05 | 506.35 | 🔴 **304.51** | 🟢 **15512.51** |
|  | blinkHeapGrowth | 39.91 | 39.91 | 40.28 | 🟢 **3583.23** |
| records-10k/records/next@orders | listenerGrowth | 0 | = | = | 🟢 **1200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 174.53 | 176.4 | 166.65 | 🟢 **15645.71** |
|  | blinkHeapGrowth | 31.51 | = | = | 🟢 **3662.47** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **1704** |
|  | nodeGrowth | 0 | = | = | 🟢 **10392** |
|  | jsHeapGrowth | 473.07 | 472.49 | 🔴 **272.11** | 🟢 **23057.35** |
|  | blinkHeapGrowth | 27.55 | 28.86 | = | 🟢 **5371.02** |
| records-1k/records/next@ordersPanel | listenerGrowth | 0 | = | = | 🟢 **940** |
|  | nodeGrowth | 0 | = | = | 🟢 **4878** |
|  | jsHeapGrowth | 103.68 | 103.86 | 102.48 | 🟢 **8927.3** |
|  | blinkHeapGrowth | 18.44 | = | = | 🟢 **2272.79** |
| records-plain/records/next@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **1020** |
|  | nodeGrowth | 0 | = | = | 🟢 **5010** |
|  | jsHeapGrowth | 112.27 | 110.11 | 108.28 | 🟢 **5416.44** |
|  | blinkHeapGrowth | 13.88 | = | = | 🟢 **2153.37** |
| records-plain/records/sort-1@panels30 | listenerGrowth | 0 | = | = | 🟢 **3060** |
|  | nodeGrowth | 0 | = | = | 🟢 **15044** |
|  | jsHeapGrowth | 127.43 | 126.92 | 127.96 | 🟢 **15685.51** |
|  | blinkHeapGrowth | 43.36 | = | = | 🟢 **6443.85** |
| records-plain/records/sort-1@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **1020** |
|  | nodeGrowth | 0 | = | = | 🟢 **5012** |
|  | jsHeapGrowth | 132.47 | 131.76 | 128.07 | 🟢 **5396.73** |
|  | blinkHeapGrowth | 19.89 | = | 19.88 | 🟢 **2156.03** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **1740** |
|  | nodeGrowth | 0 | = | = | 🟢 **9984** |
|  | jsHeapGrowth | 177.76 | 179.02 | 164.96 | 🟢 **10941.92** |
|  | blinkHeapGrowth | 36.61 | = | = | 🟢 **4744.48** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **580** |
|  | nodeGrowth | 0 | = | = | 🟢 **3330** |
|  | jsHeapGrowth | 103.56 | 102.89 | 100.69 | 🟢 **3733.54** |
|  | blinkHeapGrowth | 9.12 | 9.39 | = | 🟢 **1583.04** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| manyPages/pages/preview | −28% | −30%..−25% | −27% | −27% | −30% | −27% | −28% | 🟢 |
| records-10k/load/paint | −15% | −22%..−8% | −16% | −19% | −18% | −15% | −10% | 🟢 |
| records-10k/records/last@orders | −53% | −54%..−51% | −53% | −53% | −51% | −53% | −54% | 🟢 |
| records-10k/records/next@orders | −55% | −57%..−52% | −57% | −54% | −54% | −55% | −55% | 🟢 |
| records-10k/records/sort-header@orders | −46% | −48%..−45% | −47% | −47% | −45% | −46% | −46% | 🟢 |
| records-1k/load/paint | −10% | −12%..−8% | −10% | −10% | −11% | −10% | −9% | 🟢 |
| records-1k/records/next@ordersPanel | −76% | −78%..−75% | −78% | −76% | −76% | −77% | −77% | 🟢 |
| records-plain/records/next@panelsPaged | −72% | −73%..−70% | −71% | −72% | −71% | −72% | −72% | 🟢 |
| records-plain/records/sort-1@panels30 | −76% | −77%..−75% | −76% | −77% | −76% | −76% | −77% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −67% | −68%..−65% | −66% | −68% | −67% | −66% | −66% | 🟢 |
| records-plain/records/sort-header@orders30 | −68% | −69%..−67% | −68% | −68% | −68% | −68% | −68% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −69% | −71%..−68% | −69% | −70% | −69% | −69% | −69% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): layoutCount 19 → 5 (render), recalcStyleCount 20 → 6 (render)
- complexLogic/answer/first (30D): recalcStyleCount 2 → 1 (render), blinkHeapGrowth -2.16 → -2.31 (heap)
- complexLogic/answer/type (1D): blinkHeapGrowth -2.35 → -2.29 (heap)
- complexLogic/answer/type (7D): layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render)
- complexLogic/answer/type (30D): layoutCount 6 → 2 (render), recalcStyleCount 7 → 2 (render), blinkHeapGrowth -2.22 → -2.35 (heap)
- expressions/load/paint (30D): layoutCount 14 → 4 (render), recalcStyleCount 15 → 5 (render)
- large/load/paint (30D): recalcStyleCount 4 → 3 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 41.11 → 41.02 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 42.27 → 41.29 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 53.33 → 41.32 (heap), blinkHeapGrowth 2.67 → 2.47 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 138.88 → 138.95 (heap), blinkHeapGrowth 12.28 → 4.58 (heap)
- manyPages/pages/next10 (7D): layoutCount 16 → 15 (render), recalcStyleCount 16 → 15 (render), jsHeapGrowth 142.15 → 139.77 (heap), blinkHeapGrowth -5.45 → 4.51 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 15 (render), recalcStyleCount 26 → 15 (render), jsHeapGrowth 144.31 → 140.8 (heap), blinkHeapGrowth 27.2 → -2.08 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 573.33 → 572.99 (heap), blinkHeapGrowth 5.54 → 5.5 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 581.4 → 574.44 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 542.29 → 575.97 (heap), blinkHeapGrowth 6.46 → 5.33 (heap)
- records-10k/load/paint (30D): conditionRuns 40125 → 40080 (work), expressionRuns 81030 → 80940 (work)
- records-10k/records/add-row@orders (30D): layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render)
- records-10k/records/edit-cell@orders (30D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), blinkHeapGrowth 8.09 → 0.67 (heap)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 4080 (work), expressionRuns 9030 → 8940 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 88 → 1 (render), recalcStyleCount 88 → 1 (render)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 91 → 1 (render), recalcStyleCount 91 → 1 (render)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 154 → 2 (render), recalcStyleCount 154 → 2 (render)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 53 → 2 (render), recalcStyleCount 53 → 2 (render)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
