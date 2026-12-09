# survey-library · react · 09.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48201850389

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 661 | 0% | 0% | 🟢 **−11%** |
| complexLogic/answer/first | 181 | −1% | −1% | 🟢 **−29%** |
| complexLogic/answer/type | 394 | −4% | −2% | −14% |
| complexLogic/load/paint | 1461 | +1% | −1% | −6% |
| expressions/load/paint | 3346 | 0% | −3% | −2% |
| large/load/paint | 879 | +1% | −1% | 🟢 **−12%** |
| manyPages/load/paint | 444 | −1% | +1% | −3% |
| manyPages/pages/locale | 79 | +2% | +2% | +4% |
| manyPages/pages/next10 | 208 | 0% | −1% | −5% |
| manyPages/pages/preview | 4605 | 0% | 0% | 🟢 **−25%** |
| records-10k/load/paint | 1541 | 0% | 🟢 **−18%** | 🟢 **−40%** |
| records-10k/records/add-row@orders | 241 | +2% | 🟢 **−12%** | 🟢 **−18%** |
| records-10k/records/edit-cell@orders | 448 | +1% | 🟢 **−13%** | 🟢 **−17%** |
| records-10k/records/filter-set@orders | 464 | +2% | −7% | −7% |
| records-10k/records/last@orders | 204 | +1% | 🟢 **−21%** | 🟢 **−19%** |
| records-10k/records/next@orders | 193 | +1% | 🟢 **−20%** | 🟢 **−17%** |
| records-10k/records/sort-header@orders | 275 | 0% | 🟢 **−20%** | 🟢 **−19%** |
| records-1k/load/paint | 707 | 0% | −4% | 🟢 **−11%** |
| records-1k/records/next@ordersPanel | 48.5 | +1% | +4% | 🟢 **−76%** |
| records-plain/records/next@panelsPaged | 73.9 | +2% | +1% | 🟢 **−70%** |
| records-plain/records/sort-1@panels30 | 102 | +2% | 0% | 🟢 **−78%** |
| records-plain/records/sort-1@panelsPaged | 83.2 | +1% | +2% | 🟢 **−67%** |
| records-plain/records/sort-header@orders30 | 123 | +1% | +1% | −4% |
| records-plain/records/sort-header@ordersPaged | 46.8 | −1% | 0% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 512.22 | 511.75 | 506.86 | 🔴 **297** |
|  | blinkHeapGrowth | 36.12 | 40.28 | 🔴 **1.36** | 39.91 |
| records-10k/records/sort-header@orders | jsHeapGrowth | 470.72 | 469.49 | 473.36 | 🔴 **268.29** |
| records-1k/records/next@ordersPanel | jsHeapGrowth | 110.02 | 110.1 | 107.85 | 🟢 **241.24** |
|  | blinkHeapGrowth | 18.44 | = | = | 🔴 **2.2** |
| records-plain/records/next@panelsPaged | jsHeapGrowth | 114.59 | 114.43 | 111.46 | 🟢 **244.56** |
| records-plain/records/sort-1@panels30 | jsHeapGrowth | 128.42 | 128.24 | 123.16 | 🟢 **259.41** |
|  | blinkHeapGrowth | 43.36 | = | = | 🔴 **1.99** |
| records-plain/records/sort-1@panelsPaged | jsHeapGrowth | 134.07 | 133.99 | 131.15 | 🟢 **254.83** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −18% | −19%..−16% | −18% | −16% | −18% | −17% | −18% | 🟢 |
| records-10k/records/add-row@orders | −12% | −16%..−8% | −9% | −13% | −14% | −12% | −13% | 🟢 |
| records-10k/records/edit-cell@orders | −13% | −16%..−10% | −13% | −15% | −11% | −15% | −14% | 🟢 |
| records-10k/records/last@orders | −21% | −23%..−18% | −19% | −22% | −20% | −20% | −19% | 🟢 |
| records-10k/records/next@orders | −20% | −23%..−17% | −22% | −19% | −21% | −19% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −20% | −23%..−15% | −19% | −20% | −16% | −21% | −20% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −12%..−11% | −11% | −12% | −11% | −11% | −12% | 🟢 |
| complexLogic/answer/first | −29% | −32%..−27% | −31% | −28% | −29% | −30% | −30% | 🟢 |
| complexLogic/answer/type | −14% | −21%..−2% | −20% | −12% | −11% | −7% | −10% | 🔴 |
| large/load/paint | −12% | −13%..−11% | −12% | −12% | −11% | −13% | −11% | 🟢 |
| manyPages/pages/preview | −25% | −28%..−23% | −24% | −27% | −25% | −26% | −26% | 🟢 |
| records-10k/load/paint | −40% | −42%..−37% | −38% | −39% | −40% | −41% | −39% | 🟢 |
| records-10k/records/add-row@orders | −18% | −22%..−14% | −21% | −18% | −16% | −17% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −20%..−12% | −15% | −19% | −15% | −17% | −17% | 🟢 |
| records-10k/records/last@orders | −19% | −20%..−16% | −19% | −16% | −18% | −18% | −19% | 🟢 |
| records-10k/records/next@orders | −17% | −23%..−14% | −20% | −17% | −19% | −20% | −15% | 🟢 |
| records-10k/records/sort-header@orders | −19% | −21%..−18% | −20% | −19% | −20% | −19% | −18% | 🟢 |
| records-1k/load/paint | −11% | −12%..−9% | −11% | −11% | −11% | −11% | −9% | 🟢 |
| records-1k/records/next@ordersPanel | −76% | −77%..−74% | −74% | −76% | −75% | −76% | −75% | 🟢 |
| records-plain/records/next@panelsPaged | −70% | −71%..−70% | −70% | −70% | −70% | −71% | −70% | 🟢 |
| records-plain/records/sort-1@panels30 | −78% | −78%..−77% | −78% | −78% | −78% | −78% | −78% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −67% | −68%..−65% | −67% | −66% | −66% | −66% | −67% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 322.94 → 324.46 (heap), blinkHeapGrowth -32.53 → -5.64 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 368.18 → 322.42 (heap), blinkHeapGrowth -32.85 → -9.43 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 3 → 2 (render), jsHeapGrowth 386.73 → 322.29 (heap), blinkHeapGrowth -26.18 → -9.43 (heap)
- complexLogic/answer/type (1D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 266.51 → 262.92 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 277.82 → 265.41 (heap), blinkHeapGrowth -2.29 → -2.35 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 6 → 2 (render), recalcStyleCount 7 → 2 (render), jsHeapGrowth 302.26 → 267.18 (heap), blinkHeapGrowth -2.21 → -2.35 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 41.7 → 41.69 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 41.68 → 41.35 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 38.95 → 41.71 (heap), blinkHeapGrowth 2.67 → 2.47 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 125.89 → 125.64 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 125.03 → 123.63 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 17 (render), recalcStyleCount 26 → 17 (render), jsHeapGrowth 132.02 → 123.21 (heap), blinkHeapGrowth 0.11 → -0.06 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 578.77 → 574.8 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 575.12 → 576.78 (heap), blinkHeapGrowth 5.93 → 5.65 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 559.01 → 573.95 (heap), blinkHeapGrowth 5.6 → 4.86 (heap)
- records-10k/load/paint (7D): expressionRuns 80912 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 259.32 → 258.18 (heap), blinkHeapGrowth 2.54 → 2.53 (heap)
- records-10k/records/add-row@orders (7D): expressionRuns 20529 → 20129 (work), jsHeapGrowth 255.96 → 258.67 (heap), blinkHeapGrowth 2.41 → 2.52 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 260.4 → 259.19 (heap), blinkHeapGrowth 2.48 → 6.73 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 92.09 → 92.84 (heap), blinkHeapGrowth -32.02 → -27.29 (heap)
- records-10k/records/edit-cell@orders (7D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 89.37 → 94.96 (heap), blinkHeapGrowth -30.56 → -27.54 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 89.11 → 91.45 (heap), blinkHeapGrowth -31.24 → -27.21 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 270.73 → 271.04 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 271.68 → 271.08 (heap), blinkHeapGrowth -1.66 → 2.56 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 256.64 → 271.09 (heap), blinkHeapGrowth -1.52 → 2.56 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 175.61 → 176.4 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 174.41 → 178.82 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 162.81 → 177.22 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 30.37 → 26.12 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 26.49 → 26.21 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 28.07 → 27.62 (heap)
- records-1k/load/paint (7D): expressionRuns 8912 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 90 → 1 (render), recalcStyleCount 90 → 1 (render)
- records-plain/records/next@panelsPaged (7D): blinkHeapGrowth 12.75 → 12.74 (heap)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 99 → 1 (render), recalcStyleCount 99 → 1 (render), blinkHeapGrowth 4.45 → 12.75 (heap)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 153 → 2 (render), recalcStyleCount 153 → 2 (render)
- records-plain/records/sort-1@panelsPaged (1D): blinkHeapGrowth 19.83 → 19.84 (heap)
- records-plain/records/sort-1@panelsPaged (7D): blinkHeapGrowth 19.83 → 19.84 (heap)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 52 → 2 (render), recalcStyleCount 52 → 2 (render), blinkHeapGrowth 5.32 → 19.83 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 134.32 → 137.1 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 129.34 → 138.58 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 132.86 → 134.27 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 103.08 → 103.99 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 102.33 → 104.92 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 99.73 → 104.71 (heap), blinkHeapGrowth 8.36 → 9.39 (heap)

Δ = today / build − 1.
