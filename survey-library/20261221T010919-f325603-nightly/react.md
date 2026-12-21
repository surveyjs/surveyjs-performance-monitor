# survey-library · react · 21.12.2026 01:09 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50705517437

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 482 | 0% | 0% | 🟢 **−13%** |
| complexLogic/answer/first | 148 | −1% | −3% | 🟢 **−40%** |
| complexLogic/answer/type | 295 | −4% | −2% | 🟢 **−32%** |
| complexLogic/load/paint | 1350 | +1% | +1% | 🟢 **−15%** |
| expressions/load/paint | 4668 | 0% | −1% | −4% |
| large/load/paint | 754 | 0% | 0% | −4% |
| manyPages/load/paint | 463 | 0% | −1% | 0% |
| manyPages/pages/locale | 99.7 | +3% | +1% | +1% |
| manyPages/pages/next10 | 195 | 0% | +1% | 0% |
| manyPages/pages/preview | 4201 | 0% | −2% | −1% |
| records-10k/load/paint | 1790 | 0% | −2% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 233 | 0% | −6% | 🟢 **−21%** |
| records-10k/records/edit-cell@orders | 393 | 0% | −4% | 🟢 **−21%** |
| records-10k/records/filter-set@orders | 691 | +1% | −7% | 🟢 **−13%** |
| records-10k/records/last@orders | 241 | −2% | −6% | 🟢 **−21%** |
| records-10k/records/next@orders | 250 | +2% | −7% | 🟢 **−22%** |
| records-10k/records/sort-header@orders | 257 | +2% | −6% | 🟢 **−25%** |
| records-1k/load/paint | 730 | +1% | −4% | 🟢 **−9%** |
| records-1k/records/next@ordersPanel | 80.7 | −3% | −1% | −2% |
| records-plain/records/next@panelsPaged | 46.8 | 0% | −1% | +1% |
| records-plain/records/sort-1@panels30 | 180 | −3% | +2% | −1% |
| records-plain/records/sort-1@panelsPaged | 81.3 | 0% | 0% | +4% |
| records-plain/records/sort-header@orders30 | 139 | +1% | 🟢 **−15%** | 🟢 **−15%** |
| records-plain/records/sort-header@ordersPaged | 50.1 | −1% | −6% | −7% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 506.43 | 505.99 | 512.69 | 🔴 **302.62** |
|  | blinkHeapGrowth | 5.93 | 2.2 | = | 🟢 **102.32** |
| records-10k/records/next@orders | blinkHeapGrowth | 0.59 | = | 🟢 **31.51** | 31.51 |
| records-10k/records/sort-header@orders | jsHeapGrowth | 470.9 | 471.07 | 471.84 | 🔴 **272.54** |
| records-1k/records/next@ordersPanel | blinkHeapGrowth | 20.83 | = | 20.86 | 🟢 **41.03** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −15% | −17%..−12% | −16% | −14% | −17% | −15% | −14% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −13%..−12% | −13% | −13% | −13% | −13% | −12% | 🟢 |
| complexLogic/answer/first | −40% | −41%..−39% | −40% | −41% | −40% | −40% | −40% | 🟢 |
| complexLogic/answer/type | −32% | −39%..−25% | −27% | −33% | −37% | −30% | −33% | 🟢 |
| complexLogic/load/paint | −15% | −19%..−11% | −16% | −16% | −14% | −17% | −12% | 🟢 |
| records-10k/load/paint | −16% | −17%..−15% | −15% | −15% | −17% | −15% | −17% | 🟢 |
| records-10k/records/add-row@orders | −21% | −25%..−15% | −20% | −23% | −19% | −17% | −21% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −27%..−13% | −21% | −18% | −21% | −16% | −25% | 🟢 |
| records-10k/records/filter-set@orders | −13% | −15%..−11% | −14% | −13% | −13% | −14% | −12% | 🟢 |
| records-10k/records/last@orders | −21% | −24%..−19% | −23% | −20% | −22% | −20% | −22% | 🟢 |
| records-10k/records/next@orders | −22% | −26%..−19% | −23% | −19% | −24% | −22% | −23% | 🟢 |
| records-10k/records/sort-header@orders | −25% | −26%..−24% | −24% | −25% | −25% | −25% | −25% | 🟢 |
| records-1k/load/paint | −9% | −15%..−5% | −12% | −8% | −13% | −9% | −8% | 🟢 |
| records-plain/records/sort-header@orders30 | −15% | −17%..−14% | −16% | −15% | −17% | −16% | −15% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 339.83 → 338.87 (heap), blinkHeapGrowth -9.6 → -29.11 (heap)
- complexLogic/answer/first (7D): layoutCount 0 → 1 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 336.79 → 338.15 (heap), blinkHeapGrowth -9.46 → 0.65 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 403.94 → 340.5 (heap), blinkHeapGrowth -37.3 → -28.06 (heap)
- complexLogic/answer/type (1D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 285.69 → 283.81 (heap), blinkHeapGrowth -16.05 → -16.12 (heap)
- complexLogic/answer/type (7D): layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 280.6 → 284.72 (heap), blinkHeapGrowth -16.56 → -16.59 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 314.63 → 284.22 (heap), blinkHeapGrowth -2.35 → -16.29 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 41.6 → 41.43 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 40.73 → 41.3 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 42.08 → 41.6 (heap), blinkHeapGrowth 2.58 → 2.54 (heap)
- manyPages/pages/next10 (1D): layoutCount 16 → 17 (render), recalcStyleCount 16 → 17 (render), jsHeapGrowth 116.84 → 113.97 (heap), blinkHeapGrowth 0.1 → 0.11 (heap)
- manyPages/pages/next10 (7D): layoutCount 16 → 17 (render), recalcStyleCount 16 → 17 (render), jsHeapGrowth 114.5 → 115.07 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 118.3 → 115.33 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 578.76 → 576.71 (heap), blinkHeapGrowth 5.71 → 5.65 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 577.08 → 578.92 (heap), blinkHeapGrowth 6.26 → 5.92 (heap)
- manyPages/pages/preview (30D): jsHeapGrowth 577.72 → 578.43 (heap), blinkHeapGrowth 6.33 → 6.14 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 264.85 → 265.1 (heap), blinkHeapGrowth 6.73 → 6.72 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 259.71 → 263.12 (heap), blinkHeapGrowth 6.36 → 6.73 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 252.3 → 261.85 (heap), blinkHeapGrowth 2.41 → 6.73 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 91.38 → 90.36 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 89.35 → 91.76 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 89.88 → 91.09 (heap), blinkHeapGrowth -30.51 → 0.67 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 258.94 → 255.38 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 268.12 → 258.37 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 271.09 → 257.35 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 173.69 → 172.84 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 176.34 → 174.96 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 168.92 → 172.93 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 24.71 → 26.12 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 71.37 → 26.51 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 26.61 → 24.8 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 118.91 → 118.08 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 121.66 → 117.82 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 125.66 → 117.39 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 113.55 → 115.16 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 113.49 → 114.22 (heap), blinkHeapGrowth 13.87 → 13.88 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 107.37 → 113.73 (heap), blinkHeapGrowth 1.74 → 13.88 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 155.34 → 151.91 (heap), blinkHeapGrowth 42.44 → 42.13 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 155.27 → 155.28 (heap), blinkHeapGrowth 42.33 → 42.45 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 151.44 → 150.46 (heap), blinkHeapGrowth 35.95 → 37.81 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 118.87 → 116.38 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 117.66 → 118.42 (heap), blinkHeapGrowth 16.85 → 16.86 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 108.57 → 118.41 (heap), blinkHeapGrowth 16.85 → 16.86 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 152.99 → 157.1 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 157.77 → 152.95 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 148 → 152.51 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 109.61 → 109.85 (heap), blinkHeapGrowth -0.62 → -3.54 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.71 → 109.2 (heap), blinkHeapGrowth -0.8 → -0.62 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 99.52 → 109.93 (heap), blinkHeapGrowth -4.77 → -2.43 (heap)

Δ = today / build − 1.
