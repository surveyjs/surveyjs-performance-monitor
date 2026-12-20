# survey-library · react · 20.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50562896656

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 341 | 0% | 0% | 🟢 **−12%** |
| complexLogic/answer/first | 240 | +3% | −2% | 🟢 **−40%** |
| complexLogic/answer/type | 274 | +3% | 0% | 🟢 **−32%** |
| complexLogic/load/paint | 1287 | +1% | −1% | 🟢 **−18%** |
| expressions/load/paint | 3748 | +1% | 0% | −5% |
| large/load/paint | 535 | 0% | −1% | −3% |
| manyPages/load/paint | 583 | +1% | −2% | 0% |
| manyPages/pages/locale | 86.6 | −1% | +1% | +2% |
| manyPages/pages/next10 | 209 | +1% | 0% | −4% |
| manyPages/pages/preview | 6826 | 0% | +1% | 🟢 **−23%** |
| records-10k/load/paint | 1529 | −1% | −1% | 🟢 **−17%** |
| records-10k/records/add-row@orders | 224 | −1% | −4% | 🟢 **−20%** |
| records-10k/records/edit-cell@orders | 332 | −1% | −4% | 🟢 **−19%** |
| records-10k/records/filter-set@orders | 528 | 0% | −8% | 🟢 **−13%** |
| records-10k/records/last@orders | 188 | 0% | −8% | 🟢 **−22%** |
| records-10k/records/next@orders | 248 | 0% | −9% | 🟢 **−21%** |
| records-10k/records/sort-header@orders | 295 | +1% | −9% | 🟢 **−24%** |
| records-1k/load/paint | 662 | 0% | −5% | −9% |
| records-1k/records/next@ordersPanel | 90.3 | +1% | +2% | +5% |
| records-plain/records/next@panelsPaged | 45.3 | −1% | −4% | 0% |
| records-plain/records/sort-1@panels30 | 133 | 0% | −1% | −3% |
| records-plain/records/sort-1@panelsPaged | 48.2 | 0% | +3% | +2% |
| records-plain/records/sort-header@orders30 | 117 | +1% | 🟢 **−17%** | 🟢 **−18%** |
| records-plain/records/sort-header@ordersPaged | 52.3 | −1% | −8% | −7% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| manyPages/pages/preview | blinkHeapGrowth | 6.2 | = | 6.26 | 🟢 **79.8** |
| records-10k/records/last@orders | jsHeapGrowth | 504.68 | 505.7 | 514.45 | 🔴 **304.72** |
| records-10k/records/next@orders | blinkHeapGrowth | 0.59 | 0.63 | 1.47 | 🟢 **31.51** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 471.07 | 471.49 | 471.71 | 🔴 **272.04** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −17% | −19%..−15% | −17% | −17% | −19% | −17% | −16% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −12%..−11% | −11% | −12% | −11% | −11% | −12% | 🟢 |
| complexLogic/answer/first | −40% | −44%..−35% | −40% | −38% | −38% | −42% | −42% | 🟢 |
| complexLogic/answer/type | −32% | −34%..−30% | −32% | −33% | −33% | −32% | −30% | 🟢 |
| complexLogic/load/paint | −18% | −19%..−16% | −17% | −18% | −18% | −17% | −19% | 🟢 |
| manyPages/pages/preview | −23% | −24%..−21% | −23% | −22% | −23% | −21% | −22% | 🟢 |
| records-10k/load/paint | −17% | −19%..−15% | −16% | −16% | −18% | −17% | −17% | 🟢 |
| records-10k/records/add-row@orders | −20% | −21%..−18% | −20% | −21% | −20% | −19% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −21%..−16% | −18% | −19% | −17% | −19% | −18% | 🟢 |
| records-10k/records/filter-set@orders | −13% | −17%..−9% | −12% | −15% | −13% | −11% | −15% | 🟢 |
| records-10k/records/last@orders | −22% | −26%..−19% | −23% | −22% | −20% | −24% | −22% | 🟢 |
| records-10k/records/next@orders | −21% | −24%..−18% | −21% | −19% | −22% | −22% | −22% | 🟢 |
| records-10k/records/sort-header@orders | −24% | −29%..−18% | −19% | −27% | −25% | −23% | −24% | 🟢 |
| records-plain/records/sort-header@orders30 | −18% | −19%..−17% | −18% | −18% | −18% | −19% | −19% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 338.81 → 339.06 (heap), blinkHeapGrowth -2.4 → -2.35 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 337.83 → 338.21 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 406.01 → 340.61 (heap), blinkHeapGrowth -2.19 → -2.34 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 287.06 → 287.15 (heap), blinkHeapGrowth -16.18 → -16.65 (heap)
- complexLogic/answer/type (7D): layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 283.68 → 287.82 (heap), blinkHeapGrowth -16.29 → -16.18 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 306.92 → 287.62 (heap), blinkHeapGrowth -25.21 → -15.95 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 42.23 → 42.19 (heap), blinkHeapGrowth 2.46 → 2.47 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 41.11 → 42.22 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 42.33 → 42.31 (heap)
- manyPages/pages/next10 (1D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 126.31 → 127.19 (heap), blinkHeapGrowth -0.05 → -0.06 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 125.67 → 126.24 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 129.61 → 129.56 (heap), blinkHeapGrowth -0.05 → -0.06 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 578.54 → 578.75 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 577.53 → 577.71 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 580.23 → 578.25 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 262.85 → 259.29 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 260.07 → 261.93 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 252 → 263.71 (heap), blinkHeapGrowth 2.41 → 6.73 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 89.41 → 90.44 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 89.51 → 90.09 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 85.97 → 91.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 259.48 → 254.99 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 268.4 → 258.93 (heap), blinkHeapGrowth -1.64 → -1.65 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 271.6 → 257.66 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 39.91 → 35.76 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 173.32 → 175.87 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 176.71 → 173.18 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 168.7 → 177.06 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 22.95 → 22.62 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 23.01 → 21.6 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 28.28 → 22.76 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 128.67 → 129.22 (heap), blinkHeapGrowth 38.34 → 43.82 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 132.48 → 127.5 (heap), blinkHeapGrowth 42.7 → 41.54 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 127.31 → 129.13 (heap), blinkHeapGrowth 36.3 → 38.36 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 115.51 → 113.51 (heap), blinkHeapGrowth 13.88 → 13.87 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 114.69 → 113.25 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 108.04 → 113.41 (heap), blinkHeapGrowth -0.84 → -0.58 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 157.04 → 156.53 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 156.98 → 155.95 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 154.78 → 156.53 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 118.7 → 118.27 (heap), blinkHeapGrowth 17.66 → 17.7 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 117.84 → 120.08 (heap), blinkHeapGrowth 17.54 → 8.58 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 109.52 → 118.54 (heap), blinkHeapGrowth 17.52 → 8.71 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 138.07 → 138.3 (heap), blinkHeapGrowth 27.11 → 27.07 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 160.69 → 138.22 (heap), blinkHeapGrowth 32.48 → 27.07 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 147.1 → 138.06 (heap), blinkHeapGrowth 32.38 → 27.07 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 108.68 → 106.41 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.06 → 109.19 (heap), blinkHeapGrowth -2.54 → -1.98 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 97.65 → 108.99 (heap), blinkHeapGrowth -4.77 → -7 (heap)

Δ = today / build − 1.
