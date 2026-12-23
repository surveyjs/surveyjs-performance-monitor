# survey-library · react · 23.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51214771919

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 477 | 0% | +1% | 🟢 **−12%** |
| complexLogic/answer/first | 157 | +1% | 0% | 🟢 **−40%** |
| complexLogic/answer/type | 432 | +3% | 0% | 🟢 **−30%** |
| complexLogic/load/paint | 2500 | 0% | +1% | 🟢 **−16%** |
| expressions/load/paint | 3343 | +2% | 0% | −5% |
| large/load/paint | 547 | 0% | +1% | −4% |
| manyPages/load/paint | 645 | 0% | +1% | 0% |
| manyPages/pages/locale | 96 | +4% | +2% | +4% |
| manyPages/pages/next10 | 318 | +2% | +1% | 0% |
| manyPages/pages/preview | 5271 | +1% | +1% | +1% |
| records-10k/load/paint | 1062 | 0% | −1% | 🟢 **−17%** |
| records-10k/records/add-row@orders | 375 | 0% | −4% | 🟢 **−18%** |
| records-10k/records/edit-cell@orders | 231 | 0% | −7% | 🟢 **−22%** |
| records-10k/records/filter-set@orders | 384 | 0% | −6% | 🟢 **−9%** |
| records-10k/records/last@orders | 218 | +1% | −7% | 🟢 **−22%** |
| records-10k/records/next@orders | 328 | 0% | −8% | 🟢 **−23%** |
| records-10k/records/sort-header@orders | 209 | +2% | −6% | 🟢 **−24%** |
| records-1k/load/paint | 1209 | −1% | −3% | −8% |
| records-1k/records/next@ordersPanel | 95.8 | −2% | +5% | +3% |
| records-plain/records/next@panelsPaged | 52.7 | 0% | −5% | +3% |
| records-plain/records/sort-1@panels30 | 170 | +2% | −1% | 0% |
| records-plain/records/sort-1@panelsPaged | 65.5 | +1% | +1% | +1% |
| records-plain/records/sort-header@orders30 | 76.9 | −3% | 🟢 **−14%** | 🟢 **−15%** |
| records-plain/records/sort-header@ordersPaged | 39.2 | −1% | −10% | −9% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 506.9 | 506.05 | 512.48 | 🔴 **303.56** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 472.65 | 472.35 | 471.11 | 🔴 **271.66** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −14% | −18%..−11% | −14% | −15% | −12% | −17% | −15% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−12% | −13% | −12% | −13% | −13% | −13% | 🟢 |
| complexLogic/answer/first | −40% | −42%..−38% | −39% | −40% | −39% | −40% | −41% | 🟢 |
| complexLogic/answer/type | −30% | −33%..−27% | −29% | −28% | −29% | −30% | −32% | 🟢 |
| complexLogic/load/paint | −16% | −17%..−13% | −15% | −16% | −16% | −15% | −13% | 🟢 |
| records-10k/load/paint | −17% | −18%..−15% | −17% | −16% | −16% | −17% | −17% | 🟢 |
| records-10k/records/add-row@orders | −18% | −20%..−17% | −17% | −18% | −18% | −19% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −27%..−16% | −26% | −23% | −22% | −20% | −19% | 🟢 |
| records-10k/records/filter-set@orders | −9% | −14%..−8% | −10% | −9% | −12% | −12% | −13% | 🟢 |
| records-10k/records/last@orders | −22% | −26%..−15% | −23% | −20% | −23% | −20% | −17% | 🟢 |
| records-10k/records/next@orders | −23% | −26%..−20% | −24% | −21% | −23% | −23% | −25% | 🟢 |
| records-10k/records/sort-header@orders | −24% | −25%..−21% | −21% | −24% | −23% | −23% | −24% | 🟢 |
| records-plain/records/sort-header@orders30 | −15% | −19%..−11% | −14% | −16% | −12% | −15% | −18% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): layoutCount 0 → 1 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 338.86 → 345.22 (heap), blinkHeapGrowth -29.04 → -26.49 (heap)
- complexLogic/answer/first (7D): layoutCount 0 → 1 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 336.74 → 343.09 (heap), blinkHeapGrowth -30.03 → -23.84 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), layoutCount 0 → 1 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 405.33 → 344.65 (heap), blinkHeapGrowth -37.36 → -25.19 (heap)
- complexLogic/answer/type (1D): layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 289.17 → 290.59 (heap), blinkHeapGrowth -2.29 → -2.49 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 282.42 → 296.77 (heap), blinkHeapGrowth -2.29 → -2.49 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 316.14 → 291.03 (heap), blinkHeapGrowth -2.29 → -2.49 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 42.29 → 41.99 (heap), blinkHeapGrowth 2.54 → 2.46 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 42.31 → 42.48 (heap), blinkHeapGrowth 2.54 → 2.46 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 42.41 → 42.18 (heap), blinkHeapGrowth 2.5 → 2.46 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 142.09 → 147.11 (heap), blinkHeapGrowth -29.67 → 1.12 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 141.46 → 146.86 (heap), blinkHeapGrowth -26.21 → 5.27 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 143.57 → 145.48 (heap), blinkHeapGrowth -28.42 → 9.5 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 578 → 583.24 (heap), blinkHeapGrowth 5.89 → 7.34 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 579.59 → 582.07 (heap), blinkHeapGrowth 5.9 → 5.82 (heap)
- manyPages/pages/preview (30D): jsHeapGrowth 577.54 → 583.67 (heap), blinkHeapGrowth 6.01 → 5.82 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 263.79 → 261.26 (heap), blinkHeapGrowth 3.88 → 35.45 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 258.87 → 260.91 (heap), blinkHeapGrowth 3.89 → 39.81 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 252.19 → 262.66 (heap), blinkHeapGrowth 3.46 → 35.38 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 86.99 → 86.65 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 81.37 → 85.58 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 88.72 → 85.76 (heap), blinkHeapGrowth 0.67 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 259.07 → 259.19 (heap), blinkHeapGrowth 85.27 → 83.15 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 270.58 → 259.14 (heap), blinkHeapGrowth 81.14 → 83.07 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 271.44 → 259.6 (heap), blinkHeapGrowth 67.39 → 74.64 (heap)
- records-10k/records/last@orders (1D): blinkHeapGrowth 5.93 → 2.97 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 5.87 → -2.02 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 64.24 → -2.06 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 174.01 → 176.28 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 178.02 → 174.41 (heap), blinkHeapGrowth 31.63 → 31.57 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 170.3 → 174.86 (heap), blinkHeapGrowth 27.36 → 31.57 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 26.35 → 26.17 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 30.45 → 72.48 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 128.79 → 128.92 (heap), blinkHeapGrowth 26.08 → 40.06 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 133.76 → 129.95 (heap), blinkHeapGrowth 25.91 → 25.92 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 127.44 → 128.94 (heap), blinkHeapGrowth 39.23 → 33.8 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 114.04 → 114.41 (heap), blinkHeapGrowth 13.88 → 12.67 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 114.59 → 114.77 (heap), blinkHeapGrowth 13.88 → 13.87 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 108.02 → 114.7 (heap), blinkHeapGrowth 13.88 → 13.87 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 156.66 → 157.78 (heap), blinkHeapGrowth 42.43 → 37.32 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 156.95 → 157.62 (heap), blinkHeapGrowth 42.44 → 42.59 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 154.03 → 157.17 (heap), blinkHeapGrowth 40.27 → 42.66 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 118.58 → 119.78 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 117.85 → 119.63 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 112.18 → 119.7 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 137.69 → 138.3 (heap), blinkHeapGrowth 26.95 → 26.81 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 140.25 → 138.3 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 129.67 → 138.4 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 108.77 → 109.59 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.59 → 109.53 (heap), blinkHeapGrowth 9.39 → 9.12 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 100.68 → 107.35 (heap)

Δ = today / build − 1.
