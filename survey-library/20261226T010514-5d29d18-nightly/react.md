# survey-library · react · 26.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51874973357

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 506 | 0% | +1% | 🟢 **−14%** |
| complexLogic/answer/first | 180 | 0% | +1% | 🟢 **−40%** |
| complexLogic/answer/type | 361 | 0% | +1% | 🟢 **−30%** |
| complexLogic/load/paint | 1300 | −1% | 0% | 🟢 **−16%** |
| expressions/load/paint | 3772 | 0% | 0% | −6% |
| large/load/paint | 1073 | 0% | +3% | 0% |
| manyPages/load/paint | 654 | 0% | +3% | +4% |
| manyPages/pages/locale | 54.7 | −1% | +1% | 0% |
| manyPages/pages/next10 | 345 | −2% | +8% | +3% |
| manyPages/pages/preview | 4640 | +1% | +1% | −1% |
| records-10k/load/paint | 1517 | +1% | +1% | 🟢 **−15%** |
| records-10k/records/add-row@orders | 317 | −3% | 0% | 🟢 **−24%** |
| records-10k/records/edit-cell@orders | 434 | −2% | −2% | 🟢 **−20%** |
| records-10k/records/filter-set@orders | 616 | −2% | 0% | 🟢 **−14%** |
| records-10k/records/last@orders | 205 | −5% | −3% | 🟢 **−23%** |
| records-10k/records/next@orders | 313 | −4% | −3% | 🟢 **−26%** |
| records-10k/records/sort-header@orders | 300 | 0% | −3% | 🟢 **−25%** |
| records-1k/load/paint | 661 | 0% | +1% | −9% |
| records-1k/records/next@ordersPanel | 50.2 | +1% | −1% | −2% |
| records-plain/records/next@panelsPaged | 44.6 | −7% | −6% | +5% |
| records-plain/records/sort-1@panels30 | 177 | +2% | −1% | −3% |
| records-plain/records/sort-1@panelsPaged | 75.7 | −4% | +3% | +3% |
| records-plain/records/sort-header@orders30 | 109 | −3% | 0% | 🟢 **−19%** |
| records-plain/records/sort-header@ordersPaged | 40.1 | −1% | +1% | −9% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −14%..−12% | −14% | −13% | −14% | −13% | −13% | 🟢 |
| complexLogic/answer/first | −40% | −41%..−39% | −40% | −39% | −39% | −40% | −39% | 🟢 |
| complexLogic/answer/type | −30% | −32%..−24% | −26% | −28% | −31% | −27% | −29% | 🟢 |
| complexLogic/load/paint | −16% | −17%..−16% | −16% | −16% | −17% | −17% | −16% | 🟢 |
| records-10k/load/paint | −15% | −19%..−12% | −14% | −18% | −15% | −14% | −15% | 🟢 |
| records-10k/records/add-row@orders | −24% | −29%..−18% | −23% | −28% | −21% | −23% | −22% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −25%..−14% | −20% | −21% | −15% | −21% | −22% | 🟢 |
| records-10k/records/filter-set@orders | −14% | −15%..−12% | −14% | −14% | −14% | −12% | −13% | 🟢 |
| records-10k/records/last@orders | −23% | −27%..−19% | −21% | −24% | −25% | −24% | −21% | 🟢 |
| records-10k/records/next@orders | −26% | −28%..−24% | −26% | −26% | −27% | −26% | −25% | 🟢 |
| records-10k/records/sort-header@orders | −25% | −28%..−20% | −26% | −24% | −27% | −22% | −22% | 🟢 |
| records-plain/records/sort-header@orders30 | −19% | −21%..−15% | −18% | −19% | −20% | −18% | −16% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 361.62 → 359.67 (heap), blinkHeapGrowth -8.73 → -6.23 (heap)
- complexLogic/answer/first (7D): layoutCount 0 → 1 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 337.92 → 365.8 (heap), blinkHeapGrowth -8.06 → -6 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 394.77 → 362.33 (heap), blinkHeapGrowth -2.31 → -5.83 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 318.3 → 318.74 (heap), blinkHeapGrowth -2.61 → -2.55 (heap)
- complexLogic/answer/type (7D): layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 288.43 → 317.84 (heap), blinkHeapGrowth -2.35 → -2.55 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 317.52 → 315.98 (heap), blinkHeapGrowth -2.29 → -2.61 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 39.98 → 39.83 (heap), blinkHeapGrowth 2.17 → 2.32 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 42 → 40.32 (heap), blinkHeapGrowth 2.32 → 2.17 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 43.07 → 40.47 (heap), blinkHeapGrowth 2.32 → 2.17 (heap)
- manyPages/pages/next10 (1D): layoutCount 15 → 16 (render), recalcStyleCount 15 → 16 (render), jsHeapGrowth 144.57 → 145.31 (heap), blinkHeapGrowth 1.8 → 5.33 (heap)
- manyPages/pages/next10 (7D): layoutCount 16 → 15 (render), recalcStyleCount 16 → 15 (render), jsHeapGrowth 140.55 → 145.62 (heap), blinkHeapGrowth 1.52 → 2.36 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 139.88 → 145.3 (heap), blinkHeapGrowth 2.83 → -1.41 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 577.71 → 578.88 (heap), blinkHeapGrowth 5.25 → 5.67 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 576.44 → 576.67 (heap), blinkHeapGrowth 6 → 6.07 (heap)
- manyPages/pages/preview (30D): jsHeapGrowth 577.69 → 575.32 (heap), blinkHeapGrowth 6.14 → 6.07 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 264.07 → 263.78 (heap), blinkHeapGrowth 32.93 → 33.75 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 262.5 → 265.62 (heap), blinkHeapGrowth 33.52 → 2.66 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 252.47 → 265.86 (heap), blinkHeapGrowth 3.35 → 33.01 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 93.75 → 97.16 (heap), blinkHeapGrowth -21.26 → -15.4 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 88.86 → 93.55 (heap), blinkHeapGrowth -27.33 → -26.99 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 87.96 → 96.53 (heap), blinkHeapGrowth 0.67 → -28.15 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 256.28 → 255.14 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 259.74 → 256.37 (heap), blinkHeapGrowth -1.59 → -1.91 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 273.16 → 256.53 (heap), blinkHeapGrowth -1.65 → -1.91 (heap)
- records-10k/records/last@orders (1D): jsHeapGrowth 504.1 → 504.57 (heap), blinkHeapGrowth 3.67 → 36.12 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 504.74 → 504.52 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 506.99 → 505.75 (heap), blinkHeapGrowth 58.19 → 36.12 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 170.85 → 173.62 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 173.95 → 171.45 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 174.24 → 173.41 (heap), blinkHeapGrowth 27.36 → 31.57 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 471.38 → 474.37 (heap), blinkHeapGrowth 22.54 → 22.57 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 470.82 → 472.59 (heap), blinkHeapGrowth 23.01 → 24.12 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 472.46 → 472.43 (heap), blinkHeapGrowth 27.23 → 23.98 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 105.91 → 105.73 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 106.33 → 105.38 (heap), blinkHeapGrowth 18.44 → 18.45 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 102.64 → 105.69 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 115.08 → 115.66 (heap), blinkHeapGrowth 13.87 → -0.79 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 115.26 → 115.56 (heap), blinkHeapGrowth 13.88 → 0 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 109.67 → 115.55 (heap), blinkHeapGrowth 3.44 → 13.87 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 154.66 → 154.43 (heap), blinkHeapGrowth 42.36 → 42.76 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 155.13 → 155.24 (heap), blinkHeapGrowth 42.46 → 40.01 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 157.37 → 154.93 (heap), blinkHeapGrowth 42.15 → 42.75 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 121.43 → 121.1 (heap), blinkHeapGrowth 16.85 → 16.84 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 118.24 → 121.91 (heap), blinkHeapGrowth 16.85 → 16.86 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 112.96 → 121.32 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 135.21 → 136.05 (heap), blinkHeapGrowth 26.65 → 26.61 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 138.04 → 141.74 (heap), blinkHeapGrowth 26.69 → 26.65 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 128.75 → 141.01 (heap), blinkHeapGrowth 27.21 → 26.61 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 109.13 → 108.16 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 108.58 → 108.01 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 103.56 → 106.81 (heap)

Δ = today / build − 1.
