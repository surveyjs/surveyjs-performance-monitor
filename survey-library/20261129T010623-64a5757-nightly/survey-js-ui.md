# survey-library · survey-js-ui · 29.11.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46209576316

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 394 | = today | 0% | −1% |
| complexLogic/answer/first | 221 | = today | −2% | +1% |
| complexLogic/answer/type | 589 | = today | −3% | +1% |
| complexLogic/load/paint | 2107 | = today | −1% | +1% |
| expressions/load/paint | 3790 | = today | −5% | −4% |
| large/load/paint | 520 | = today | −5% | −8% |
| manyPages/load/paint | 447 | = today | −2% | −1% |
| manyPages/pages/locale | 52.8 | = today | +1% | −12% |
| manyPages/pages/next10 | 352 | = today | +1% | +2% |
| records-10k/load/paint | 1324 | = today | +2% | 🟢 **−20%** |
| records-10k/records/add-row@orders | 443 | = today | +4% | +6% |
| records-10k/records/edit-cell@orders | 485 | = today | +2% | −7% |
| records-10k/records/filter-set@orders | 504 | = today | +2% | −7% |
| records-10k/records/last@orders | 253 | = today | +3% | 🟢 **−53%** |
| records-10k/records/next@orders | 243 | = today | +6% | 🟢 **−57%** |
| records-10k/records/sort-header@orders | 355 | = today | +5% | 🟢 **−50%** |
| records-1k/load/paint | 1329 | = today | 0% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 63.9 | = today | +2% | 🟢 **−76%** |
| records-plain/records/next@panelsPaged | 49.6 | = today | +2% | 🟢 **−74%** |
| records-plain/records/sort-1@panels30 | 109 | = today | 0% | 🟢 **−79%** |
| records-plain/records/sort-1@panelsPaged | 47.7 | = today | +4% | 🟢 **−70%** |
| records-plain/records/sort-header@orders30 | 147 | = today | −2% | 🟢 **−73%** |
| records-plain/records/sort-header@ordersPaged | 82.9 | = today | +1% | 🟢 **−63%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/add-row@orders | listenerGrowth | 0 | — | = | 🟢 **5983** |
|  | nodeGrowth | 0 | — | = | 🟢 **10417** |
|  | jsHeapGrowth | 243.70999999999998 | — | 236.05 | 🟢 **25808.87** |
|  | blinkHeapGrowth | 2 | — | 2.37 | 🟢 **5973.08** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 73.495 | — | 71.54 | 🟢 **129.69** |
| records-10k/records/filter-set@orders | listenerGrowth | 0 | — | = | 🟢 **4200** |
|  | nodeGrowth | 0 | — | = | 🟢 **7162** |
|  | jsHeapGrowth | 262.34000000000003 | — | 261.31 | 🟢 **17235.87** |
|  | blinkHeapGrowth | -3.01 | — | = | 🟢 **4099.48** |
| records-10k/records/last@orders | listenerGrowth | 0 | — | = | 🟢 **4000** |
|  | nodeGrowth | 0 | — | = | 🟢 **6934** |
|  | jsHeapGrowth | 484.83500000000004 | — | 🔴 **276.85** | 🟢 **17122.42** |
|  | blinkHeapGrowth | 42.46 | — | = | 🟢 **3987.53** |
| records-10k/records/next@orders | listenerGrowth | 0 | — | = | 🟢 **4200** |
|  | nodeGrowth | 0 | — | = | 🟢 **7162** |
|  | jsHeapGrowth | 156.77499999999998 | — | 151.34 | 🟢 **17312.61** |
|  | blinkHeapGrowth | 31.39 | — | = | 🟢 **4085.83** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | — | = | 🟢 **5992** |
|  | nodeGrowth | 0 | — | = | 🟢 **10392** |
|  | jsHeapGrowth | 464.05 | — | 🔴 **264.25** | 🟢 **25478.48** |
|  | blinkHeapGrowth | 26.46 | — | = | 🟢 **5977.49** |
| records-1k/records/next@ordersPanel | listenerGrowth | 0 | — | = | 🟢 **2440** |
|  | nodeGrowth | 0 | — | = | 🟢 **4878** |
|  | jsHeapGrowth | 97.81 | — | 98.06 | 🟢 **11162.3** |
|  | blinkHeapGrowth | 17.89 | — | 17.9 | 🟢 **2545.17** |
| records-plain/records/next@panelsPaged | listenerGrowth | 0 | — | = | 🟢 **2460** |
|  | nodeGrowth | 0 | — | = | 🟢 **5010** |
|  | jsHeapGrowth | 107.88499999999999 | — | 101.04 | 🟢 **7323.91** |
|  | blinkHeapGrowth | 12.71 | — | 12.6 | 🟢 **2352.33** |
| records-plain/records/sort-1@panels30 | listenerGrowth | 0 | — | = | 🟢 **7380** |
|  | nodeGrowth | 0 | — | = | 🟢 **15044** |
|  | jsHeapGrowth | 116.185 | — | 119.81 | 🟢 **21390.48** |
|  | blinkHeapGrowth | 43.3 | — | = | 🟢 **7046.67** |
| records-plain/records/sort-1@panelsPaged | listenerGrowth | 0 | — | = | 🟢 **2460** |
|  | nodeGrowth | 0 | — | = | 🟢 **5012** |
|  | jsHeapGrowth | 110.66499999999999 | — | 103.38 | 🟢 **7293.02** |
|  | blinkHeapGrowth | -9.78 | — | -0.17 | 🟢 **2350.54** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | — | = | 🟢 **5640** |
|  | nodeGrowth | 0 | — | = | 🟢 **9984** |
|  | jsHeapGrowth | 136.32999999999998 | — | 130.75 | 🟢 **12944.84** |
|  | blinkHeapGrowth | 32.04 | — | = | 🟢 **5349.3** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | — | = | 🟢 **1880** |
|  | nodeGrowth | 0 | — | = | 🟢 **3330** |
|  | jsHeapGrowth | 97.22 | — | 93.22 | 🟢 **4450.36** |
|  | blinkHeapGrowth | 10.09 | — | = | 🟢 **1767.17** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −20% | −22%..−19% | −20% | −21% | −20% | −20% | −21% | 🟢 |
| records-10k/records/last@orders | −53% | −54%..−52% | −53% | −53% | −53% | −53% | −53% | 🟢 |
| records-10k/records/next@orders | −57% | −58%..−55% | −57% | −56% | −57% | −56% | −56% | 🟢 |
| records-10k/records/sort-header@orders | −50% | −51%..−48% | −50% | −50% | −50% | −50% | −48% | 🟢 |
| records-1k/load/paint | −10% | −17%..−4% | −10% | −17% | −9% | −10% | −10% | 🟢 |
| records-1k/records/next@ordersPanel | −76% | −77%..−74% | −75% | −75% | −76% | −77% | −77% | 🟢 |
| records-plain/records/next@panelsPaged | −74% | −75%..−72% | −74% | −73% | −74% | −74% | −72% | 🟢 |
| records-plain/records/sort-1@panels30 | −79% | −81%..−76% | −80% | −77% | −78% | −79% | −79% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −70% | −72%..−66% | −70% | −70% | −69% | −68% | −67% | 🟢 |
| records-plain/records/sort-header@orders30 | −73% | −73%..−72% | −72% | −73% | −72% | −72% | −73% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −63% | −64%..−62% | −63% | −64% | −64% | −63% | −63% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (7D): jsHeapGrowth 329.1 → 296.7 (heap)
- complexLogic/answer/first (30D): jsHeapGrowth 296.59 → 298.31 (heap), blinkHeapGrowth -2.16 → -2.29 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 299.46 → 337.19 (heap)
- complexLogic/answer/type (30D): jsHeapGrowth 262.15 → 337.19 (heap), blinkHeapGrowth -2.16 → -2.29 (heap)
- expressions/load/paint (30D): layoutCount 15 → 5 (render), recalcStyleCount 16 → 5 (render)
- manyPages/pages/locale (7D): jsHeapGrowth 40 → 37.83 (heap), blinkHeapGrowth 2.16 → 2.31 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 51.34 → 37.88 (heap), blinkHeapGrowth 2.32 → 2.17 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 131.41 → 129.65 (heap), blinkHeapGrowth -20.49 → -13.7 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 134.87 → 130.14 (heap), blinkHeapGrowth 10.91 → -15.75 (heap)
- records-10k/load/paint (30D): conditionRuns 40125 → 40080 (work), expressionRuns 81030 → 80940 (work)
- records-10k/records/add-row@orders (30D): layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render)
- records-10k/records/edit-cell@orders (7D): blinkHeapGrowth -32.18 → -32.12 (heap)
- records-10k/records/edit-cell@orders (30D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), blinkHeapGrowth -38.27 → -32.12 (heap)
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
