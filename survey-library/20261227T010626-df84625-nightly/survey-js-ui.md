# survey-library · survey-js-ui · 27.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52035619972

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 355 | 0% | 0% | 🟢 **−11%** |
| complexLogic/answer/first | 250 | +3% | +2% | 🟢 **−34%** |
| complexLogic/answer/type | 346 | 0% | +1% | 🟢 **−26%** |
| complexLogic/load/paint | 1526 | 0% | 0% | 🟢 **−16%** |
| expressions/load/paint | 5820 | 0% | +2% | +1% |
| large/load/paint | 559 | 0% | +5% | +6% |
| manyPages/load/paint | 490 | −1% | +2% | +4% |
| manyPages/pages/locale | 90.3 | −4% | −1% | −2% |
| manyPages/pages/next10 | 303 | +2% | +5% | +7% |
| records-10k/load/paint | 1557 | 0% | +1% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 408 | −3% | −2% | 🟢 **−24%** |
| records-10k/records/edit-cell@orders | 356 | −1% | −1% | 🟢 **−20%** |
| records-10k/records/filter-set@orders | 515 | 0% | −3% | 🟢 **−14%** |
| records-10k/records/last@orders | 191 | +4% | −1% | 🟢 **−24%** |
| records-10k/records/next@orders | 221 | +1% | −4% | 🟢 **−25%** |
| records-10k/records/sort-header@orders | 198 | +3% | −4% | 🟢 **−28%** |
| records-1k/load/paint | 908 | 0% | 0% | −9% |
| records-1k/records/next@ordersPanel | 53 | +2% | −2% | −1% |
| records-plain/records/next@panelsPaged | 68 | 0% | 0% | +4% |
| records-plain/records/sort-1@panels30 | 100 | 0% | −1% | +1% |
| records-plain/records/sort-1@panelsPaged | 51.3 | 0% | −1% | 0% |
| records-plain/records/sort-header@orders30 | 83.4 | −4% | −1% | −14% |
| records-plain/records/sort-header@ordersPaged | 58.2 | 0% | −2% | −11% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/next@orders | blinkHeapGrowth | 11.15 | 9.02 | 31.39 | 🟢 **62.57** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −12%..−10% | −10% | −11% | −11% | −12% | −11% | 🟢 |
| complexLogic/answer/first | −34% | −43%..−26% | −27% | −38% | −36% | −36% | −36% | 🟢 |
| complexLogic/answer/type | −26% | −30%..−20% | −27% | −23% | −23% | −25% | −29% | 🟢 |
| complexLogic/load/paint | −16% | −20%..−12% | −18% | −18% | −15% | −15% | −14% | 🟢 |
| records-10k/load/paint | −16% | −21%..−12% | −17% | −20% | −17% | −16% | −14% | 🟢 |
| records-10k/records/add-row@orders | −24% | −27%..−23% | −25% | −26% | −24% | −26% | −25% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −24%..−16% | −17% | −22% | −22% | −20% | −21% | 🟢 |
| records-10k/records/filter-set@orders | −14% | −19%..−8% | −11% | −12% | −13% | −13% | −18% | 🟢 |
| records-10k/records/last@orders | −24% | −26%..−23% | −24% | −24% | −24% | −25% | −25% | 🟢 |
| records-10k/records/next@orders | −25% | −27%..−21% | −23% | −26% | −25% | −22% | −24% | 🟢 |
| records-10k/records/sort-header@orders | −28% | −32%..−24% | −29% | −29% | −27% | −31% | −26% | 🟢 |
| records-plain/records/sort-header@orders30 | −14% | −20%..−3% | −19% | −11% | −11% | −12% | −8% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 324.83 → 327.18 (heap), blinkHeapGrowth 12.56 → 16.06 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 321.02 → 326.75 (heap), blinkHeapGrowth 10.88 → 13.78 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 294.67 → 324.2 (heap), blinkHeapGrowth -2.32 → 12.81 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 320.36 → 320.59 (heap), blinkHeapGrowth -17.5 → -17.42 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 314.2 → 323.31 (heap), blinkHeapGrowth -19.98 → -17.66 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 338.35 → 321.25 (heap), blinkHeapGrowth -2.29 → -17.95 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 40.32 → 40.07 (heap), blinkHeapGrowth 2.46 → 2.42 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 39.51 → 40.01 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 38.79 → 40.35 (heap), blinkHeapGrowth 2.42 → 2.43 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 134.1 → 132.36 (heap), blinkHeapGrowth 1.78 → 1.77 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 126.13 → 130.03 (heap), blinkHeapGrowth 1.81 → -36.09 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 128.97 → 132.25 (heap), blinkHeapGrowth -35.14 → -35.93 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 248.7 → 249.68 (heap), blinkHeapGrowth 1 → 1.96 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 246.66 → 250.56 (heap), blinkHeapGrowth 2 → 0.99 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 243.67 → 249.56 (heap), blinkHeapGrowth 2.11 → 1.96 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 78.96 → 77.32 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 77.39 → 74.23 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 74.35 → 74.86 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 246.78 → 248.39 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 245.62 → 248.52 (heap), blinkHeapGrowth -3.01 → -3.28 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 262.74 → 247.29 (heap), blinkHeapGrowth -3.01 → -3.28 (heap)
- records-10k/records/last@orders (1D): jsHeapGrowth 482.7 → 482.93 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 483.49 → 484.25 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 481.24 → 482.52 (heap), blinkHeapGrowth 42.1 → 38.34 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 155.9 → 156.91 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 156.61 → 160.61 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 152.86 → 154.29 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 463.4 → 463.08 (heap), blinkHeapGrowth 26.15 → 26.51 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 463.91 → 464.66 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 461.93 → 464.31 (heap), blinkHeapGrowth 30.63 → 26.51 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 100.23 → 101.2 (heap), blinkHeapGrowth 17.56 → 17.66 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 101.12 → 100.7 (heap), blinkHeapGrowth 17.74 → 17.67 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 98.33 → 100.71 (heap), blinkHeapGrowth 17.76 → 17.66 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 111.06 → 110.89 (heap), blinkHeapGrowth 13.06 → 13.05 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 110.44 → 111.14 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 108.91 → 111.1 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 115.86 → 119.98 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 120.65 → 120.35 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 116.42 → 118.89 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 113.46 → 115.07 (heap), blinkHeapGrowth 16.49 → 16.48 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 110.73 → 115.5 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 111.14 → 114.64 (heap), blinkHeapGrowth 16.58 → 16.48 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 123.02 → 122.51 (heap), blinkHeapGrowth 22.23 → 27.19 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 119.76 → 122.97 (heap), blinkHeapGrowth 12.1 → 22.23 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 119.68 → 123.04 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 100.03 → 103.18 (heap), blinkHeapGrowth 9.98 → 9.94 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 106.46 → 101.64 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 96.7 → 101.01 (heap), blinkHeapGrowth 10.27 → 10.02 (heap)

Δ = today / build − 1.
