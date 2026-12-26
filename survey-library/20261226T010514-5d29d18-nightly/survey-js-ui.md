# survey-library · survey-js-ui · 26.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51874973357

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 401 | −2% | +1% | 🟢 **−13%** |
| complexLogic/answer/first | 229 | −1% | +4% | 🟢 **−41%** |
| complexLogic/answer/type | 279 | −2% | −2% | 🟢 **−31%** |
| complexLogic/load/paint | 1839 | −1% | +1% | 🟢 **−15%** |
| expressions/load/paint | 3689 | −1% | −2% | −2% |
| large/load/paint | 559 | +3% | +6% | +1% |
| manyPages/load/paint | 902 | 0% | +3% | +4% |
| manyPages/pages/locale | 75.6 | +1% | 0% | −4% |
| manyPages/pages/next10 | 388 | −1% | +5% | +8% |
| records-10k/load/paint | 2035 | 0% | 0% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 312 | −2% | +2% | 🟢 **−22%** |
| records-10k/records/edit-cell@orders | 337 | −1% | −3% | 🟢 **−20%** |
| records-10k/records/filter-set@orders | 417 | −2% | 0% | 🟢 **−15%** |
| records-10k/records/last@orders | 342 | −5% | −6% | 🟢 **−24%** |
| records-10k/records/next@orders | 279 | −3% | −2% | 🟢 **−24%** |
| records-10k/records/sort-header@orders | 200 | −1% | −5% | 🟢 **−25%** |
| records-1k/load/paint | 905 | 0% | 0% | 🟢 **−11%** |
| records-1k/records/next@ordersPanel | 52.5 | +2% | +3% | −3% |
| records-plain/records/next@panelsPaged | 78.2 | +1% | −1% | +4% |
| records-plain/records/sort-1@panels30 | 140 | 0% | 0% | +2% |
| records-plain/records/sort-1@panelsPaged | 95 | 0% | −1% | +2% |
| records-plain/records/sort-header@orders30 | 78 | +5% | −2% | 🟢 **−18%** |
| records-plain/records/sort-header@ordersPaged | 74.7 | +1% | −2% | −9% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -2.57 | = | -2.31 | 🔴 **-24.98** |
| records-10k/records/filter-set@orders | blinkHeapGrowth | 69.72 | 69.11 | 63.94 | 🔴 **1.2** |
| records-10k/records/next@orders | blinkHeapGrowth | 54.54 | 49.06 | 51.86 | 🔴 **31.39** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −17%..−8% | −10% | −12% | −15% | −15% | −12% | 🟢 |
| complexLogic/answer/first | −41% | −45%..−37% | −41% | −44% | −42% | −41% | −39% | 🟢 |
| complexLogic/answer/type | −31% | −32%..−30% | −32% | −30% | −32% | −31% | −31% | 🟢 |
| complexLogic/load/paint | −15% | −15%..−14% | −15% | −15% | −15% | −15% | −15% | 🟢 |
| records-10k/load/paint | −16% | −18%..−14% | −17% | −17% | −16% | −15% | −15% | 🟢 |
| records-10k/records/add-row@orders | −22% | −24%..−19% | −23% | −22% | −21% | −20% | −22% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −23%..−19% | −21% | −20% | −21% | −22% | −21% | 🟢 |
| records-10k/records/filter-set@orders | −15% | −17%..−11% | −15% | −13% | −16% | −12% | −13% | 🟢 |
| records-10k/records/last@orders | −24% | −27%..−20% | −27% | −23% | −24% | −22% | −22% | 🟢 |
| records-10k/records/next@orders | −24% | −27%..−21% | −23% | −24% | −24% | −25% | −21% | 🟢 |
| records-10k/records/sort-header@orders | −25% | −32%..−20% | −24% | −27% | −22% | −27% | −30% | 🟢 |
| records-1k/load/paint | −11% | −12%..−10% | −10% | −11% | −12% | −10% | −11% | 🟢 |
| records-plain/records/sort-header@orders30 | −18% | −20%..−16% | −18% | −19% | −19% | −17% | −18% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 325.45 → 323.73 (heap), blinkHeapGrowth 12.89 → 12.82 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 320.06 → 322.76 (heap), blinkHeapGrowth 11.06 → 12.82 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 315.46 → 324.24 (heap), blinkHeapGrowth -2.32 → 12.82 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 325.83 → 323.97 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 316.9 → 321.29 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 293.44 → 323.15 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 39.73 → 39.62 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 38.97 → 39.87 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 39.99 → 40.03 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 131.43 → 130.86 (heap), blinkHeapGrowth 19.38 → 27.78 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 125.42 → 130 (heap), blinkHeapGrowth 22.86 → 27.09 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 129.89 → 131.48 (heap), blinkHeapGrowth -8.68 → 25.11 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 250.21 → 248.37 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 246.56 → 250.2 (heap), blinkHeapGrowth 2.37 → 1.98 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 237.97 → 248.39 (heap), blinkHeapGrowth 2.37 → 1.98 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 79.56 → 77.38 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 74.99 → 80.3 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 69.74 → 76.87 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 246.09 → 246.71 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 246.17 → 246.62 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 262.65 → 246.97 (heap)
- records-10k/records/last@orders (1D): jsHeapGrowth 481.41 → 483.42 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 481.16 → 482.29 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 482.45 → 480.5 (heap), blinkHeapGrowth 38.22 → 38.27 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 156.29 → 155.15 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 156.57 → 155.23 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 153.96 → 156.83 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 462.77 → 464.2 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 464.26 → 464 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 462.16 → 466.38 (heap), blinkHeapGrowth 30.63 → 26.51 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 101.3 → 100.99 (heap), blinkHeapGrowth 17.66 → 17.78 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 100.93 → 100.72 (heap), blinkHeapGrowth 17.6 → 17.66 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 96.35 → 100.95 (heap), blinkHeapGrowth 17.67 → 17.66 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 112.03 → 110.9 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 110.3 → 110.99 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 102.26 → 111.03 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 140.26 → 141.72 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 138.62 → 143.14 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 141.44 → 137.71 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 132.09 → 133.77 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 130.6 → 134.37 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 121.75 → 133.45 (heap), blinkHeapGrowth 19.82 → 19.83 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 122.75 → 124.06 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 120.43 → 118.38 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 116.58 → 123.04 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 102.07 → 101.26 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.35 → 100.12 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 95.66 → 98.88 (heap)

Δ = today / build − 1.
