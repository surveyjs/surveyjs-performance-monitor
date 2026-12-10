# survey-library · react · 10.12.2026 01:12 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48446444618

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 346 | 0% | +1% | 🟢 **−11%** |
| complexLogic/answer/first | 208 | 0% | 0% | 🟢 **−32%** |
| complexLogic/answer/type | 518 | +1% | +2% | 🟢 **−14%** |
| complexLogic/load/paint | 1495 | 0% | −1% | −5% |
| expressions/load/paint | 5930 | 0% | 0% | −1% |
| large/load/paint | 526 | 0% | 0% | 🟢 **−11%** |
| manyPages/load/paint | 474 | −1% | 0% | −2% |
| manyPages/pages/locale | 66.1 | −2% | +2% | +1% |
| manyPages/pages/next10 | 296 | +1% | −2% | −2% |
| manyPages/pages/preview | 4563 | 0% | −1% | 🟢 **−24%** |
| records-10k/load/paint | 2000 | 0% | 🟢 **−18%** | 🟢 **−35%** |
| records-10k/records/add-row@orders | 237 | −1% | 🟢 **−13%** | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 247 | +1% | 🟢 **−15%** | 🟢 **−19%** |
| records-10k/records/filter-set@orders | 732 | −1% | 🟢 **−10%** | −7% |
| records-10k/records/last@orders | 355 | 0% | 🟢 **−20%** | 🟢 **−17%** |
| records-10k/records/next@orders | 352 | −1% | 🟢 **−18%** | 🟢 **−18%** |
| records-10k/records/sort-header@orders | 342 | 0% | 🟢 **−19%** | 🟢 **−19%** |
| records-1k/load/paint | 904 | 0% | −5% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 86.6 | +2% | −2% | +7% |
| records-plain/records/next@panelsPaged | 45.9 | +2% | +1% | +4% |
| records-plain/records/sort-1@panels30 | 99.8 | −1% | −2% | +1% |
| records-plain/records/sort-1@panelsPaged | 50.5 | −1% | 0% | +4% |
| records-plain/records/sort-header@orders30 | 154 | +1% | 0% | −1% |
| records-plain/records/sort-header@ordersPaged | 60.7 | −1% | 0% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 509.7 | 510.25 | 506.08 | 🔴 **288.06** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 471.17 | 471.48 | 473.47 | 🔴 **260.8** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −18% | −18%..−18% | −18% | −18% | −18% | −18% | −18% | 🟢 |
| records-10k/records/add-row@orders | −13% | −14%..−12% | −12% | −13% | −13% | −12% | −14% | 🟢 |
| records-10k/records/edit-cell@orders | −15% | −17%..−12% | −16% | −14% | −13% | −15% | −14% | 🟢 |
| records-10k/records/filter-set@orders | −10% | −11%..−9% | −10% | −9% | −10% | −10% | −10% | 🟢 |
| records-10k/records/last@orders | −20% | −23%..−17% | −22% | −20% | −18% | −20% | −21% | 🟢 |
| records-10k/records/next@orders | −18% | −21%..−17% | −20% | −18% | −18% | −20% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −19% | −22%..−17% | −20% | −18% | −18% | −18% | −21% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −15%..−6% | −10% | −7% | −9% | −13% | −12% | 🟢 |
| complexLogic/answer/first | −32% | −34%..−30% | −32% | −31% | −33% | −32% | −32% | 🟢 |
| complexLogic/answer/type | −14% | −17%..−10% | −14% | −11% | −15% | −13% | −15% | 🟢 |
| large/load/paint | −11% | −14%..−6% | −7% | −11% | −12% | −11% | −11% | 🟢 |
| manyPages/pages/preview | −24% | −26%..−22% | −24% | −25% | −26% | −24% | −24% | 🟢 |
| records-10k/load/paint | −35% | −36%..−35% | −35% | −35% | −35% | −36% | −35% | 🟢 |
| records-10k/records/add-row@orders | −17% | −22%..−14% | −20% | −17% | −19% | −17% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −21%..−16% | −17% | −20% | −18% | −20% | −18% | 🟢 |
| records-10k/records/last@orders | −17% | −19%..−14% | −18% | −16% | −15% | −17% | −18% | 🟢 |
| records-10k/records/next@orders | −18% | −20%..−13% | −16% | −18% | −18% | −15% | −15% | 🟢 |
| records-10k/records/sort-header@orders | −19% | −22%..−14% | −18% | −17% | −19% | −16% | −21% | 🟢 |
| records-1k/load/paint | −10% | −10%..−9% | −10% | −10% | −10% | −9% | −10% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 324.22 → 328.22 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 364.07 → 326.47 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 3 → 2 (render), jsHeapGrowth 379.85 → 326.21 (heap), blinkHeapGrowth -2.09 → -2.28 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 268.61 → 267.2 (heap), blinkHeapGrowth -2.35 → -2.29 (heap)
- complexLogic/answer/type (7D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 280.44 → 263.65 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 5 → 1 (render), recalcStyleCount 6 → 1 (render), jsHeapGrowth 292.88 → 265.41 (heap), blinkHeapGrowth -2.15 → -2.29 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 40.72 → 41.51 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 41.1 → 40.71 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 38.51 → 40.9 (heap), blinkHeapGrowth 2.67 → 2.47 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 138.7 → 139.44 (heap), blinkHeapGrowth 2.04 → -24.51 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 139.63 → 139.69 (heap), blinkHeapGrowth -30.82 → -32.91 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 143.65 → 139.79 (heap), blinkHeapGrowth -28.86 → -35.64 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 576.79 → 579.98 (heap), blinkHeapGrowth 5.65 → 5.59 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 573.46 → 575.74 (heap), blinkHeapGrowth 5.04 → 5.17 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 550.73 → 579.43 (heap), blinkHeapGrowth 6.5 → 5.86 (heap)
- records-10k/load/paint (7D): expressionRuns 80912 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 262.49 → 256.97 (heap), blinkHeapGrowth 6.48 → 6.73 (heap)
- records-10k/records/add-row@orders (7D): expressionRuns 20529 → 20129 (work), jsHeapGrowth 257.3 → 256.14 (heap), blinkHeapGrowth 2.54 → 2.64 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 258.89 → 258.68 (heap), blinkHeapGrowth 2.61 → 6.73 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 81.16 → 84.77 (heap)
- records-10k/records/edit-cell@orders (7D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 89.29 → 83.63 (heap), blinkHeapGrowth 0.67 → 0.74 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 92.78 → 82.13 (heap), blinkHeapGrowth 0.67 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 268.85 → 268.3 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 269.24 → 268.23 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 257.84 → 268.04 (heap), blinkHeapGrowth -1.51 → -1.65 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 35.96 → 36.01 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 36.1 → 36.01 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 176.41 → 175.19 (heap), blinkHeapGrowth 31.63 → 31.57 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 175 → 176.65 (heap), blinkHeapGrowth 27.36 → 31.7 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 162.77 → 177.89 (heap), blinkHeapGrowth 27.56 → 31.63 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 23.26 → 22.94 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 28.4 → 23.99 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 28.68 → 23.26 (heap)
- records-1k/load/paint (7D): expressionRuns 8912 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 132.53 → 132.16 (heap), blinkHeapGrowth 42.36 → 42.32 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 132.63 → 132.23 (heap), blinkHeapGrowth 43.9 → 38.52 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 120.56 → 131.81 (heap), blinkHeapGrowth 25.91 → 38.46 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 114.54 → 114.56 (heap), blinkHeapGrowth 4.02 → 0.16 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 110.43 → 114.39 (heap), blinkHeapGrowth 4.19 → 0.2 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 106.23 → 111.53 (heap), blinkHeapGrowth -2.69 → 4.11 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 128.27 → 126.25 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 123.43 → 126.91 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 128.51 → 128.17 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 118.38 → 117.79 (heap), blinkHeapGrowth 17.51 → 17.69 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 113.86 → 117.04 (heap), blinkHeapGrowth 17.66 → 17.62 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 110.35 → 116.62 (heap), blinkHeapGrowth 17.54 → 17.63 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 156.36 → 157.22 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 154.25 → 156.58 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 139.55 → 157.44 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 105.37 → 102.83 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 99.07 → 104.42 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 92.82 → 105.44 (heap), blinkHeapGrowth -8.87 → 8.54 (heap)

Δ = today / build − 1.
