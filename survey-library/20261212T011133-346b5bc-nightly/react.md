# survey-library · react · 12.12.2026 01:11 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48911106080

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 343 | −1% | 0% | 🟢 **−10%** |
| complexLogic/answer/first | 189 | 🟢 **−12%** | 🟢 **−11%** | 🟢 **−38%** |
| complexLogic/answer/type | 432 | 🟢 **−14%** | 🟢 **−13%** | 🟢 **−24%** |
| complexLogic/load/paint | 1302 | 🟢 **−13%** | 🟢 **−11%** | 🟢 **−16%** |
| expressions/load/paint | 3725 | 0% | 0% | −2% |
| large/load/paint | 826 | −1% | 0% | 🟢 **−11%** |
| manyPages/load/paint | 843 | +3% | +1% | −2% |
| manyPages/pages/locale | 58.2 | 0% | −2% | +1% |
| manyPages/pages/next10 | 341 | 0% | −2% | −5% |
| manyPages/pages/preview | 4537 | 0% | 0% | 🟢 **−24%** |
| records-10k/load/paint | 2014 | 0% | 🟢 **−10%** | 🟢 **−35%** |
| records-10k/records/add-row@orders | 447 | −2% | 🟢 **−14%** | 🟢 **−15%** |
| records-10k/records/edit-cell@orders | 244 | 0% | 🟢 **−15%** | 🟢 **−17%** |
| records-10k/records/filter-set@orders | 657 | +1% | −8% | −6% |
| records-10k/records/last@orders | 203 | +4% | 🟢 **−19%** | 🟢 **−16%** |
| records-10k/records/next@orders | 193 | 0% | 🟢 **−19%** | 🟢 **−18%** |
| records-10k/records/sort-header@orders | 283 | +2% | 🟢 **−18%** | 🟢 **−18%** |
| records-1k/load/paint | 694 | 0% | −2% | −8% |
| records-1k/records/next@ordersPanel | 52.6 | +1% | +3% | +3% |
| records-plain/records/next@panelsPaged | 77.8 | −1% | −1% | −1% |
| records-plain/records/sort-1@panels30 | 137 | +1% | −2% | +1% |
| records-plain/records/sort-1@panelsPaged | 64.2 | +3% | +1% | +3% |
| records-plain/records/sort-header@orders30 | 84.7 | −2% | 0% | −2% |
| records-plain/records/sort-header@ordersPaged | 46 | +2% | +1% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 512.05 | 516.37 | 513.77 | 🔴 **289.53** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 470.85 | 470.08 | 471.21 | 🔴 **262.31** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −12% | −16%..−8% | −9% | −12% | −13% | −14% | −12% | 🟢 |
| complexLogic/answer/type | −14% | −15%..−13% | −14% | −15% | −13% | −13% | −14% | 🟢 |
| complexLogic/load/paint | −13% | −15%..−10% | −14% | −11% | −13% | −12% | −13% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −11% | −15%..−9% | −13% | −12% | −13% | −11% | −9% | 🟢 |
| complexLogic/answer/type | −13% | −15%..−10% | −12% | −11% | −12% | −14% | −12% | 🟢 |
| complexLogic/load/paint | −11% | −14%..−9% | −12% | −10% | −11% | −12% | −13% | 🟢 |
| records-10k/load/paint | −10% | −10%..−9% | −10% | −9% | −10% | −10% | −10% | 🟢 |
| records-10k/records/add-row@orders | −14% | −19%..−8% | −14% | −15% | −14% | −9% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −15% | −19%..−12% | −14% | −13% | −16% | −17% | −17% | 🟢 |
| records-10k/records/last@orders | −19% | −24%..−12% | −19% | −14% | −20% | −21% | −16% | 🟢 |
| records-10k/records/next@orders | −19% | −22%..−13% | −18% | −15% | −16% | −20% | −18% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −22%..−14% | −19% | −19% | −15% | −17% | −19% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −13%..−8% | −9% | −10% | −12% | −10% | −10% | 🟢 |
| complexLogic/answer/first | −38% | −41%..−37% | −40% | −38% | −38% | −39% | −39% | 🟢 |
| complexLogic/answer/type | −24% | −27%..−22% | −23% | −26% | −24% | −24% | −25% | 🟢 |
| complexLogic/load/paint | −16% | −19%..−14% | −17% | −15% | −18% | −18% | −16% | 🟢 |
| large/load/paint | −11% | −15%..−9% | −10% | −11% | −12% | −12% | −14% | 🟢 |
| manyPages/pages/preview | −24% | −27%..−23% | −26% | −24% | −25% | −24% | −24% | 🟢 |
| records-10k/load/paint | −35% | −35%..−34% | −34% | −35% | −35% | −35% | −35% | 🟢 |
| records-10k/records/add-row@orders | −15% | −16%..−14% | −14% | −16% | −15% | −15% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −20%..−14% | −16% | −20% | −16% | −16% | −16% | 🟢 |
| records-10k/records/last@orders | −16% | −19%..−12% | −17% | −16% | −15% | −13% | −17% | 🟢 |
| records-10k/records/next@orders | −18% | −25%..−10% | −16% | −16% | −19% | −16% | −24% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −21%..−14% | −17% | −17% | −16% | −19% | −20% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (1D): layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 324.18 → 334.47 (heap), blinkHeapGrowth -2.28 → -7.39 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 311.76 → 335.46 (heap), blinkHeapGrowth -2.28 → -9.15 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 388.84 → 335.81 (heap), blinkHeapGrowth -2.03 → -9.16 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 266.61 → 281.23 (heap)
- complexLogic/answer/type (7D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 255.09 → 285.5 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 6 → 2 (render), recalcStyleCount 7 → 2 (render), jsHeapGrowth 290.5 → 282.57 (heap), blinkHeapGrowth -2.21 → -2.29 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 41.27 → 41.09 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 41.27 → 40.85 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 38.52 → 41.23 (heap), blinkHeapGrowth 2.67 → 2.32 (heap)
- manyPages/pages/next10 (1D): layoutCount 15 → 16 (render), recalcStyleCount 15 → 16 (render), jsHeapGrowth 139.68 → 140.17 (heap), blinkHeapGrowth -3.62 → 2.56 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 139.31 → 140.05 (heap), blinkHeapGrowth 3.43 → 0.92 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 15 (render), recalcStyleCount 26 → 15 (render), jsHeapGrowth 144.48 → 140.13 (heap), blinkHeapGrowth 24.16 → 3.63 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 577.44 → 572.74 (heap), blinkHeapGrowth 5.06 → 5.27 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 576.27 → 575.26 (heap), blinkHeapGrowth 5.21 → 5.42 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 550.13 → 574.45 (heap), blinkHeapGrowth 6.53 → 6.03 (heap)
- records-10k/load/paint (1D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 261.11 → 260.53 (heap), blinkHeapGrowth 3.59 → 3.82 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 259.64 → 261.62 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 267.67 → 259.99 (heap), blinkHeapGrowth 7.77 → 3.82 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 81.91 → 82.11 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 89.51 → 79.94 (heap), blinkHeapGrowth 0.67 → 0.74 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 94.96 → 81.15 (heap), blinkHeapGrowth 0.67 → 0.74 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 271.94 → 269.2 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 260.62 → 268.42 (heap), blinkHeapGrowth -1.51 → -1.65 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 40.28 → 35.76 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 39.91 → 36.12 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 176.7 → 178 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 181.3 → 177.9 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 160.91 → 177.2 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 26.71 → 26.64 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 26.49 → 26.91 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 26.66 → 26.45 (heap)
- records-1k/load/paint (1D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 110.07 → 109.1 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 109.37 → 110.05 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 104.09 → 110.08 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 113.76 → 117.01 (heap), blinkHeapGrowth 12.74 → 12.75 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 114.48 → 113.58 (heap), blinkHeapGrowth 12.86 → 12.75 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 108.96 → 113.25 (heap), blinkHeapGrowth 12.74 → 12.75 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 154.74 → 157.13 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 154.46 → 156.46 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 159.88 → 157.89 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 117.55 → 117.02 (heap), blinkHeapGrowth 16.85 → 16.86 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 117.22 → 116.79 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 110.52 → 117.87 (heap), blinkHeapGrowth 16.89 → 16.85 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 137.64 → 139.4 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 137.96 → 136.32 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 122.28 → 140.33 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 105.22 → 105.59 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 103.64 → 105.82 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 92.91 → 105.9 (heap), blinkHeapGrowth 8.36 → 9.39 (heap)

Δ = today / build − 1.
