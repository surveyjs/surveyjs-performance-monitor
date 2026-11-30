# survey-library · survey-js-ui · 30.11.2026 01:06 UTC

> cancelled: 1 scenario not measured · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46332857862

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 391 | +1% | 0% | −2% |
| complexLogic/answer/first | 235 | +1% | −4% | −1% |
| complexLogic/answer/type | 404 | +1% | −3% | +3% |
| complexLogic/load/paint | 1566 | 0% | −1% | +1% |
| expressions/load/paint | 5779 | 0% | −6% | −5% |
| large/load/paint | 541 | 0% | −6% | −8% |
| manyPages/load/paint | 476 | 0% | 0% | 0% |
| manyPages/pages/locale | 96.7 | +3% | −1% | −14% |
| manyPages/pages/next10 | 215 | +2% | 0% | +2% |
| records-10k/load/paint | 2425 | −1% | +1% | 🟢 **−19%** |
| records-10k/records/add-row@orders | 305 | +1% | +2% | −1% |
| records-10k/records/edit-cell@orders | 308 | 0% | +1% | −8% |
| records-10k/records/filter-set@orders | 478 | +1% | +2% | −4% |
| records-10k/records/last@orders | 246 | −1% | +3% | 🟢 **−54%** |
| records-10k/records/next@orders | 236 | +1% | +2% | 🟢 **−57%** |
| records-10k/records/sort-header@orders | 355 | −1% | +2% | 🟢 **−49%** |
| records-1k/load/paint | 975 | 0% | 0% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 74 | −3% | +1% | 🟢 **−75%** |
| records-plain/records/next@panelsPaged | 49.5 | 0% | +1% | 🟢 **−75%** |
| records-plain/records/sort-1@panels30 | 97.1 | +1% | 0% | 🟢 **−80%** |
| records-plain/records/sort-1@panelsPaged | 64.5 | +1% | 0% | 🟢 **−70%** |
| records-plain/records/sort-header@orders30 | 147 | +1% | −3% | 🟢 **−72%** |
| records-plain/records/sort-header@ordersPaged | 82.1 | 0% | 0% | 🟢 **−64%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 334.28 | 335.33 | 297.77 | 🔴 **251.72** |
| records-10k/records/add-row@orders | listenerGrowth | 0 | = | = | 🟢 **5983** |
|  | nodeGrowth | 0 | = | = | 🟢 **10417** |
|  | jsHeapGrowth | 241.93 | 242.19 | 236.1 | 🟢 **25810.47** |
|  | blinkHeapGrowth | 1.76 | 2.25 | = | 🟢 **6041.94** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 70.75 | 73.17 | 71.53 | 🟢 **129.7** |
| records-10k/records/filter-set@orders | listenerGrowth | 0 | = | = | 🟢 **4200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 262.18 | 262.72 | 261.97 | 🟢 **17234.27** |
|  | blinkHeapGrowth | -3.01 | 1.2 | -3 | 🟢 **4099.48** |
| records-10k/records/last@orders | listenerGrowth | 0 | = | = | 🟢 **4000** |
|  | nodeGrowth | 0 | = | = | 🟢 **6934** |
|  | jsHeapGrowth | 485.67 | 486.46 | 🔴 **280.58** | 🟢 **17122.71** |
|  | blinkHeapGrowth | 42.46 | = | 42.42 | 🟢 **3987.53** |
| records-10k/records/next@orders | listenerGrowth | 0 | = | = | 🟢 **4200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 156.69 | 156.72 | 152.01 | 🟢 **17313.01** |
|  | blinkHeapGrowth | 31.39 | = | = | 🟢 **4085.83** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **5992** |
|  | nodeGrowth | 0 | = | = | 🟢 **10392** |
|  | jsHeapGrowth | 464.21 | 462.75 | 🔴 **265.23** | 🟢 **25477.08** |
|  | blinkHeapGrowth | 26.46 | = | = | 🟢 **5977.49** |
| records-1k/records/next@ordersPanel | listenerGrowth | 0 | = | = | 🟢 **2440** |
|  | nodeGrowth | 0 | = | = | 🟢 **4878** |
|  | jsHeapGrowth | 107.76 | 107.42 | 108.46 | 🟢 **11164.41** |
|  | blinkHeapGrowth | 21.2 | = | 21.21 | 🟢 **2529.41** |
| records-plain/records/next@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **2460** |
|  | nodeGrowth | 0 | = | = | 🟢 **5010** |
|  | jsHeapGrowth | 108.3 | 108.89 | 104.18 | 🟢 **7269.9** |
|  | blinkHeapGrowth | 12.71 | 12.71 | 12.71 | 🟢 **2350.13** |
| records-plain/records/sort-1@panels30 | listenerGrowth | 0 | = | = | 🟢 **7380** |
|  | nodeGrowth | 0 | = | = | 🟢 **15044** |
|  | jsHeapGrowth | 103.85 | 105.05 | 106.24 | 🟢 **21389.43** |
|  | blinkHeapGrowth | 36.41 | 36.41 | = | 🟢 **7045.94** |
| records-plain/records/sort-1@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **2460** |
|  | nodeGrowth | 0 | = | = | 🟢 **5012** |
|  | jsHeapGrowth | 110.31 | 110.98 | 105.58 | 🟢 **7294.75** |
|  | blinkHeapGrowth | 16.58 | = | 16.67 | 🟢 **2409.29** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **5640** |
|  | nodeGrowth | 0 | = | = | 🟢 **9984** |
|  | jsHeapGrowth | 137.57 | 137.92 | 130.74 | 🟢 **12944.15** |
|  | blinkHeapGrowth | 32.04 | = | = | 🟢 **5332.06** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **1880** |
|  | nodeGrowth | 0 | = | = | 🟢 **3330** |
|  | jsHeapGrowth | 95.9 | 98.79 | 93.01 | 🟢 **4451.19** |
|  | blinkHeapGrowth | 10.09 | = | = | 🟢 **1767.17** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| manyPages/pages/locale | −14% | −22%..−1% | −12% | −7% | −12% | −20% | −9% | 🔴 |
| records-10k/load/paint | −19% | −20%..−18% | −20% | −20% | −19% | −19% | −18% | 🟢 |
| records-10k/records/last@orders | −54% | −55%..−52% | −54% | −54% | −54% | −54% | −52% | 🟢 |
| records-10k/records/next@orders | −57% | −58%..−55% | −57% | −58% | −56% | −55% | −56% | 🟢 |
| records-10k/records/sort-header@orders | −49% | −50%..−48% | −49% | −49% | −48% | −49% | −49% | 🟢 |
| records-1k/load/paint | −10% | −10%..−9% | −10% | −9% | −10% | −10% | −10% | 🟢 |
| records-1k/records/next@ordersPanel | −75% | −76%..−74% | −76% | −75% | −74% | −75% | −75% | 🟢 |
| records-plain/records/next@panelsPaged | −75% | −77%..−72% | −72% | −75% | −75% | −74% | −75% | 🟢 |
| records-plain/records/sort-1@panels30 | −80% | −82%..−77% | −80% | −81% | −79% | −79% | −79% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −70% | −71%..−70% | −71% | −70% | −70% | −71% | −70% | 🟢 |
| records-plain/records/sort-header@orders30 | −72% | −72%..−71% | −72% | −72% | −72% | −72% | −71% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −64% | −66%..−63% | −64% | −65% | −65% | −65% | −65% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 296.62 → 297.42 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 327.32 → 296.5 (heap)
- complexLogic/answer/first (30D): jsHeapGrowth 292.84 → 293.1 (heap), blinkHeapGrowth -2.16 → -2.29 (heap)
- complexLogic/answer/type (1D): blinkHeapGrowth -25.21 → -25.46 (heap)
- complexLogic/answer/type (7D): blinkHeapGrowth -26.5 → -25.11 (heap)
- complexLogic/answer/type (30D): blinkHeapGrowth -24.97 → -24.84 (heap)
- expressions/load/paint (30D): layoutCount 15 → 5 (render), recalcStyleCount 16 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 38.92 → 38.81 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 41.11 → 38.64 (heap), blinkHeapGrowth 2.46 → 2.42 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 51.35 → 38.59 (heap)
- manyPages/pages/next10 (1D): blinkHeapGrowth -0.09 → -0.07 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 120.56 → 116.06 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 125.51 → 116.22 (heap)
- records-10k/load/paint (30D): conditionRuns 40125 → 40080 (work), expressionRuns 81030 → 80940 (work)
- records-10k/records/add-row@orders (30D): layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render)
- records-10k/records/edit-cell@orders (30D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), blinkHeapGrowth 8.09 → 0.66 (heap)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 4080 (work), expressionRuns 9030 → 8940 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 61 → 1 (render), recalcStyleCount 61 → 1 (render)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 61 → 1 (render), recalcStyleCount 61 → 1 (render)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 183 → 1 (render), recalcStyleCount 183 → 1 (render)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 63 → 1 (render), recalcStyleCount 63 → 1 (render)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
