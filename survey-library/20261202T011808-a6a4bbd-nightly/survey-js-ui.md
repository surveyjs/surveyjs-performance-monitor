# survey-library · survey-js-ui · 02.12.2026 01:18 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46786070855

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 594 | 0% | 🟢 **−14%** | 🟢 **−14%** |
| complexLogic/answer/first | 201 | 🟢 **−28%** | 🟢 **−31%** | 🟢 **−32%** |
| complexLogic/answer/type | 531 | 🟢 **−11%** | 🟢 **−17%** | 🟢 **−11%** |
| complexLogic/load/paint | 2403 | −4% | −4% | −2% |
| expressions/load/paint | 4664 | +1% | −3% | −4% |
| large/load/paint | 539 | 0% | −3% | −6% |
| manyPages/load/paint | 477 | +1% | 0% | +1% |
| manyPages/pages/locale | 57.3 | −2% | −1% | −13% |
| manyPages/pages/next10 | 225 | 0% | 0% | +4% |
| records-10k/load/paint | 1286 | 0% | +2% | 🟢 **−19%** |
| records-10k/records/add-row@orders | 279 | −5% | −2% | −7% |
| records-10k/records/edit-cell@orders | 531 | −4% | −3% | 🟢 **−11%** |
| records-10k/records/filter-set@orders | 454 | 0% | +3% | −5% |
| records-10k/records/last@orders | 244 | −1% | +4% | 🟢 **−51%** |
| records-10k/records/next@orders | 340 | +1% | +7% | 🟢 **−51%** |
| records-10k/records/sort-header@orders | 458 | 0% | +3% | 🟢 **−49%** |
| records-1k/load/paint | 742 | −1% | 0% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 46.7 | −4% | 0% | 🟢 **−79%** |
| records-plain/records/next@panelsPaged | 50.7 | +1% | +2% | 🟢 **−74%** |
| records-plain/records/sort-1@panels30 | 185 | +1% | −2% | 🟢 **−76%** |
| records-plain/records/sort-1@panelsPaged | 94.5 | 0% | +3% | 🟢 **−67%** |
| records-plain/records/sort-header@orders30 | 176 | −1% | −1% | 🟢 **−71%** |
| records-plain/records/sort-header@ordersPaged | 47.1 | 0% | +2% | 🟢 **−66%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/first | blinkHeapGrowth | -7.46 | 11.69 | 11.7 | 🔴 **-30.92** |
| records-10k/records/add-row@orders | listenerGrowth | 0 | = | = | 🟢 **5983** |
|  | nodeGrowth | 0 | = | = | 🟢 **10417** |
|  | jsHeapGrowth | 241.88 | 240.08 | 238.58 | 🟢 **25809.78** |
|  | blinkHeapGrowth | 1.76 | = | = | 🟢 **6013.68** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 72.29 | 74.54 | 72 | 🟢 **129.58** |
|  | blinkHeapGrowth | -26.52 | 0.66 | -26.64 | 🟢 **4.01** |
| records-10k/records/filter-set@orders | listenerGrowth | 0 | = | = | 🟢 **4200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 257.9 | 265.04 | 264.35 | 🟢 **17235.92** |
|  | blinkHeapGrowth | 1.2 | 1.45 | = | 🟢 **4099.48** |
| records-10k/records/last@orders | listenerGrowth | 0 | = | = | 🟢 **4000** |
|  | nodeGrowth | 0 | = | = | 🟢 **6934** |
|  | jsHeapGrowth | 483.55 | 483.12 | 🔴 **281.87** | 🟢 **17125.6** |
|  | blinkHeapGrowth | 42.42 | = | = | 🟢 **3987.53** |
| records-10k/records/next@orders | listenerGrowth | 0 | = | = | 🟢 **4200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 154.47 | 154.55 | 149.53 | 🟢 **17313.53** |
|  | blinkHeapGrowth | 31.39 | = | = | 🟢 **4085.84** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **5992** |
|  | nodeGrowth | 0 | = | = | 🟢 **10392** |
|  | jsHeapGrowth | 462.63 | 466.39 | 🔴 **266.24** | 🟢 **25480.2** |
|  | blinkHeapGrowth | 26.46 | = | = | 🟢 **5977.51** |
| records-1k/records/next@ordersPanel | listenerGrowth | 0 | = | = | 🟢 **2440** |
|  | nodeGrowth | 0 | = | = | 🟢 **4878** |
|  | jsHeapGrowth | 101.03 | 97.79 | 97.01 | 🟢 **11132.16** |
|  | blinkHeapGrowth | 17.27 | 17.4 | -5.96 | 🟢 **2478.75** |
| records-plain/records/next@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **2460** |
|  | nodeGrowth | 0 | = | = | 🟢 **5010** |
|  | jsHeapGrowth | 107.83 | 107.01 | 104.33 | 🟢 **7272.39** |
|  | blinkHeapGrowth | 12.72 | = | 12.71 | 🟢 **2351.88** |
| records-plain/records/sort-1@panels30 | listenerGrowth | 0 | = | = | 🟢 **7380** |
|  | nodeGrowth | 0 | = | = | 🟢 **15044** |
|  | jsHeapGrowth | 133.34 | 136.73 | 142.31 | 🟢 **21387.32** |
|  | blinkHeapGrowth | 38.76 | 38.94 | = | 🟢 **7040.17** |
| records-plain/records/sort-1@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **2460** |
|  | nodeGrowth | 0 | = | = | 🟢 **5012** |
|  | jsHeapGrowth | 125.19 | 123.9 | 120.5 | 🟢 **7294.35** |
|  | blinkHeapGrowth | 19.83 | 19.84 | = | 🟢 **2418.43** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **5640** |
|  | nodeGrowth | 0 | = | = | 🟢 **9984** |
|  | jsHeapGrowth | 156.45 | 154.7 | 146.11 | 🟢 **12944.91** |
|  | blinkHeapGrowth | 36.12 | = | = | 🟢 **5294.92** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **1880** |
|  | nodeGrowth | 0 | = | = | 🟢 **3330** |
|  | jsHeapGrowth | 96.64 | 95.64 | 94.52 | 🟢 **4423.98** |
|  | blinkHeapGrowth | 9.86 | = | = | 🟢 **1766.18** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −28% | −36%..−19% | −32% | −30% | −21% | −27% | −30% | 🟢 |
| complexLogic/answer/type | −11% | −15%..−7% | −9% | −13% | −10% | −12% | −10% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −15%..−12% | −14% | −14% | −13% | −14% | −13% | 🟢 |
| complexLogic/answer/first | −31% | −36%..−25% | −32% | −27% | −34% | −29% | −29% | 🟢 |
| complexLogic/answer/type | −17% | −28%..−6% | −26% | −13% | −17% | −17% | −14% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −16%..−13% | −15% | −14% | −15% | −14% | −15% | 🟢 |
| complexLogic/answer/first | −32% | −37%..−25% | −28% | −35% | −32% | −28% | −32% | 🟢 |
| complexLogic/answer/type | −11% | −12%..−9% | −11% | −12% | −10% | −10% | −11% | 🟢 |
| manyPages/pages/locale | −13% | −22%..−1% | −11% | −8% | −8% | −20% | −14% | 🔴 |
| records-10k/load/paint | −19% | −21%..−19% | −20% | −20% | −20% | −19% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −11% | −16%..−7% | −11% | −10% | −11% | −15% | −11% | 🟢 |
| records-10k/records/last@orders | −51% | −53%..−47% | −51% | −51% | −51% | −48% | −52% | 🟢 |
| records-10k/records/next@orders | −51% | −53%..−50% | −52% | −51% | −51% | −51% | −51% | 🟢 |
| records-10k/records/sort-header@orders | −49% | −50%..−47% | −49% | −49% | −50% | −48% | −49% | 🟢 |
| records-1k/load/paint | −10% | −11%..−10% | −10% | −11% | −10% | −11% | −10% | 🟢 |
| records-1k/records/next@ordersPanel | −79% | −80%..−78% | −78% | −79% | −79% | −79% | −79% | 🟢 |
| records-plain/records/next@panelsPaged | −74% | −75%..−73% | −74% | −74% | −74% | −74% | −75% | 🟢 |
| records-plain/records/sort-1@panels30 | −76% | −77%..−75% | −76% | −75% | −76% | −76% | −76% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −67% | −69%..−65% | −66% | −68% | −68% | −66% | −68% | 🟢 |
| records-plain/records/sort-header@orders30 | −71% | −72%..−68% | −72% | −71% | −70% | −69% | −70% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −66% | −68%..−62% | −63% | −64% | −67% | −66% | −66% | 🟢 |

