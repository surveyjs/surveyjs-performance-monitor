# survey-library · react · 30.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52651487587

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 342 | +1% | 0% | 🟢 **−12%** |
| complexLogic/answer/first | 217 | +2% | +3% | 🟢 **−37%** |
| complexLogic/answer/type | 304 | +1% | −1% | 🟢 **−28%** |
| complexLogic/load/paint | 1867 | 0% | 0% | 🟢 **−14%** |
| expressions/load/paint | 4653 | +3% | −2% | 0% |
| large/load/paint | 561 | 0% | +4% | +3% |
| manyPages/load/paint | 458 | +1% | +3% | +5% |
| manyPages/pages/locale | 73 | 0% | −4% | −5% |
| manyPages/pages/next10 | 277 | +4% | +1% | +6% |
| manyPages/pages/preview | 4602 | 0% | −1% | −1% |
| records-10k/load/paint | 1776 | 0% | +1% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 230 | −1% | −1% | 🟢 **−22%** |
| records-10k/records/edit-cell@orders | 237 | 0% | 0% | 🟢 **−23%** |
| records-10k/records/filter-set@orders | 683 | +1% | 0% | 🟢 **−14%** |
| records-10k/records/last@orders | 327 | +1% | −4% | 🟢 **−27%** |
| records-10k/records/next@orders | 194 | −1% | −3% | 🟢 **−23%** |
| records-10k/records/sort-header@orders | 198 | +1% | −1% | 🟢 **−24%** |
| records-1k/load/paint | 668 | 0% | 0% | −8% |
| records-1k/records/next@ordersPanel | 49.7 | −3% | +1% | +3% |
| records-plain/records/next@panelsPaged | 44.9 | 0% | +2% | 0% |
| records-plain/records/sort-1@panels30 | 184 | −1% | +1% | +2% |
| records-plain/records/sort-1@panelsPaged | 59.6 | −1% | 0% | 0% |
| records-plain/records/sort-header@orders30 | 128 | +3% | +1% | 🟢 **−11%** |
| records-plain/records/sort-header@ordersPaged | 75.4 | −2% | +2% | −12% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−9% | −12% | −12% | −12% | −10% | −13% | 🟢 |
| complexLogic/answer/first | −37% | −38%..−35% | −37% | −36% | −37% | −37% | −35% | 🟢 |
| complexLogic/answer/type | −28% | −30%..−24% | −29% | −28% | −28% | −27% | −25% | 🟢 |
| complexLogic/load/paint | −14% | −17%..−13% | −15% | −15% | −16% | −13% | −14% | 🟢 |
| records-10k/load/paint | −16% | −17%..−16% | −16% | −17% | −17% | −17% | −17% | 🟢 |
| records-10k/records/add-row@orders | −22% | −26%..−18% | −22% | −25% | −20% | −21% | −22% | 🟢 |
| records-10k/records/edit-cell@orders | −23% | −27%..−20% | −24% | −26% | −25% | −23% | −21% | 🟢 |
| records-10k/records/filter-set@orders | −14% | −15%..−14% | −14% | −15% | −14% | −14% | −15% | 🟢 |
| records-10k/records/last@orders | −27% | −30%..−22% | −26% | −29% | −28% | −25% | −23% | 🟢 |
| records-10k/records/next@orders | −23% | −34%..−9% | −26% | −30% | −14% | −20% | −21% | 🟢 |
| records-10k/records/sort-header@orders | −24% | −32%..−14% | −21% | −25% | −30% | −18% | −24% | 🟢 |
| records-plain/records/sort-header@orders30 | −11% | −15%..−10% | −11% | −12% | −12% | −13% | −14% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −12% | −19%..−6% | −12% | −8% | −16% | −13% | −14% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): layoutCount 0 → 1 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 360.13 → 359.59 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 342.48 → 354.58 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 294.49 → 360.43 (heap), blinkHeapGrowth -2.19 → -2.36 (heap)
- complexLogic/answer/type (1D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 307.44 → 308.39 (heap), blinkHeapGrowth -12.52 → -12.45 (heap)
- complexLogic/answer/type (7D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 297.4 → 305.62 (heap), blinkHeapGrowth -13.9 → -12.45 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 378.8 → 305.1 (heap), blinkHeapGrowth -22.05 → -12.41 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 40.42 → 40.11 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 41.75 → 40.59 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 41.08 → 40.07 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 145.92 → 145.81 (heap), blinkHeapGrowth 2.01 → 2.05 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 144.52 → 146.86 (heap), blinkHeapGrowth 1.98 → 1.04 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 139.37 → 146.32 (heap), blinkHeapGrowth -0.3 → 2.04 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 575.94 → 577.81 (heap), blinkHeapGrowth 6.07 → 5.97 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 578.9 → 574.87 (heap), blinkHeapGrowth 6.03 → 5.97 (heap)
- manyPages/pages/preview (30D): jsHeapGrowth 574.42 → 577.6 (heap), blinkHeapGrowth 5.69 → 5.65 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 269.4 → 267.05 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 262.89 → 269.69 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 255.06 → 268.2 (heap), blinkHeapGrowth 2.54 → 6.73 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 86.2 → 90.95 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 86.15 → 90.69 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 91.02 → 89.5 (heap), blinkHeapGrowth 0.67 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 257.89 → 257.66 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 259.63 → 257.29 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 273.94 → 258.15 (heap), blinkHeapGrowth -1.65 → -1.91 (heap)
- records-10k/records/last@orders (1D): jsHeapGrowth 506.35 → 506.26 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 506.25 → 507.1 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 502.5 → 506.47 (heap), blinkHeapGrowth 35.96 → 36.01 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 174.75 → 176.14 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 175.83 → 175.35 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 175.25 → 175.39 (heap), blinkHeapGrowth -3.75 → 31.51 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 472.94 → 472.85 (heap), blinkHeapGrowth 9.04 → 26.75 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 472.04 → 472.74 (heap), blinkHeapGrowth 28.07 → 26.75 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 473.53 → 473.14 (heap), blinkHeapGrowth 31.3 → 79.26 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 108.17 → 105.92 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 106.52 → 107.42 (heap), blinkHeapGrowth 18.45 → 18.44 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 104.01 → 106.6 (heap), blinkHeapGrowth 18.44 → 18.45 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 115.25 → 113.53 (heap), blinkHeapGrowth -3.57 → -0.01 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 116.59 → 114.86 (heap), blinkHeapGrowth -0.82 → -0.47 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 111.45 → 114.8 (heap), blinkHeapGrowth 4.03 → 0.02 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 152.05 → 155.71 (heap), blinkHeapGrowth 42.77 → 41.28 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 155.81 → 152.02 (heap), blinkHeapGrowth 42.77 → 42.76 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 154.36 → 151.01 (heap), blinkHeapGrowth 42.29 → 42.77 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 121.66 → 121.9 (heap), blinkHeapGrowth 17.59 → 16.63 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 119.79 → 119.42 (heap), blinkHeapGrowth 16.63 → 16.74 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 115.14 → 120.89 (heap), blinkHeapGrowth 16.67 → 16.63 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 158.1 → 158.9 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 159.32 → 158.57 (heap), blinkHeapGrowth 32.35 → 32.3 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 155.14 → 163.22 (heap), blinkHeapGrowth 32.48 → 32.35 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 100.72 → 103.53 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.99 → 100.87 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 100.63 → 100.5 (heap)

Δ = today / build − 1.
