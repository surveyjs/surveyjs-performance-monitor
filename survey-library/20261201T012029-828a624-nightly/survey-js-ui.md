# survey-library · survey-js-ui · 01.12.2026 01:20 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46552525451

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 612 | 🟢 **−14%** | 🟢 **−14%** | 🟢 **−15%** |
| complexLogic/answer/first | 296 | +1% | −5% | −3% |
| complexLogic/answer/type | 490 | −6% | −6% | −1% |
| complexLogic/load/paint | 1540 | +1% | +1% | +2% |
| expressions/load/paint | 6151 | +1% | −5% | −5% |
| large/load/paint | 556 | 0% | −4% | −7% |
| manyPages/load/paint | 611 | −1% | −1% | −1% |
| manyPages/pages/locale | 64.2 | +2% | 0% | −14% |
| manyPages/pages/next10 | 358 | +2% | −1% | 0% |
| records-10k/load/paint | 1848 | 0% | +1% | 🟢 **−18%** |
| records-10k/records/add-row@orders | 423 | −1% | +4% | +4% |
| records-10k/records/edit-cell@orders | 430 | +1% | +2% | −7% |
| records-10k/records/filter-set@orders | 651 | +2% | +1% | −6% |
| records-10k/records/last@orders | 254 | −3% | +3% | 🟢 **−53%** |
| records-10k/records/next@orders | 242 | +2% | +2% | 🟢 **−56%** |
| records-10k/records/sort-header@orders | 261 | +2% | +6% | 🟢 **−53%** |
| records-1k/load/paint | 1303 | 0% | +1% | −9% |
| records-1k/records/next@ordersPanel | 68.2 | −2% | +8% | 🟢 **−75%** |
| records-plain/records/next@panelsPaged | 48.3 | +1% | +1% | 🟢 **−75%** |
| records-plain/records/sort-1@panels30 | 113 | 0% | +1% | 🟢 **−78%** |
| records-plain/records/sort-1@panelsPaged | 50.6 | 0% | +2% | 🟢 **−73%** |
| records-plain/records/sort-header@orders30 | 183 | +1% | +3% | 🟢 **−71%** |
| records-plain/records/sort-header@ordersPaged | 84 | +2% | −2% | 🟢 **−64%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 332.96 | 336.17 | 301.12 | 🔴 **258.79** |
| records-10k/records/add-row@orders | listenerGrowth | 0 | = | = | 🟢 **5983** |
|  | nodeGrowth | 0 | = | = | 🟢 **10417** |
|  | jsHeapGrowth | 242.48 | 242.03 | 236.8 | 🟢 **25811.95** |
|  | blinkHeapGrowth | 2.37 | = | 2.37 | 🟢 **5974.88** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 75.26 | 74.03 | 71.73 | 🟢 **127.96** |
| records-10k/records/filter-set@orders | listenerGrowth | 0 | = | = | 🟢 **4200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 264.1 | 262.35 | 261.91 | 🟢 **17236.45** |
|  | blinkHeapGrowth | -3.01 | -3.01 | = | 🟢 **4099.49** |
| records-10k/records/last@orders | listenerGrowth | 0 | = | = | 🟢 **4000** |
|  | nodeGrowth | 0 | = | = | 🟢 **6934** |
|  | jsHeapGrowth | 484.59 | 485.37 | 🔴 **280.43** | 🟢 **17124.76** |
|  | blinkHeapGrowth | 42.1 | 42.1 | = | 🟢 **3987.53** |
| records-10k/records/next@orders | listenerGrowth | 0 | = | = | 🟢 **4200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 157.63 | 157.13 | 150.75 | 🟢 **17316.37** |
|  | blinkHeapGrowth | 31.39 | = | = | 🟢 **4085.83** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **5992** |
|  | nodeGrowth | 0 | = | = | 🟢 **10392** |
|  | jsHeapGrowth | 467.31 | 463.84 | 🔴 **263.84** | 🟢 **25480.17** |
|  | blinkHeapGrowth | 30.63 | = | 30.27 | 🟢 **5977.49** |
| records-1k/records/next@ordersPanel | listenerGrowth | 0 | = | = | 🟢 **2440** |
|  | nodeGrowth | 0 | = | = | 🟢 **4878** |
|  | jsHeapGrowth | 99.57 | 107.95 | 98.73 | 🟢 **11163.72** |
|  | blinkHeapGrowth | 17.9 | 39.88 | 17.9 | 🟢 **2531.19** |
| records-plain/records/next@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **2460** |
|  | nodeGrowth | 0 | = | = | 🟢 **5010** |
|  | jsHeapGrowth | 107.47 | 109 | 104.25 | 🟢 **7295.73** |
|  | blinkHeapGrowth | 12.61 | -12.66 | 12.68 | 🟢 **2351.88** |
| records-plain/records/sort-1@panels30 | listenerGrowth | 0 | = | = | 🟢 **7380** |
|  | nodeGrowth | 0 | = | = | 🟢 **15044** |
|  | jsHeapGrowth | 116.31 | 113.6 | 123.24 | 🟢 **21388.6** |
|  | blinkHeapGrowth | 43.3 | = | = | 🟢 **7045.87** |
| records-plain/records/sort-1@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **2460** |
|  | nodeGrowth | 0 | = | = | 🟢 **5012** |
|  | jsHeapGrowth | 108.85 | 110.7 | 103.64 | 🟢 **7238.68** |
|  | blinkHeapGrowth | 16.58 | = | 16.59 | 🟢 **2349.7** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **5640** |
|  | nodeGrowth | 0 | = | = | 🟢 **9984** |
|  | jsHeapGrowth | 158.4 | 158.03 | 149.22 | 🟢 **12944.45** |
|  | blinkHeapGrowth | 36.12 | = | = | 🟢 **5294.86** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **1880** |
|  | nodeGrowth | 0 | = | = | 🟢 **3330** |
|  | jsHeapGrowth | 97.33 | 96.44 | 99.3 | 🟢 **4451.65** |
|  | blinkHeapGrowth | 10.09 | = | = | 🟢 **1767.17** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −18%..−12% | −16% | −16% | −15% | −13% | −14% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −16%..−11% | −13% | −12% | −14% | −14% | −15% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −15% | −18%..−10% | −13% | −12% | −17% | −16% | −12% | 🟢 |
| manyPages/pages/locale | −14% | −18%..−10% | −16% | −14% | −11% | −14% | −14% | 🔴 |
| records-10k/load/paint | −18% | −21%..−16% | −20% | −18% | −18% | −18% | −19% | 🟢 |
| records-10k/records/last@orders | −53% | −55%..−51% | −53% | −53% | −52% | −54% | −55% | 🟢 |
| records-10k/records/next@orders | −56% | −57%..−55% | −57% | −56% | −56% | −56% | −56% | 🟢 |
| records-10k/records/sort-header@orders | −53% | −55%..−51% | −53% | −53% | −54% | −53% | −52% | 🟢 |
| records-1k/records/next@ordersPanel | −75% | −76%..−75% | −76% | −75% | −75% | −75% | −76% | 🟢 |
| records-plain/records/next@panelsPaged | −75% | −77%..−74% | −76% | −75% | −76% | −76% | −74% | 🟢 |
| records-plain/records/sort-1@panels30 | −78% | −80%..−76% | −77% | −79% | −78% | −78% | −77% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −73% | −75%..−70% | −72% | −73% | −73% | −74% | −71% | 🟢 |
| records-plain/records/sort-header@orders30 | −71% | −72%..−68% | −70% | −69% | −70% | −71% | −68% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −64% | −66%..−62% | −64% | −64% | −65% | −65% | −63% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 294.69 → 296.62 (heap), blinkHeapGrowth -9.18 → -8.47 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 327.67 → 292.04 (heap), blinkHeapGrowth 8.48 → 10.18 (heap)
- complexLogic/answer/first (30D): jsHeapGrowth 300.57 → 295.9 (heap), blinkHeapGrowth -28.98 → 11.95 (heap)
- complexLogic/answer/type (30D): blinkHeapGrowth -2.16 → -2.29 (heap)
- expressions/load/paint (30D): layoutCount 15 → 5 (render), recalcStyleCount 16 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 38.26 → 38.14 (heap), blinkHeapGrowth 2.32 → 2.16 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 39.59 → 37.97 (heap), blinkHeapGrowth 2.16 → 2.32 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 50.89 → 38.48 (heap), blinkHeapGrowth 2.46 → 2.31 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 130.2 → 128.19 (heap), blinkHeapGrowth -16.63 → -14.62 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 131.63 → 128.41 (heap), blinkHeapGrowth -23.62 → -13.05 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 136.11 → 130.65 (heap), blinkHeapGrowth 20.55 → -16.6 (heap)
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