## Counters (information)
- calculations/load/paint (1D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 290.99 → 328.37 (heap)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 325 → 327.41 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 298.9 → 328.58 (heap)
- complexLogic/answer/type (1D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 336.1 → 292.14 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 296.31 → 294.4 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 261.7 → 292.02 (heap), blinkHeapGrowth -2.16 → -2.29 (heap)
- complexLogic/load/paint (1D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (1D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 16 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 38.41 → 38.1 (heap), blinkHeapGrowth 2.31 → 2.47 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 39.23 → 38.54 (heap), blinkHeapGrowth 2.46 → 2.32 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 50.97 → 38.46 (heap), blinkHeapGrowth 2.46 → 2.32 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 118.66 → 114.95 (heap), blinkHeapGrowth -0.25 → 0.66 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 119.33 → 114.75 (heap), blinkHeapGrowth 0.66 → 0.65 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 124.84 → 116.26 (heap), blinkHeapGrowth 0.65 → 0.66 (heap)
- records-10k/load/paint (1D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 80912 (work)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 80912 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 80912 (work)
- records-10k/records/add-row@orders (1D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render)
- records-10k/records/edit-cell@orders (1D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work), layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (1D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 8912 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 8912 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 8912 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 61 → 1 (render), recalcStyleCount 61 → 1 (render)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 61 → 1 (render), recalcStyleCount 61 → 1 (render)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 183 → 1 (render), recalcStyleCount 183 → 1 (render)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 63 → 1 (render), recalcStyleCount 63 → 1 (render)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
