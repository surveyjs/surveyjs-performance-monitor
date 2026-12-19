# survey-library · react · 19.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50422776518

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 354 | 0% | 0% | 🟢 **−9%** |
| complexLogic/answer/first | 155 | 0% | −1% | 🟢 **−39%** |
| complexLogic/answer/type | 395 | +1% | +2% | 🟢 **−27%** |
| complexLogic/load/paint | 2428 | +1% | 0% | 🟢 **−14%** |
| expressions/load/paint | 3917 | 0% | −2% | −5% |
| large/load/paint | 536 | −1% | −1% | −3% |
| manyPages/load/paint | 440 | −1% | 0% | +4% |
| manyPages/pages/locale | 66.4 | +2% | +5% | +4% |
| manyPages/pages/next10 | 322 | +2% | +1% | 0% |
| manyPages/pages/preview | 4847 | −2% | +3% | 🟢 **−23%** |
| records-10k/load/paint | 1158 | −2% | −1% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 260 | −3% | −7% | 🟢 **−20%** |
| records-10k/records/edit-cell@orders | 388 | −5% | −5% | 🟢 **−22%** |
| records-10k/records/filter-set@orders | 706 | −6% | −7% | 🟢 **−12%** |
| records-10k/records/last@orders | 182 | −7% | −8% | 🟢 **−22%** |
| records-10k/records/next@orders | 173 | −11% | −7% | 🟢 **−25%** |
| records-10k/records/sort-header@orders | 189 | −8% | −5% | 🟢 **−21%** |
| records-1k/load/paint | 1100 | −5% | −4% | −8% |
| records-1k/records/next@ordersPanel | 92.6 | −1% | 0% | +9% |
| records-plain/records/next@panelsPaged | 48.2 | 0% | +1% | +3% |
| records-plain/records/sort-1@panels30 | 110 | 0% | 0% | 0% |
| records-plain/records/sort-1@panelsPaged | 87.7 | −1% | −1% | +6% |
| records-plain/records/sort-header@orders30 | 80.4 | 🟢 **−12%** | −12% | 🟢 **−16%** |
| records-plain/records/sort-header@ordersPaged | 41.6 | −6% | −6% | −6% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | blinkHeapGrowth | 0.67 | = | = | 🔴 **-30.35** |
| records-10k/records/last@orders | jsHeapGrowth | 504.44 | 508.52 | 512 | 🔴 **297.07** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 471.85 | 468.29 | 470.92 | 🔴 **267.32** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/records/next@orders | −11% | −20%..−4% | −18% | −10% | −13% | −11% | −9% | 🔴 |
| records-plain/records/sort-header@orders30 | −12% | −18%..−9% | −11% | −15% | −14% | −13% | −16% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −12% | −25%..0% | −13% | −22% | −5% | −11% | −14% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −9% | −10%..−9% | −9% | −10% | −9% | −10% | −10% | 🟢 |
| complexLogic/answer/first | −39% | −43%..−38% | −41% | −38% | −41% | −41% | −40% | 🟢 |
| complexLogic/answer/type | −27% | −28%..−25% | −26% | −26% | −27% | −26% | −25% | 🟢 |
| complexLogic/load/paint | −14% | −15%..−13% | −14% | −14% | −14% | −15% | −14% | 🟢 |
| manyPages/pages/preview | −23% | −29%..−17% | −20% | −21% | −21% | −26% | −27% | 🟢 |
| records-10k/load/paint | −16% | −19%..−11% | −17% | −12% | −16% | −15% | −16% | 🟢 |
| records-10k/records/add-row@orders | −20% | −24%..−15% | −22% | −19% | −17% | −20% | −18% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −24%..−17% | −22% | −23% | −20% | −19% | −20% | 🟢 |
| records-10k/records/filter-set@orders | −12% | −15%..−8% | −12% | −14% | −10% | −11% | −11% | 🟢 |
| records-10k/records/last@orders | −22% | −25%..−20% | −24% | −23% | −21% | −22% | −23% | 🟢 |
| records-10k/records/next@orders | −25% | −27%..−20% | −21% | −23% | −23% | −24% | −27% | 🟢 |
| records-10k/records/sort-header@orders | −21% | −25%..−18% | −19% | −24% | −22% | −20% | −23% | 🟢 |
| records-plain/records/sort-header@orders30 | −16% | −22%..−11% | −14% | −20% | −14% | −19% | −16% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 334.24 → 337.82 (heap), blinkHeapGrowth -9.63 → -29.01 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 335.01 → 339.65 (heap), blinkHeapGrowth -9.58 → -27.91 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), layoutCount 0 → 1 (render), jsHeapGrowth 405.15 → 340.13 (heap), blinkHeapGrowth -29.07 → -27.54 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 282.8 → 287.65 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 281.62 → 285.19 (heap), blinkHeapGrowth -2.29 → -2.35 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 6 → 1 (render), recalcStyleCount 7 → 1 (render), jsHeapGrowth 292.66 → 289.04 (heap), blinkHeapGrowth -2.35 → -2.29 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 42.26 → 41.75 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 41.2 → 41.86 (heap), blinkHeapGrowth 2.47 → 2.46 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 39.58 → 42.24 (heap), blinkHeapGrowth 2.67 → 2.47 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 140.82 → 139.05 (heap), blinkHeapGrowth 10.02 → -1.03 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 140.67 → 142.05 (heap), blinkHeapGrowth 3.45 → -0.54 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 15 (render), recalcStyleCount 26 → 15 (render), jsHeapGrowth 143.89 → 143.75 (heap), blinkHeapGrowth -2.04 → -4.96 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 576.33 → 575.85 (heap), blinkHeapGrowth 6.14 → 6.07 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 573.4 → 575.93 (heap), blinkHeapGrowth 6 → 6.1 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 551.38 → 576.24 (heap), blinkHeapGrowth 7.1 → 6.03 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 256.6 → 261.3 (heap), blinkHeapGrowth 2.68 → 2.58 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 259.78 → 263.29 (heap), blinkHeapGrowth 2.62 → 2.58 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 264.24 → 261.06 (heap), blinkHeapGrowth 2.79 → 2.4 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 89.06 → 92.79 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 89 → 93.22 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 93.23 → 89.83 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 261.84 → 258.21 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 269.47 → 258.18 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 266.23 → 259.33 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 39.91 → 35.76 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 174.79 → 176.49 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 177 → 177.76 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 168.29 → 174.52 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 26.3 → 26.38 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 30.51 → 26.38 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 131.82 → 127.01 (heap), blinkHeapGrowth 26.14 → 41.55 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 132.57 → 128.19 (heap), blinkHeapGrowth 38.32 → 40.85 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 117.43 → 129.83 (heap), blinkHeapGrowth 40.2 → 43.16 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 117.07 → 113.64 (heap), blinkHeapGrowth 2.32 → 2.38 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 114.63 → 114.02 (heap), blinkHeapGrowth 13.88 → 13.87 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 106.55 → 113.69 (heap), blinkHeapGrowth 13.89 → 13.88 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 128.22 → 126.8 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 129.86 → 127.12 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 127.04 → 127.44 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 135.22 → 137.13 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 136.11 → 136.82 (heap), blinkHeapGrowth 19.85 → 19.84 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 121.92 → 118.86 (heap), blinkHeapGrowth 19.88 → 16.85 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 138.38 → 137.67 (heap), blinkHeapGrowth 1.14 → 26.81 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 138.12 → 137.64 (heap), blinkHeapGrowth 1.16 → 1.36 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 124.18 → 137.53 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 104.88 → 108.83 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.5 → 109.56 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 95.21 → 108.94 (heap), blinkHeapGrowth 8.36 → 9.39 (heap)

Δ = today / build − 1.
