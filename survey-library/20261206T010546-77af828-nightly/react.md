# survey-library · react · 06.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47591252932

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 674 | = today | 🟢 **−12%** | 🟢 **−10%** |
| complexLogic/answer/first | 275 | = today | 🟢 **−25%** | 🟢 **−30%** |
| complexLogic/answer/type | 347 | = today | 🟢 **−16%** | 🟢 **−15%** |
| complexLogic/load/paint | 1504 | = today | −6% | −6% |
| expressions/load/paint | 5844 | = today | −1% | −4% |
| large/load/paint | 553 | = today | 0% | 🟢 **−11%** |
| manyPages/load/paint | 474 | = today | 0% | −3% |
| manyPages/pages/locale | 62.6 | = today | +3% | −1% |
| manyPages/pages/next10 | 195 | = today | −2% | −5% |
| manyPages/pages/preview | 6815 | = today | +1% | 🟢 **−25%** |
| records-10k/load/paint | 1220 | = today | −7% | 🟢 **−32%** |
| records-10k/records/add-row@orders | 288 | = today | −4% | 0% |
| records-10k/records/edit-cell@orders | 282 | = today | −4% | −2% |
| records-10k/records/filter-set@orders | 497 | = today | +1% | +2% |
| records-10k/records/last@orders | 250 | = today | −1% | +4% |
| records-10k/records/next@orders | 237 | = today | −1% | +4% |
| records-10k/records/sort-header@orders | 465 | = today | −2% | +3% |
| records-1k/load/paint | 712 | = today | −1% | 🟢 **−9%** |
| records-1k/records/next@ordersPanel | 46.2 | = today | +3% | 🟢 **−75%** |
| records-plain/records/next@panelsPaged | 48.6 | = today | 0% | 🟢 **−72%** |
| records-plain/records/sort-1@panels30 | 177 | = today | +4% | 🟢 **−73%** |
| records-plain/records/sort-1@panelsPaged | 53.5 | = today | +3% | 🟢 **−69%** |
| records-plain/records/sort-header@orders30 | 173 | = today | −3% | −3% |
| records-plain/records/sort-header@ordersPaged | 46.7 | = today | +1% | −3% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 250.39 | — | 🟢 **378.82** | 285.41 |
| manyPages/pages/preview | blinkHeapGrowth | 6.32 | — | 6.38 | 🟢 **79.92** |
| records-10k/records/last@orders | jsHeapGrowth | 515.635 | — | 508.66 | 🔴 **293.77** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 472.6 | — | 472.92 | 🔴 **266.96** |
| records-1k/records/next@ordersPanel | jsHeapGrowth | 109.35 | — | 104 | 🟢 **246.63** |
| records-plain/records/next@panelsPaged | jsHeapGrowth | 113.03999999999999 | — | 112.22 | 🟢 **230.3** |
| records-plain/records/sort-1@panels30 | jsHeapGrowth | 154.52499999999998 | — | 153.85 | 🟢 **258.73** |
|  | blinkHeapGrowth | 42.315 | — | 42.32 | 🔴 **-1.39** |
| records-plain/records/sort-1@panelsPaged | jsHeapGrowth | 116.54499999999999 | — | 115.98 | 🟢 **259.07** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −15%..−9% | −14% | −13% | −10% | −13% | −10% | 🟢 |
| complexLogic/answer/first | −25% | −30%..−20% | −28% | −23% | −23% | −27% | −26% | 🟢 |
| complexLogic/answer/type | −16% | −20%..−12% | −15% | −15% | −19% | −17% | −16% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −11%..−8% | −9% | −11% | −11% | −10% | −9% | 🟢 |
| complexLogic/answer/first | −30% | −34%..−27% | −29% | −33% | −30% | −30% | −32% | 🟢 |
| complexLogic/answer/type | −15% | −17%..−11% | −15% | −16% | −13% | −13% | −15% | 🟢 |
| large/load/paint | −11% | −14%..−9% | −11% | −10% | −11% | −11% | −13% | 🟢 |
| manyPages/pages/preview | −25% | −26%..−23% | −25% | −24% | −24% | −25% | −25% | 🟢 |
| records-10k/load/paint | −32% | −33%..−31% | −32% | −33% | −33% | −31% | −31% | 🟢 |
| records-1k/load/paint | −9% | −10%..−8% | −10% | −9% | −9% | −10% | −9% | 🟢 |
| records-1k/records/next@ordersPanel | −75% | −77%..−74% | −76% | −76% | −75% | −74% | −75% | 🟢 |
| records-plain/records/next@panelsPaged | −72% | −73%..−70% | −70% | −72% | −72% | −72% | −72% | 🟢 |
| records-plain/records/sort-1@panels30 | −73% | −76%..−71% | −74% | −72% | −74% | −74% | −73% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −69% | −70%..−68% | −70% | −69% | −70% | −69% | −69% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 296.28 → 311 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 387.14 → 312.89 (heap), blinkHeapGrowth -1.97 → -2.19 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), blinkHeapGrowth -23.78 → -18.41 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 5 → 1 (render), recalcStyleCount 6 → 1 (render), blinkHeapGrowth -17.96 → -20.33 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (7D): jsHeapGrowth 41.08 → 40.72 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 40.59 → 40.75 (heap), blinkHeapGrowth 2.67 → 2.47 (heap)
- manyPages/pages/next10 (7D): layoutCount 16 → 17 (render), recalcStyleCount 16 → 17 (render), jsHeapGrowth 114.32 → 113.52 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 121.12 → 114.91 (heap)
- manyPages/pages/preview (7D): layoutCount 3 → 4 (render), recalcStyleCount 3 → 4 (render), jsHeapGrowth 576.92 → 579.46 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 559.65 → 578.39 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 257.39 → 254.64 (heap), blinkHeapGrowth 2.66 → 2.54 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 261.28 → 256.33 (heap), blinkHeapGrowth 2.61 → 2.54 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 89.16 → 87.9 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 90.89 → 88.71 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 274.39 → 274.72 (heap), blinkHeapGrowth -1.65 → -1.66 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 257.02 → 274.16 (heap), blinkHeapGrowth -1.51 → 2.56 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth -0.41 → 9.52 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 176.96 → 183.81 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 166.03 → 181.4 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 27.55 → 28.86 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 28.05 → 28.47 (heap)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-1k/records/next@ordersPanel (7D): blinkHeapGrowth 5.81 → 18.44 (heap)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 87 → 1 (render), recalcStyleCount 87 → 1 (render), blinkHeapGrowth 2.18 → 4.86 (heap)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 90 → 1 (render), recalcStyleCount 90 → 1 (render), blinkHeapGrowth 3.58 → 13.88 (heap)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 153 → 2 (render), recalcStyleCount 153 → 2 (render)
- records-plain/records/sort-1@panelsPaged (7D): blinkHeapGrowth 17.88 → 17.91 (heap)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 52 → 2 (render), recalcStyleCount 52 → 2 (render), blinkHeapGrowth 3.47 → 17.85 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 179.36 → 176.22 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 171.53 → 178.02 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 103.07 → 104.58 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 99.68 → 103.55 (heap), blinkHeapGrowth 8.36 → 9.39 (heap)

Δ = today / build − 1.
