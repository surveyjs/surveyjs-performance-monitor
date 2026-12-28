# survey-library · react · 28.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52199679187

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 673 | +1% | +1% | 🟢 **−11%** |
| complexLogic/answer/first | 156 | −1% | −3% | 🟢 **−38%** |
| complexLogic/answer/type | 424 | 0% | +1% | 🟢 **−24%** |
| complexLogic/load/paint | 1311 | 0% | 0% | 🟢 **−16%** |
| expressions/load/paint | 3767 | +1% | −4% | +3% |
| large/load/paint | 661 | +1% | +4% | +5% |
| manyPages/load/paint | 790 | 0% | +4% | +5% |
| manyPages/pages/locale | 85.9 | −3% | −1% | −5% |
| manyPages/pages/next10 | 295 | +1% | +5% | +5% |
| manyPages/pages/preview | 6758 | −1% | 0% | 0% |
| records-10k/load/paint | 1547 | 0% | 0% | 🟢 **−17%** |
| records-10k/records/add-row@orders | 317 | 0% | −3% | 🟢 **−24%** |
| records-10k/records/edit-cell@orders | 431 | −1% | −1% | 🟢 **−19%** |
| records-10k/records/filter-set@orders | 394 | +2% | −1% | 🟢 **−15%** |
| records-10k/records/last@orders | 252 | +2% | −5% | 🟢 **−25%** |
| records-10k/records/next@orders | 172 | 0% | −4% | 🟢 **−28%** |
| records-10k/records/sort-header@orders | 253 | 0% | −1% | 🟢 **−28%** |
| records-1k/load/paint | 921 | 0% | 0% | −9% |
| records-1k/records/next@ordersPanel | 43.1 | +1% | +2% | −2% |
| records-plain/records/next@panelsPaged | 64.7 | 0% | −2% | −4% |
| records-plain/records/sort-1@panels30 | 153 | +2% | +1% | +3% |
| records-plain/records/sort-1@panelsPaged | 75.5 | −1% | +1% | +4% |
| records-plain/records/sort-header@orders30 | 113 | −2% | −2% | 🟢 **−16%** |
| records-plain/records/sort-header@ordersPaged | 37.1 | +1% | −3% | −12% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −12%..−10% | −11% | −12% | −11% | −11% | −11% | 🟢 |
| complexLogic/answer/first | −38% | −41%..−33% | −37% | −39% | −38% | −38% | −34% | 🟢 |
| complexLogic/answer/type | −24% | −28%..−21% | −22% | −26% | −26% | −25% | −24% | 🟢 |
| complexLogic/load/paint | −16% | −17%..−15% | −16% | −16% | −17% | −16% | −16% | 🟢 |
| records-10k/load/paint | −17% | −19%..−16% | −19% | −18% | −17% | −17% | −16% | 🟢 |
| records-10k/records/add-row@orders | −24% | −28%..−21% | −26% | −26% | −24% | −25% | −22% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −22%..−17% | −18% | −20% | −21% | −19% | −21% | 🟢 |
| records-10k/records/filter-set@orders | −15% | −16%..−12% | −14% | −14% | −15% | −15% | −13% | 🟢 |
| records-10k/records/last@orders | −25% | −27%..−22% | −24% | −24% | −24% | −26% | −25% | 🟢 |
| records-10k/records/next@orders | −28% | −31%..−24% | −28% | −28% | −30% | −28% | −24% | 🟢 |
| records-10k/records/sort-header@orders | −28% | −28%..−27% | −28% | −28% | −28% | −27% | −28% | 🟢 |
| records-plain/records/sort-header@orders30 | −16% | −22%..−9% | −13% | −15% | −20% | −17% | −12% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 359.49 → 363.35 (heap), blinkHeapGrowth -24.95 → -25.96 (heap)
- complexLogic/answer/first (7D): layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 337.31 → 363.14 (heap), blinkHeapGrowth -29.11 → -25.89 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 293.66 → 362.14 (heap), blinkHeapGrowth -35.67 → -24.92 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 319.48 → 316.61 (heap), blinkHeapGrowth -2.55 → -2.49 (heap)
- complexLogic/answer/type (7D): layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 283.31 → 319.47 (heap), blinkHeapGrowth -2.29 → -2.55 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 378.11 → 314.38 (heap), blinkHeapGrowth -2.29 → -2.55 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 40.7 → 40.51 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 41.6 → 40.15 (heap), blinkHeapGrowth 2.47 → 2.46 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 41.44 → 40.34 (heap), blinkHeapGrowth 2.47 → 2.46 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 144.61 → 144.68 (heap), blinkHeapGrowth -24.97 → 2.28 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 140.33 → 143.7 (heap), blinkHeapGrowth 2.06 → 2.04 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 139.29 → 144.25 (heap), blinkHeapGrowth -26.64 → -31.08 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 580.64 → 581.61 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 579.38 → 583.02 (heap)
- manyPages/pages/preview (30D): jsHeapGrowth 576.95 → 582.83 (heap), blinkHeapGrowth 6.32 → 6.26 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 267.33 → 264.62 (heap), blinkHeapGrowth 39.55 → 38.63 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 262.32 → 265.16 (heap), blinkHeapGrowth 3.34 → 2.78 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 257.64 → 267.56 (heap), blinkHeapGrowth 3.18 → 3.01 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 95.65 → 92.94 (heap), blinkHeapGrowth -19.97 → -22.11 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 91.48 → 90.43 (heap), blinkHeapGrowth -27.09 → -15.4 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 86.57 → 93.46 (heap), blinkHeapGrowth -24.68 → -15.4 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 255.44 → 257.66 (heap), blinkHeapGrowth 75.53 → 2.56 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 258.94 → 256.68 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 274.5 → 256.3 (heap), blinkHeapGrowth 2.56 → 69.88 (heap)
- records-10k/records/last@orders (1D): jsHeapGrowth 506.66 → 504.88 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 504.98 → 505.37 (heap), blinkHeapGrowth 5.99 → 5.04 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 503.15 → 505.72 (heap), blinkHeapGrowth 40.1 → 35.88 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 173.79 → 170.3 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 174.38 → 172.74 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 176.2 → 174.09 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 470.52 → 471.48 (heap), blinkHeapGrowth 26.21 → 25.19 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 470.11 → 471.25 (heap), blinkHeapGrowth 26.3 → 26.36 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 473.09 → 471.25 (heap), blinkHeapGrowth 27.84 → 26.69 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 107.12 → 105.81 (heap), blinkHeapGrowth 18.45 → 18.44 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 106.42 → 106.13 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 103.85 → 107.11 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 115.57 → 115.84 (heap), blinkHeapGrowth 12.68 → 12.67 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 112.31 → 115.74 (heap), blinkHeapGrowth 12.68 → 12.67 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 112.4 → 115.22 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 157.41 → 156.74 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 157.18 → 157.15 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 152.46 → 157.32 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 119.83 → 119.77 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 118.75 → 119.55 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 115.18 → 120.97 (heap), blinkHeapGrowth 16.85 → 16.84 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 140.84 → 140.71 (heap), blinkHeapGrowth 26.82 → 26.89 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 132.02 → 135.89 (heap), blinkHeapGrowth 26.82 → 26.78 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 153.97 → 135.49 (heap), blinkHeapGrowth 32.38 → 26.78 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 108.02 → 107.75 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 109.31 → 107.18 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 103.4 → 105.89 (heap), blinkHeapGrowth 9.39 → 9.12 (heap)

Δ = today / build − 1.
