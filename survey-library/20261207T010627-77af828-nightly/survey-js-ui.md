# survey-library · survey-js-ui · 07.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47726775725

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 350 | = today | 🟢 **−13%** | 🟢 **−13%** |
| complexLogic/answer/first | 256 | = today | 🟢 **−28%** | 🟢 **−31%** |
| complexLogic/answer/type | 319 | = today | 🟢 **−17%** | 🟢 **−15%** |
| complexLogic/load/paint | 2717 | = today | −6% | −7% |
| expressions/load/paint | 4807 | = today | 0% | −3% |
| large/load/paint | 768 | = today | +1% | 🟢 **−13%** |
| manyPages/load/paint | 855 | = today | +1% | −4% |
| manyPages/pages/locale | 50.6 | = today | −2% | −2% |
| manyPages/pages/next10 | 227 | = today | +2% | −3% |
| records-10k/load/paint | 1607 | = today | −6% | 🟢 **−27%** |
| records-10k/records/add-row@orders | 296 | = today | −4% | −1% |
| records-10k/records/edit-cell@orders | 301 | = today | −6% | −1% |
| records-10k/records/filter-set@orders | 490 | = today | −2% | −1% |
| records-10k/records/last@orders | 450 | = today | −1% | +2% |
| records-10k/records/next@orders | 314 | = today | 0% | +1% |
| records-10k/records/sort-header@orders | 458 | = today | −3% | 0% |
| records-1k/load/paint | 714 | = today | −1% | −9% |
| records-1k/records/next@ordersPanel | 49 | = today | +2% | 🟢 **−76%** |
| records-plain/records/next@panelsPaged | 47.4 | = today | −2% | 🟢 **−70%** |
| records-plain/records/sort-1@panels30 | 137 | = today | +2% | 🟢 **−75%** |
| records-plain/records/sort-1@panelsPaged | 89 | = today | −1% | 🟢 **−67%** |
| records-plain/records/sort-header@orders30 | 160 | = today | 0% | −2% |
| records-plain/records/sort-header@ordersPaged | 69.3 | = today | 0% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 489.7 | — | 480.35 | 🔴 **272.75** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | — | = | 🟢 **341** |
|  | nodeGrowth | 0 | — | = | 🟢 **489** |
|  | jsHeapGrowth | 463.37 | — | 463.33 | 🟢 **2435.83** |
|  | blinkHeapGrowth | 26.46 | — | = | 🟢 **311.7** |
| records-1k/records/next@ordersPanel | jsHeapGrowth | 104.405 | — | 97.48 | 🟢 **237.34** |
| records-plain/records/next@panelsPaged | jsHeapGrowth | 111.33 | — | 109.05 | 🟢 **249.32** |
| records-plain/records/sort-1@panels30 | jsHeapGrowth | 140.58499999999998 | — | 137.28 | 🟢 **237.46** |
|  | blinkHeapGrowth | 53.65 | — | = | 🔴 **-8.67** |
| records-plain/records/sort-1@panelsPaged | jsHeapGrowth | 126.455 | — | 128.18 | 🟢 **247.36** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −16%..−9% | −13% | −14% | −11% | −11% | −13% | 🟢 |
| complexLogic/answer/first | −28% | −31%..−26% | −27% | −27% | −30% | −28% | −29% | 🟢 |
| complexLogic/answer/type | −17% | −21%..−14% | −19% | −16% | −18% | −19% | −15% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −14%..−12% | −14% | −14% | −13% | −12% | −13% | 🟢 |
| complexLogic/answer/first | −31% | −34%..−27% | −30% | −30% | −31% | −29% | −33% | 🟢 |
| complexLogic/answer/type | −15% | −20%..−12% | −17% | −16% | −13% | −16% | −19% | 🟢 |
| large/load/paint | −13% | −14%..−10% | −12% | −13% | −12% | −13% | −11% | 🟢 |
| records-10k/load/paint | −27% | −31%..−22% | −26% | −30% | −27% | −24% | −26% | 🟢 |
| records-1k/records/next@ordersPanel | −76% | −78%..−75% | −76% | −77% | −76% | −75% | −77% | 🟢 |
| records-plain/records/next@panelsPaged | −70% | −71%..−69% | −71% | −70% | −69% | −70% | −70% | 🟢 |
| records-plain/records/sort-1@panels30 | −75% | −76%..−74% | −75% | −75% | −75% | −75% | −75% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −67% | −68%..−65% | −66% | −67% | −66% | −67% | −67% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 296.2 → 306.15 (heap), blinkHeapGrowth -2.32 → 32.31 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 351.41 → 303.36 (heap), blinkHeapGrowth -2.18 → 32.12 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 337.59 → 297.45 (heap), blinkHeapGrowth -25.48 → -2.29 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 280.9 → 298.5 (heap), blinkHeapGrowth -2.15 → -2.29 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (7D): jsHeapGrowth 38.65 → 38.16 (heap), blinkHeapGrowth 2.16 → 2.02 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 40.98 → 37.88 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 116.52 → 115.14 (heap), blinkHeapGrowth 0.65 → 0.66 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 121.8 → 115.43 (heap), blinkHeapGrowth 0.66 → 0.67 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 241.02 → 241.45 (heap), blinkHeapGrowth 1.75 → 2.25 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 257.81 → 239.69 (heap), blinkHeapGrowth 1.83 → 1.76 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 73.06 → 69.73 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), jsHeapGrowth 75.54 → 70.59 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 262.14 → 259.41 (heap), blinkHeapGrowth -2.75 → 1.2 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 250.85 → 261.4 (heap), blinkHeapGrowth -2.87 → 1.2 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 38.39 → 38.22 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 156.23 → 160.23 (heap), blinkHeapGrowth 52.17 → 53 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 151.97 → 159.66 (heap), blinkHeapGrowth 50.97 → 57.95 (heap)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-1k/records/next@ordersPanel (7D): blinkHeapGrowth 17.49 → 17.56 (heap)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 113 → 1 (render), recalcStyleCount 113 → 1 (render), blinkHeapGrowth 3.79 → 17.55 (heap)
- records-plain/records/next@panelsPaged (7D): blinkHeapGrowth -17.31 → -18.4 (heap)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 61 → 1 (render), recalcStyleCount 61 → 1 (render), blinkHeapGrowth 2.81 → 12.71 (heap)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 181 → 1 (render), recalcStyleCount 181 → 1 (render)
- records-plain/records/sort-1@panelsPaged (7D): blinkHeapGrowth 19.83 → 19.78 (heap)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 102 → 1 (render), recalcStyleCount 102 → 1 (render), blinkHeapGrowth 5.29 → 19.83 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 153.69 → 164.47 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 150.86 → 141.46 (heap), blinkHeapGrowth 36.12 → 32.04 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 97.95 → 98.71 (heap), blinkHeapGrowth 10.32 → 10.39 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 95.97 → 98.6 (heap)

Δ = today / build − 1.
