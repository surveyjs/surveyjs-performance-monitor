# survey-library · react · 07.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47726775725

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 471 | = today | 🟢 **−13%** | 🟢 **−12%** |
| complexLogic/answer/first | 176 | = today | 🟢 **−29%** | 🟢 **−28%** |
| complexLogic/answer/type | 306 | = today | −18% | 🟢 **−15%** |
| complexLogic/load/paint | 2068 | = today | −6% | −7% |
| expressions/load/paint | 4349 | = today | +1% | −4% |
| large/load/paint | 761 | = today | 0% | 🟢 **−11%** |
| manyPages/load/paint | 489 | = today | +1% | −3% |
| manyPages/pages/locale | 90.3 | = today | +3% | −1% |
| manyPages/pages/next10 | 191 | = today | 0% | −6% |
| manyPages/pages/preview | 5399 | = today | +1% | 🟢 **−20%** |
| records-10k/load/paint | 2080 | = today | −7% | 🟢 **−31%** |
| records-10k/records/add-row@orders | 292 | = today | −1% | 0% |
| records-10k/records/edit-cell@orders | 540 | = today | −2% | 0% |
| records-10k/records/filter-set@orders | 648 | = today | −2% | +2% |
| records-10k/records/last@orders | 279 | = today | +1% | +2% |
| records-10k/records/next@orders | 235 | = today | −1% | +3% |
| records-10k/records/sort-header@orders | 257 | = today | −2% | +2% |
| records-1k/load/paint | 962 | = today | −2% | 🟢 **−11%** |
| records-1k/records/next@ordersPanel | 97.7 | = today | −1% | 🟢 **−68%** |
| records-plain/records/next@panelsPaged | 57.5 | = today | −1% | 🟢 **−70%** |
| records-plain/records/sort-1@panels30 | 185 | = today | +1% | 🟢 **−73%** |
| records-plain/records/sort-1@panelsPaged | 90.1 | = today | +3% | 🟢 **−66%** |
| records-plain/records/sort-header@orders30 | 95.8 | = today | −2% | 0% |
| records-plain/records/sort-header@ordersPaged | 45.3 | = today | −1% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 251.06 | — | 🟢 **373.86** | 286.96 |
| records-10k/records/last@orders | jsHeapGrowth | 515.815 | — | 502.3 | 🔴 **296.72** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 472.49 | — | 475.1 | 🔴 **262.38** |
| records-1k/records/next@ordersPanel | jsHeapGrowth | 133.66 | — | 129.13 | 🟢 **251.1** |
| records-plain/records/next@panelsPaged | jsHeapGrowth | 113.175 | — | 112.74 | 🟢 **244.25** |
| records-plain/records/sort-1@panels30 | jsHeapGrowth | 154.11 | — | 154.26 | 🟢 **258.1** |
|  | blinkHeapGrowth | 39.085 | — | 42.1 | 🔴 **-1.32** |
| records-plain/records/sort-1@panelsPaged | jsHeapGrowth | 134.305 | — | 132.14 | 🟢 **255.31** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −14%..−13% | −13% | −13% | −13% | −13% | −13% | 🟢 |
| complexLogic/answer/first | −29% | −32%..−25% | −29% | −31% | −27% | −28% | −27% | 🟢 |
| complexLogic/answer/type | −18% | −31%..+3% | −1% | −24% | −15% | −20% | −17% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−11% | −12% | −12% | −12% | −13% | −13% | 🟢 |
| complexLogic/answer/first | −28% | −33%..−24% | −32% | −31% | −28% | −26% | −28% | 🟢 |
| complexLogic/answer/type | −15% | −20%..−12% | −15% | −14% | −17% | −19% | −16% | 🟢 |
| large/load/paint | −11% | −13%..−10% | −12% | −11% | −12% | −11% | −11% | 🟢 |
| manyPages/pages/preview | −20% | −29%..−20% | −25% | −25% | −27% | −25% | −21% | 🟢 |
| records-10k/load/paint | −31% | −31%..−30% | −31% | −31% | −31% | −31% | −30% | 🟢 |
| records-1k/load/paint | −11% | −12%..−9% | −11% | −11% | −11% | −10% | −10% | 🟢 |
| records-1k/records/next@ordersPanel | −68% | −70%..−66% | −68% | −67% | −70% | −68% | −68% | 🟢 |
| records-plain/records/next@panelsPaged | −70% | −71%..−69% | −71% | −70% | −71% | −70% | −69% | 🟢 |
| records-plain/records/sort-1@panels30 | −73% | −74%..−72% | −73% | −73% | −73% | −73% | −73% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −66% | −70%..−63% | −67% | −66% | −67% | −65% | −70% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 296.15 → 310.89 (heap), blinkHeapGrowth -36.15 → -31.55 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), layoutCount 1 → 0 (render), recalcStyleCount 3 → 1 (render), jsHeapGrowth 385.76 → 312.8 (heap), blinkHeapGrowth -30.58 → -32.53 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), blinkHeapGrowth -18.48 → -20.31 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 5 → 1 (render), recalcStyleCount 6 → 1 (render), blinkHeapGrowth -2.21 → -20.26 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (7D): jsHeapGrowth 40.71 → 40.89 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 41.4 → 41.06 (heap), blinkHeapGrowth 2.66 → 2.54 (heap)
- manyPages/pages/next10 (7D): layoutCount 16 → 17 (render), recalcStyleCount 16 → 17 (render), jsHeapGrowth 115 → 114.49 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 120.29 → 113.62 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 574.75 → 576.13 (heap), blinkHeapGrowth 6.32 → 6.28 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 545.31 → 579.14 (heap), blinkHeapGrowth 35.28 → 6.26 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 257.73 → 256.56 (heap), blinkHeapGrowth 2.41 → 2.54 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 252.38 → 256.91 (heap), blinkHeapGrowth 2.61 → 2.29 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 88.3 → 88.89 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 87.94 → 92.1 (heap), blinkHeapGrowth -39.2 → -30.56 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 273.02 → 271.8 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 258.11 → 269.97 (heap), blinkHeapGrowth -1.51 → -1.65 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 58.55 → 62.46 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 7.26 → 57.08 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 176.28 → 181.97 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 165.45 → 180.87 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 28.92 → 30.45 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 30.81 → 31.21 (heap)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-1k/records/next@ordersPanel (7D): blinkHeapGrowth 25.91 → 25.9 (heap)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 96 → 1 (render), recalcStyleCount 96 → 1 (render), blinkHeapGrowth 69.67 → 46.64 (heap)
- records-plain/records/next@panelsPaged (7D): blinkHeapGrowth 12.68 → 12.67 (heap)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 93 → 1 (render), recalcStyleCount 93 → 1 (render), blinkHeapGrowth 2.51 → 12.67 (heap)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 153 → 2 (render), recalcStyleCount 153 → 2 (render)
- records-plain/records/sort-1@panelsPaged (7D): blinkHeapGrowth 19.84 → 19.88 (heap)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 52 → 2 (render), recalcStyleCount 52 → 2 (render), blinkHeapGrowth 5.32 → 19.89 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 135.63 → 139.35 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 132.42 → 138.88 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 100.81 → 103.38 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 99.75 → 103.69 (heap), blinkHeapGrowth 8.36 → 9.39 (heap)

Δ = today / build − 1.
