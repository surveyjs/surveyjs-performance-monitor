# survey-library · react · 29.12.2026 01:10 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52422941717

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 498 | −1% | 0% | 🟢 **−12%** |
| complexLogic/answer/first | 152 | +2% | −1% | 🟢 **−38%** |
| complexLogic/answer/type | 435 | 0% | 0% | 🟢 **−26%** |
| complexLogic/load/paint | 1444 | +1% | +2% | 🟢 **−14%** |
| expressions/load/paint | 3734 | −1% | +1% | 0% |
| large/load/paint | 546 | −1% | +3% | +5% |
| manyPages/load/paint | 818 | −1% | +2% | +3% |
| manyPages/pages/locale | 74.9 | 0% | +3% | −4% |
| manyPages/pages/next10 | 377 | −1% | +6% | +6% |
| manyPages/pages/preview | 4555 | +1% | 0% | +1% |
| records-10k/load/paint | 1849 | 0% | +1% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 262 | 0% | +1% | 🟢 **−20%** |
| records-10k/records/edit-cell@orders | 428 | 0% | −1% | 🟢 **−22%** |
| records-10k/records/filter-set@orders | 700 | +1% | +2% | 🟢 **−15%** |
| records-10k/records/last@orders | 242 | +1% | −2% | 🟢 **−25%** |
| records-10k/records/next@orders | 191 | −3% | −4% | 🟢 **−26%** |
| records-10k/records/sort-header@orders | 196 | +2% | +2% | 🟢 **−26%** |
| records-1k/load/paint | 688 | +1% | 0% | −7% |
| records-1k/records/next@ordersPanel | 72.5 | +5% | +3% | −2% |
| records-plain/records/next@panelsPaged | 46.5 | −3% | 0% | +2% |
| records-plain/records/sort-1@panels30 | 104 | 0% | −1% | 0% |
| records-plain/records/sort-1@panelsPaged | 53.2 | −2% | +2% | +3% |
| records-plain/records/sort-header@orders30 | 109 | −1% | 0% | 🟢 **−15%** |
| records-plain/records/sort-header@ordersPaged | 68.8 | +2% | −2% | −12% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−10% | −13% | −11% | −11% | −13% | −12% | 🟢 |
| complexLogic/answer/first | −38% | −43%..−33% | −40% | −41% | −36% | −36% | −39% | 🟢 |
| complexLogic/answer/type | −26% | −36%..−21% | −27% | −29% | −29% | −24% | −34% | 🟢 |
| complexLogic/load/paint | −14% | −16%..−12% | −14% | −14% | −12% | −14% | −14% | 🟢 |
| records-10k/load/paint | −16% | −19%..−13% | −15% | −16% | −19% | −16% | −16% | 🟢 |
| records-10k/records/add-row@orders | −20% | −27%..−14% | −16% | −24% | −21% | −22% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −24%..−19% | −23% | −20% | −22% | −23% | −21% | 🟢 |
| records-10k/records/filter-set@orders | −15% | −19%..−10% | −14% | −15% | −17% | −11% | −15% | 🟢 |
| records-10k/records/last@orders | −25% | −28%..−21% | −24% | −23% | −24% | −25% | −27% | 🟢 |
| records-10k/records/next@orders | −26% | −34%..−18% | −31% | −25% | −23% | −29% | −22% | 🟢 |
| records-10k/records/sort-header@orders | −26% | −32%..−20% | −25% | −22% | −28% | −25% | −29% | 🟢 |
| records-plain/records/sort-header@orders30 | −15% | −20%..−10% | −12% | −13% | −16% | −17% | −17% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −12% | −15%..−7% | −9% | −13% | −13% | −12% | −10% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 367.7 → 359.16 (heap), blinkHeapGrowth -25.18 → -25.2 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 342.36 → 362.06 (heap), blinkHeapGrowth -29.99 → -24.91 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 290.85 → 361.73 (heap), blinkHeapGrowth -36.18 → -23.35 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 320.09 → 305.74 (heap)
- complexLogic/answer/type (7D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 284.3 → 303.98 (heap), blinkHeapGrowth -2.29 → -2.55 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 378.26 → 308.65 (heap), blinkHeapGrowth -2.29 → -2.55 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 40.88 → 40.93 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 42.32 → 40.55 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 41.35 → 40.79 (heap)
- manyPages/pages/next10 (1D): layoutCount 15 → 16 (render), recalcStyleCount 15 → 16 (render), jsHeapGrowth 145.59 → 146.54 (heap), blinkHeapGrowth 32.94 → 40.4 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 141.24 → 146.29 (heap), blinkHeapGrowth 38.56 → 36.56 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 140.71 → 145.9 (heap), blinkHeapGrowth 7.04 → 40.73 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 581.92 → 577.87 (heap), blinkHeapGrowth 5.39 → 5.27 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 577.85 → 578.04 (heap), blinkHeapGrowth 5.65 → 5.32 (heap)
- manyPages/pages/preview (30D): jsHeapGrowth 574.47 → 574.98 (heap), blinkHeapGrowth 5.4 → 5.45 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 265.1 → 270.82 (heap), blinkHeapGrowth 2.23 → 2.06 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 262.62 → 269.93 (heap), blinkHeapGrowth 2.52 → 2.22 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 256.92 → 269.62 (heap), blinkHeapGrowth 2.54 → 6.35 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 93.06 → 92.3 (heap), blinkHeapGrowth -19.97 → -28.12 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 92.34 → 94.17 (heap), blinkHeapGrowth -25.51 → -22.09 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 90.19 → 93.1 (heap), blinkHeapGrowth 0.67 → -19.97 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 257.26 → 257.29 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 259.14 → 257.17 (heap), blinkHeapGrowth -1.65 → -1.91 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 273.81 → 258.55 (heap), blinkHeapGrowth -1.65 → -1.91 (heap)
- records-10k/records/last@orders (1D): jsHeapGrowth 505.02 → 506.12 (heap), blinkHeapGrowth 2.66 → 2.53 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 505.37 → 506.91 (heap), blinkHeapGrowth 35.82 → 5.06 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 503.83 → 505.77 (heap), blinkHeapGrowth 40.1 → 5.51 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 174.6 → 173.92 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 173.55 → 175.16 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 177.13 → 173.93 (heap), blinkHeapGrowth 4.09 → 31.51 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 475.99 → 473.24 (heap), blinkHeapGrowth 8.35 → 10.28 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 473.98 → 472.31 (heap), blinkHeapGrowth 25.61 → 7.5 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 472.95 → 474.27 (heap), blinkHeapGrowth 30.81 → 24.88 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 118.12 → 118.53 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 117.28 → 118.77 (heap), blinkHeapGrowth 20.83 → 28.36 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 116.81 → 119.41 (heap), blinkHeapGrowth 30.14 → 20.83 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 117.09 → 113.88 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 113.44 → 115.09 (heap), blinkHeapGrowth 13.88 → 13.87 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 112.76 → 112.57 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 127.23 → 128.32 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 128.5 → 127.24 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 128.25 → 127.87 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 121.44 → 120.82 (heap), blinkHeapGrowth 17.69 → 17.57 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 118.96 → 117.36 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 114.85 → 121.25 (heap), blinkHeapGrowth 17.7 → 17.59 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 142.04 → 137.74 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 137.75 → 137.84 (heap), blinkHeapGrowth 26.92 → 26.85 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 153.35 → 137.93 (heap), blinkHeapGrowth 32.33 → 26.85 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 102.38 → 100.52 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 108.42 → 103.18 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 100.92 → 100.71 (heap)

Δ = today / build − 1.
