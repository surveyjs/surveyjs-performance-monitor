# survey-library · react · 08.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47959664207

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 487 | 0% | +1% | 🟢 **−12%** |
| complexLogic/answer/first | 256 | 0% | 🟢 **−27%** | 🟢 **−30%** |
| complexLogic/answer/type | 356 | +1% | 🟢 **−12%** | 🟢 **−14%** |
| complexLogic/load/paint | 1443 | 0% | −5% | −5% |
| expressions/load/paint | 3717 | +1% | 0% | −3% |
| large/load/paint | 516 | −1% | +1% | 🟢 **−11%** |
| manyPages/load/paint | 462 | 0% | +2% | −2% |
| manyPages/pages/locale | 83.4 | +4% | 0% | −5% |
| manyPages/pages/next10 | 332 | −1% | 0% | −1% |
| manyPages/pages/preview | 4653 | 0% | 0% | 🟢 **−25%** |
| records-10k/load/paint | 2033 | 🟢 **−11%** | 🟢 **−16%** | 🟢 **−38%** |
| records-10k/records/add-row@orders | 433 | 🟢 **−16%** | 🟢 **−20%** | 🟢 **−18%** |
| records-10k/records/edit-cell@orders | 243 | −15% | 🟢 **−20%** | 🟢 **−17%** |
| records-10k/records/filter-set@orders | 456 | −8% | −7% | −8% |
| records-10k/records/last@orders | 199 | 🟢 **−20%** | 🟢 **−20%** | 🟢 **−17%** |
| records-10k/records/next@orders | 199 | 🟢 **−19%** | 🟢 **−21%** | 🟢 **−16%** |
| records-10k/records/sort-header@orders | 201 | 🟢 **−18%** | 🟢 **−21%** | 🟢 **−17%** |
| records-1k/load/paint | 707 | −2% | −4% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 87.3 | −4% | −5% | 🟢 **−70%** |
| records-plain/records/next@panelsPaged | 44.2 | +3% | 0% | 🟢 **−73%** |
| records-plain/records/sort-1@panels30 | 99.7 | −3% | −1% | 🟢 **−78%** |
| records-plain/records/sort-1@panelsPaged | 44.4 | 0% | +6% | 🟢 **−67%** |
| records-plain/records/sort-header@orders30 | 154 | 0% | −1% | −2% |
| records-plain/records/sort-header@ordersPaged | 57.8 | 0% | −1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 262.92 | 250.29 | 🟢 **382.49** | 284.53 |
| records-10k/records/last@orders | jsHeapGrowth | 512.2 | 515.16 | 508.03 | 🔴 **293.66** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 472.47 | 471.99 | 477.3 | 🔴 **267.1** |
| records-1k/records/next@ordersPanel | jsHeapGrowth | 131.46 | 133.73 | 128.59 | 🟢 **251.2** |
|  | blinkHeapGrowth | 44.2 | 43.25 | 46.52 | 🟢 **76.14** |
| records-plain/records/next@panelsPaged | jsHeapGrowth | 113.88 | 112.52 | 110.4 | 🟢 **229.94** |
| records-plain/records/sort-1@panels30 | jsHeapGrowth | 127.94 | 128.37 | 128.36 | 🟢 **258.83** |
|  | blinkHeapGrowth | 43.36 | = | = | 🔴 **-4.9** |
| records-plain/records/sort-1@panelsPaged | jsHeapGrowth | 117.88 | 117.63 | 115.19 | 🟢 **250.01** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −11% | −13%..−9% | −10% | −12% | −12% | −10% | −10% | 🟢 |
| records-10k/records/add-row@orders | −16% | −20%..−7% | −10% | −17% | −13% | −17% | −12% | 🟢 |
| records-10k/records/edit-cell@orders | −15% | −23%..−2% | −4% | −16% | −16% | −13% | −17% | 🔴 |
| records-10k/records/last@orders | −20% | −24%..−15% | −17% | −22% | −19% | −20% | −20% | 🟢 |
| records-10k/records/next@orders | −19% | −30%..−10% | −20% | −19% | −29% | −18% | −17% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −23%..−13% | −17% | −21% | −14% | −20% | −18% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −27% | −30%..−25% | −29% | −27% | −28% | −27% | −29% | 🟢 |
| complexLogic/answer/type | −12% | −15%..−8% | −12% | −10% | −14% | −12% | −10% | 🟢 |
| records-10k/load/paint | −16% | −18%..−16% | −16% | −16% | −17% | −17% | −17% | 🟢 |
| records-10k/records/add-row@orders | −20% | −23%..−16% | −18% | −17% | −19% | −22% | −20% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −23%..−17% | −18% | −22% | −20% | −20% | −21% | 🟢 |
| records-10k/records/last@orders | −20% | −27%..−15% | −26% | −19% | −19% | −22% | −20% | 🟢 |
| records-10k/records/next@orders | −21% | −25%..−17% | −22% | −18% | −20% | −20% | −23% | 🟢 |
| records-10k/records/sort-header@orders | −21% | −26%..−16% | −22% | −17% | −21% | −21% | −24% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−11% | −12% | −12% | −12% | −12% | −12% | 🟢 |
| complexLogic/answer/first | −30% | −32%..−29% | −30% | −31% | −31% | −31% | −29% | 🟢 |
| complexLogic/answer/type | −14% | −21%..−6% | −16% | −18% | −9% | −11% | −16% | 🟢 |
| large/load/paint | −11% | −15%..−8% | −12% | −11% | −10% | −11% | −15% | 🟢 |
| manyPages/pages/preview | −25% | −26%..−23% | −25% | −25% | −24% | −26% | −24% | 🟢 |
| records-10k/load/paint | −38% | −38%..−37% | −37% | −38% | −38% | −38% | −37% | 🟢 |
| records-10k/records/add-row@orders | −18% | −23%..−10% | −14% | −18% | −21% | −13% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −20%..−14% | −17% | −16% | −18% | −19% | −17% | 🟢 |
| records-10k/records/last@orders | −17% | −20%..−15% | −16% | −17% | −18% | −19% | −16% | 🟢 |
| records-10k/records/next@orders | −16% | −20%..−14% | −16% | −18% | −18% | −17% | −14% | 🟢 |
| records-10k/records/sort-header@orders | −17% | −22%..−12% | −18% | −16% | −14% | −20% | −19% | 🟢 |
| records-1k/load/paint | −10% | −12%..−9% | −10% | −11% | −11% | −12% | −10% | 🟢 |
| records-1k/records/next@ordersPanel | −70% | −71%..−69% | −70% | −70% | −70% | −69% | −71% | 🟢 |
| records-plain/records/next@panelsPaged | −73% | −73%..−72% | −73% | −73% | −73% | −73% | −73% | 🟢 |
| records-plain/records/sort-1@panels30 | −78% | −80%..−76% | −78% | −78% | −77% | −80% | −78% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −67% | −68%..−66% | −67% | −67% | −67% | −68% | −67% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (1D): layoutCount 0 → 1 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 309.92 → 323.8 (heap)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 300.63 → 322.26 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 389.88 → 321.4 (heap), blinkHeapGrowth -1.97 → -2.19 (heap)
- complexLogic/answer/type (1D): layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render), blinkHeapGrowth -18.37 → -24.01 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), blinkHeapGrowth -2.35 → -19.73 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 5 → 1 (render), recalcStyleCount 6 → 1 (render), blinkHeapGrowth -16.85 → -19.66 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 41.18 → 40.84 (heap), blinkHeapGrowth 2.54 → 2.55 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 40.61 → 40.99 (heap), blinkHeapGrowth 2.51 → 2.54 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 40.78 → 41.24 (heap), blinkHeapGrowth 2.66 → 2.51 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 140.35 → 138.87 (heap), blinkHeapGrowth 12.4 → 7.54 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 138.73 → 141.34 (heap), blinkHeapGrowth 2.79 → -1.85 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 143.73 → 139.55 (heap), blinkHeapGrowth -5.27 → 6.59 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 574.54 → 577.54 (heap), blinkHeapGrowth 6.12 → 6.48 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 572.77 → 578.43 (heap), blinkHeapGrowth 5.88 → 6.07 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 542.8 → 577.64 (heap), blinkHeapGrowth 6.43 → 5.97 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 260.27 → 262.24 (heap), blinkHeapGrowth 3.82 → 3.84 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 255.64 → 261.93 (heap), blinkHeapGrowth 3.82 → 3.6 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 266.15 → 261.89 (heap), blinkHeapGrowth 7.7 → 3.84 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 90.01 → 82.02 (heap), blinkHeapGrowth 0.67 → 0.74 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 92.38 → 82.98 (heap), blinkHeapGrowth 0.67 → 0.74 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 91.13 → 82.77 (heap), blinkHeapGrowth 0.67 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 274.7 → 272.22 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 277.18 → 270.11 (heap), blinkHeapGrowth -1.66 → 2.56 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 254.28 → 271.39 (heap), blinkHeapGrowth -1.51 → 2.56 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 9.52 → 39.97 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 182.35 → 177.14 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 177.29 → 179.85 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 167.69 → 177.18 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 30.9 → 53.05 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 30.51 → 30.87 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 30.42 → 30.54 (heap)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 80 → 1 (render), recalcStyleCount 80 → 1 (render)
- records-plain/records/next@panelsPaged (1D): blinkHeapGrowth 4.16 → 0.4 (heap)
- records-plain/records/next@panelsPaged (7D): blinkHeapGrowth 3.86 → 4.63 (heap)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 92 → 1 (render), recalcStyleCount 92 → 1 (render), blinkHeapGrowth 3.52 → 3.86 (heap)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 153 → 2 (render), recalcStyleCount 153 → 2 (render)
- records-plain/records/sort-1@panelsPaged (1D): blinkHeapGrowth 8.74 → 7.96 (heap)
- records-plain/records/sort-1@panelsPaged (7D): blinkHeapGrowth 8.73 → 7.75 (heap)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 52 → 2 (render), recalcStyleCount 52 → 2 (render), blinkHeapGrowth 3 → 8.75 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 156.09 → 156.76 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 152.82 → 157.39 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 150.64 → 156.71 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 103.27 → 105.15 (heap), blinkHeapGrowth -2.74 → -3.26 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 101.65 → 104.52 (heap), blinkHeapGrowth -2.31 → -1.7 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 99.63 → 105.18 (heap), blinkHeapGrowth -8.03 → -3.26 (heap)

Δ = today / build − 1.
