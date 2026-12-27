# survey-library · react · 27.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52035619972

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 497 | 0% | +1% | 🟢 **−12%** |
| complexLogic/answer/first | 191 | +2% | 0% | 🟢 **−35%** |
| complexLogic/answer/type | 298 | −1% | +1% | 🟢 **−28%** |
| complexLogic/load/paint | 1311 | 0% | +1% | 🟢 **−15%** |
| expressions/load/paint | 6205 | +3% | 0% | +2% |
| large/load/paint | 540 | 0% | +5% | +5% |
| manyPages/load/paint | 491 | −1% | +3% | +5% |
| manyPages/pages/locale | 55.4 | −3% | −1% | +1% |
| manyPages/pages/next10 | 287 | +4% | +9% | +4% |
| manyPages/pages/preview | 4435 | +1% | −1% | 0% |
| records-10k/load/paint | 1500 | 0% | 0% | 🟢 **−18%** |
| records-10k/records/add-row@orders | 238 | +2% | −1% | 🟢 **−22%** |
| records-10k/records/edit-cell@orders | 271 | −2% | −6% | 🟢 **−23%** |
| records-10k/records/filter-set@orders | 693 | +1% | −1% | 🟢 **−15%** |
| records-10k/records/last@orders | 251 | +1% | −4% | 🟢 **−25%** |
| records-10k/records/next@orders | 298 | +2% | −3% | 🟢 **−27%** |
| records-10k/records/sort-header@orders | 331 | −2% | −1% | 🟢 **−28%** |
| records-1k/load/paint | 654 | 0% | +1% | −8% |
| records-1k/records/next@ordersPanel | 65.7 | 0% | +3% | −3% |
| records-plain/records/next@panelsPaged | 68.8 | +2% | +1% | −1% |
| records-plain/records/sort-1@panels30 | 103 | −3% | −1% | −1% |
| records-plain/records/sort-1@panelsPaged | 51.2 | +3% | +3% | +1% |
| records-plain/records/sort-header@orders30 | 70.4 | 0% | −1% | 🟢 **−15%** |
| records-plain/records/sort-header@ordersPaged | 69.5 | 0% | −5% | −10% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −15%..−11% | −12% | −14% | −13% | −12% | −12% | 🟢 |
| complexLogic/answer/first | −35% | −39%..−33% | −35% | −36% | −39% | −36% | −35% | 🟢 |
| complexLogic/answer/type | −28% | −33%..−23% | −28% | −28% | −24% | −28% | −32% | 🟢 |
| complexLogic/load/paint | −15% | −17%..−14% | −14% | −16% | −15% | −15% | −15% | 🟢 |
| records-10k/load/paint | −18% | −18%..−17% | −18% | −18% | −18% | −18% | −18% | 🟢 |
| records-10k/records/add-row@orders | −22% | −25%..−19% | −20% | −21% | −24% | −23% | −22% | 🟢 |
| records-10k/records/edit-cell@orders | −23% | −26%..−19% | −25% | −21% | −23% | −23% | −22% | 🟢 |
| records-10k/records/filter-set@orders | −15% | −17%..−12% | −16% | −13% | −15% | −16% | −13% | 🟢 |
| records-10k/records/last@orders | −25% | −29%..−22% | −26% | −24% | −24% | −26% | −28% | 🟢 |
| records-10k/records/next@orders | −27% | −29%..−25% | −26% | −27% | −27% | −28% | −25% | 🟢 |
| records-10k/records/sort-header@orders | −28% | −30%..−26% | −28% | −28% | −27% | −28% | −30% | 🟢 |
| records-plain/records/sort-header@orders30 | −15% | −18%..−11% | −17% | −12% | −16% | −15% | −14% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −10% | −12%..−10% | −11% | −11% | −11% | −11% | −10% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 359.34 → 363.07 (heap)
- complexLogic/answer/first (7D): layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 336.63 → 359.75 (heap), blinkHeapGrowth -8.06 → -8.72 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 294.9 → 361.63 (heap), blinkHeapGrowth -2.31 → -8.72 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 318.6 → 317.07 (heap), blinkHeapGrowth -13.07 → -12.57 (heap)
- complexLogic/answer/type (7D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 283.37 → 318.33 (heap), blinkHeapGrowth -16.29 → -12.85 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 382.83 → 321.64 (heap), blinkHeapGrowth -2.35 → -12.55 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 40.05 → 40.31 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 42.28 → 40.28 (heap), blinkHeapGrowth 2.47 → 2.32 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 41.19 → 40.24 (heap), blinkHeapGrowth 2.32 → 2.17 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 144.7 → 143.11 (heap), blinkHeapGrowth 2.04 → 2.06 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 139.99 → 145.3 (heap), blinkHeapGrowth 0.88 → 2.18 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 139.56 → 144.99 (heap), blinkHeapGrowth 2.04 → 2.05 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 579.42 → 580.24 (heap), blinkHeapGrowth 5.1 → 5.17 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 576.93 → 580.97 (heap), blinkHeapGrowth 5.03 → 5.27 (heap)
- manyPages/pages/preview (30D): jsHeapGrowth 572.63 → 581.71 (heap), blinkHeapGrowth 5.23 → 5.11 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 264.27 → 263.17 (heap), blinkHeapGrowth 6.73 → 6.6 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 263.51 → 267.01 (heap), blinkHeapGrowth 6.72 → 6.6 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 256.74 → 266.6 (heap), blinkHeapGrowth 3.03 → 6.47 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 93.54 → 93.76 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 92.42 → 95.12 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 91.35 → 92.86 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 256.78 → 256.85 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 258.77 → 256.35 (heap), blinkHeapGrowth -1.65 → -1.91 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 274.53 → 257.07 (heap), blinkHeapGrowth -1.65 → -1.91 (heap)
- records-10k/records/last@orders (1D): jsHeapGrowth 506.82 → 506.25 (heap), blinkHeapGrowth 4.42 → 4.04 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 505.42 → 506.51 (heap), blinkHeapGrowth 61.02 → 3.98 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 502.87 → 506.52 (heap), blinkHeapGrowth 40.1 → -3.72 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 174.03 → 173.54 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 176.71 → 173.99 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 176.19 → 173.71 (heap), blinkHeapGrowth 27.36 → 31.57 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 470.38 → 470.39 (heap), blinkHeapGrowth 24.18 → 22.87 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 470.96 → 470 (heap), blinkHeapGrowth 22.94 → 22.68 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 473.02 → 470.5 (heap), blinkHeapGrowth 27.55 → 21.56 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 105.72 → 106.34 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 105.75 → 105.78 (heap), blinkHeapGrowth 17.5 → 17.51 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 118.19 → 104.99 (heap), blinkHeapGrowth 20.82 → 17.51 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 115.35 → 115.37 (heap), blinkHeapGrowth 12.67 → 12.68 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 113.03 → 115.34 (heap), blinkHeapGrowth 12.68 → 12.67 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 111.98 → 115.59 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 127.13 → 126.94 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 127.37 → 127.08 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 128.02 → 127.49 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 122.04 → 121.88 (heap), blinkHeapGrowth 17.81 → 17.69 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 118.14 → 122.46 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 114.13 → 120.44 (heap), blinkHeapGrowth 17.58 → 17.59 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 141.4 → 141.49 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 138.13 → 141.26 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 136 → 141.55 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 101.86 → 104.46 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 108.61 → 103.96 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 103.61 → 101.64 (heap)

Δ = today / build − 1.
