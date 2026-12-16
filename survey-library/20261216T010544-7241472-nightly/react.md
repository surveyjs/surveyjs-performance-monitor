# survey-library · react · 16.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49689527381

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 491 | 0% | 0% | 🟢 **−12%** |
| complexLogic/answer/first | 224 | 0% | 🟢 **−11%** | 🟢 **−40%** |
| complexLogic/answer/type | 377 | −1% | 🟢 **−14%** | 🟢 **−26%** |
| complexLogic/load/paint | 1292 | −1% | 🟢 **−12%** | 🟢 **−17%** |
| expressions/load/paint | 5958 | 0% | 0% | −3% |
| large/load/paint | 661 | 0% | +1% | 🟢 **−11%** |
| manyPages/load/paint | 449 | −1% | +1% | 0% |
| manyPages/pages/locale | 69.9 | +2% | 0% | −2% |
| manyPages/pages/next10 | 196 | 0% | 0% | −2% |
| manyPages/pages/preview | 4617 | 0% | 0% | 🟢 **−24%** |
| records-10k/load/paint | 1100 | −1% | 0% | 🟢 **−38%** |
| records-10k/records/add-row@orders | 355 | 0% | +4% | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 261 | 0% | −1% | 🟢 **−18%** |
| records-10k/records/filter-set@orders | 566 | +1% | 0% | −8% |
| records-10k/records/last@orders | 197 | 0% | +2% | 🟢 **−16%** |
| records-10k/records/next@orders | 301 | +1% | 0% | 🟢 **−17%** |
| records-10k/records/sort-header@orders | 377 | −1% | 0% | 🟢 **−19%** |
| records-1k/load/paint | 709 | 0% | +1% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 50.7 | −1% | −4% | +1% |
| records-plain/records/next@panelsPaged | 46.1 | −3% | 0% | +5% |
| records-plain/records/sort-1@panels30 | 100 | +4% | +2% | 0% |
| records-plain/records/sort-1@panelsPaged | 52.8 | −1% | −1% | +6% |
| records-plain/records/sort-header@orders30 | 122 | 0% | +1% | −2% |
| records-plain/records/sort-header@ordersPaged | 45.3 | +1% | 0% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/add-row@orders | blinkHeapGrowth | 36.27 | 37.28 | 3.76 | 🔴 **3.48** |
| records-10k/records/last@orders | jsHeapGrowth | 512.85 | 514.33 | 512.85 | 🔴 **292.15** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 472.92 | 471.91 | 470.2 | 🔴 **263.89** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −11% | −15%..−9% | −14% | −10% | −11% | −13% | −12% | 🟢 |
| complexLogic/answer/type | −14% | −17%..−13% | −14% | −16% | −15% | −16% | −14% | 🟢 |
| complexLogic/load/paint | −12% | −14%..−11% | −13% | −13% | −12% | −12% | −13% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−9% | −9% | −13% | −11% | −12% | −12% | 🟢 |
| complexLogic/answer/first | −40% | −42%..−37% | −41% | −40% | −38% | −39% | −40% | 🟢 |
| complexLogic/answer/type | −26% | −28%..−23% | −26% | −25% | −26% | −24% | −27% | 🟢 |
| complexLogic/load/paint | −17% | −18%..−16% | −18% | −17% | −17% | −16% | −16% | 🟢 |
| large/load/paint | −11% | −19%..−2% | −10% | −12% | −5% | −12% | −16% | 🟢 |
| manyPages/pages/preview | −24% | −26%..−24% | −24% | −25% | −25% | −26% | −24% | 🟢 |
| records-10k/load/paint | −38% | −39%..−37% | −38% | −38% | −38% | −38% | −38% | 🟢 |
| records-10k/records/add-row@orders | −17% | −19%..−14% | −18% | −18% | −15% | −17% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −18% | −26%..−10% | −21% | −19% | −12% | −17% | −22% | 🟢 |
| records-10k/records/last@orders | −16% | −19%..−13% | −16% | −14% | −16% | −17% | −16% | 🟢 |
| records-10k/records/next@orders | −17% | −20%..−13% | −18% | −15% | −14% | −18% | −18% | 🟢 |
| records-10k/records/sort-header@orders | −19% | −23%..−14% | −16% | −22% | −19% | −18% | −19% | 🟢 |
| records-1k/load/paint | −10% | −11%..−8% | −9% | −10% | −9% | −11% | −9% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (1D): layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 334.45 → 334.22 (heap)
- complexLogic/answer/first (7D): layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 321.63 → 336.16 (heap), blinkHeapGrowth -2.19 → -2.16 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 389.87 → 336.15 (heap), blinkHeapGrowth -1.97 → -2.16 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 281.54 → 282.38 (heap)
- complexLogic/answer/type (7D): layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 269.05 → 282.62 (heap), blinkHeapGrowth -2.35 → -2.29 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 6 → 1 (render), recalcStyleCount 7 → 1 (render), jsHeapGrowth 290.11 → 280.77 (heap), blinkHeapGrowth -2.21 → -2.35 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 41.69 → 41.68 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 40.94 → 41.69 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 39.15 → 41.54 (heap), blinkHeapGrowth 2.67 → 2.47 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 113.14 → 114.47 (heap), blinkHeapGrowth 0.11 → 0.1 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 124.24 → 117.41 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 118.83 → 114.84 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 574.93 → 573.06 (heap), blinkHeapGrowth 6.07 → 6.63 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 575.76 → 576.83 (heap), blinkHeapGrowth 5.68 → 5.65 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 549.29 → 573.98 (heap), blinkHeapGrowth 6.89 → 5.75 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 258.26 → 259.74 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 261.34 → 260.23 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 269.58 → 258.03 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 87.87 → 86.89 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 90.94 → 87.1 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 90.09 → 89.96 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 269.74 → 270.52 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 267.96 → 269.78 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 261.64 → 269.21 (heap), blinkHeapGrowth -1.5 → -1.64 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 39.91 → 35.76 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 178.66 → 178.54 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 175.42 → 178.06 (heap), blinkHeapGrowth 53.27 → 31.57 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 160.47 → 178.48 (heap), blinkHeapGrowth 27.5 → 53.74 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 27.5 → 23.45 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 110.66 → 109.94 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 109.86 → 110.06 (heap), blinkHeapGrowth 18.43 → 18.44 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 104.28 → 110.47 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 114.45 → 114.67 (heap), blinkHeapGrowth -0.66 → -0.58 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 114.2 → 114.73 (heap), blinkHeapGrowth 3.95 → 4.06 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 109.14 → 114.66 (heap), blinkHeapGrowth 13.86 → 13.87 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 128.48 → 130.18 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 126.43 → 129.9 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 117.86 → 117.56 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 117.12 → 118.21 (heap), blinkHeapGrowth 17.71 → 17.92 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 109.47 → 117.2 (heap), blinkHeapGrowth 17.69 → 17.81 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 138.85 → 139.24 (heap), blinkHeapGrowth 27.21 → 27.17 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 135.81 → 138.08 (heap), blinkHeapGrowth 27.17 → 27.21 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 122.2 → 136.2 (heap), blinkHeapGrowth 27.06 → 27.17 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 103.67 → 105.79 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.76 → 104.72 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 95.46 → 106.1 (heap), blinkHeapGrowth 8.36 → 9.39 (heap)

Δ = today / build − 1.
