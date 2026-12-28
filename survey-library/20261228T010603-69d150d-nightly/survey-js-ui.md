# survey-library · survey-js-ui · 28.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52199679187

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 677 | +1% | +1% | 🟢 **−11%** |
| complexLogic/answer/first | 208 | 0% | +1% | 🟢 **−37%** |
| complexLogic/answer/type | 420 | +1% | −1% | 🟢 **−28%** |
| complexLogic/load/paint | 2189 | −1% | +4% | 🟢 **−13%** |
| expressions/load/paint | 4635 | −1% | +3% | 0% |
| large/load/paint | 787 | −1% | +5% | +6% |
| manyPages/load/paint | 682 | 0% | +4% | +4% |
| manyPages/pages/locale | 56.9 | +2% | +2% | −5% |
| manyPages/pages/next10 | 285 | −2% | +2% | +4% |
| records-10k/load/paint | 1284 | +1% | −2% | 🟢 **−15%** |
| records-10k/records/add-row@orders | 332 | 0% | −1% | 🟢 **−24%** |
| records-10k/records/edit-cell@orders | 421 | 0% | 0% | 🟢 **−23%** |
| records-10k/records/filter-set@orders | 528 | +1% | −2% | 🟢 **−14%** |
| records-10k/records/last@orders | 261 | −1% | −4% | 🟢 **−24%** |
| records-10k/records/next@orders | 321 | 0% | −3% | 🟢 **−27%** |
| records-10k/records/sort-header@orders | 303 | 0% | −4% | 🟢 **−27%** |
| records-1k/load/paint | 668 | 0% | 0% | −8% |
| records-1k/records/next@ordersPanel | 91.3 | −3% | 0% | +2% |
| records-plain/records/next@panelsPaged | 45.7 | +5% | −2% | +1% |
| records-plain/records/sort-1@panels30 | 114 | 0% | −2% | +1% |
| records-plain/records/sort-1@panelsPaged | 70.6 | 0% | +1% | +4% |
| records-plain/records/sort-header@orders30 | 83.5 | −1% | +1% | 🟢 **−12%** |
| records-plain/records/sort-header@ordersPaged | 77.4 | 0% | 0% | −13% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −12%..−10% | −11% | −11% | −11% | −11% | −12% | 🟢 |
| complexLogic/answer/first | −37% | −40%..−35% | −37% | −38% | −38% | −35% | −37% | 🟢 |
| complexLogic/answer/type | −28% | −31%..−26% | −30% | −29% | −26% | −28% | −28% | 🟢 |
| complexLogic/load/paint | −13% | −22%..−4% | −20% | −12% | −13% | −10% | −11% | 🟢 |
| records-10k/load/paint | −15% | −22%..−9% | −19% | −15% | −18% | −13% | −13% | 🟢 |
| records-10k/records/add-row@orders | −24% | −27%..−18% | −21% | −27% | −22% | −22% | −22% | 🟢 |
| records-10k/records/edit-cell@orders | −23% | −27%..−18% | −26% | −22% | −23% | −21% | −21% | 🟢 |
| records-10k/records/filter-set@orders | −14% | −16%..−13% | −15% | −15% | −13% | −16% | −14% | 🟢 |
| records-10k/records/last@orders | −24% | −28%..−20% | −21% | −25% | −24% | −25% | −26% | 🟢 |
| records-10k/records/next@orders | −27% | −30%..−24% | −25% | −28% | −25% | −28% | −27% | 🟢 |
| records-10k/records/sort-header@orders | −27% | −28%..−25% | −27% | −27% | −25% | −27% | −26% | 🟢 |
| records-plain/records/sort-header@orders30 | −12% | −16%..−8% | −14% | −13% | −12% | −13% | −9% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −13% | −18%..−4% | −8% | −7% | −14% | −13% | −14% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 321.42 → 318.98 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 317.65 → 322.33 (heap), blinkHeapGrowth 8.59 → 12.76 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 292.3 → 322.58 (heap), blinkHeapGrowth -2.32 → 13.61 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 320.57 → 323.71 (heap), blinkHeapGrowth -17.28 → -17.66 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 318.99 → 321.79 (heap), blinkHeapGrowth 2 → -17.79 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 335.14 → 320.69 (heap), blinkHeapGrowth -2.29 → -16.11 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 39.59 → 40.25 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 39 → 40.07 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 37.86 → 39.93 (heap), blinkHeapGrowth 2.46 → 2.32 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 131.45 → 131.97 (heap), blinkHeapGrowth 1.77 → 1.78 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 125.22 → 131.5 (heap), blinkHeapGrowth 1.81 → 1.78 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 127.79 → 131.27 (heap), blinkHeapGrowth -35.03 → -33.96 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 248.12 → 249.05 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 247.29 → 249.52 (heap), blinkHeapGrowth 2.36 → 2.03 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 243.52 → 250.31 (heap), blinkHeapGrowth 2 → 1.97 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 76.05 → 76.38 (heap), blinkHeapGrowth 0.66 → -20.87 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 75.81 → 78.1 (heap), blinkHeapGrowth -24.93 → -22.66 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 72.86 → 75.32 (heap), blinkHeapGrowth -32.12 → 0.66 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 246.1 → 246.06 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 244.9 → 246.59 (heap), blinkHeapGrowth -3.01 → -3.28 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 262.26 → 247.29 (heap), blinkHeapGrowth -3.01 → -3.28 (heap)
- records-10k/records/last@orders (1D): jsHeapGrowth 483 → 482.73 (heap), blinkHeapGrowth 76.51 → 32.14 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 481.02 → 483.2 (heap), blinkHeapGrowth 79.44 → 80.25 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 482.55 → 482.81 (heap), blinkHeapGrowth 42.46 → 80.25 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 154.27 → 155.29 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 153.36 → 154.41 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 156.58 → 154.94 (heap), blinkHeapGrowth 27.18 → 31.39 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 464 → 464.1 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 465.26 → 462.77 (heap), blinkHeapGrowth 22.3 → 22.04 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 463.92 → 461.94 (heap), blinkHeapGrowth 26.46 → 22.04 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 123.69 → 123.55 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 124 → 123.62 (heap), blinkHeapGrowth 59.82 → 45.99 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 119.47 → 123.95 (heap), blinkHeapGrowth 62.05 → 45.78 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 111.22 → 109.23 (heap), blinkHeapGrowth -10.2 → -17.28 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 108.21 → 111.25 (heap), blinkHeapGrowth -12.86 → -10.35 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 107.51 → 110.35 (heap), blinkHeapGrowth -11.44 → -10.27 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 135.26 → 137.17 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 141.17 → 141.29 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 116.9 → 121.52 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 115.35 → 115.58 (heap), blinkHeapGrowth 16.81 → 16.82 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 112.52 → 115.79 (heap), blinkHeapGrowth 16.8 → 16.81 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 107.17 → 115.89 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 118.75 → 124.05 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 115.04 → 123.08 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 119.97 → 123.28 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 101.39 → 101.43 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.71 → 101.02 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 104.63 → 100.21 (heap), blinkHeapGrowth 12.01 → 10.09 (heap)

Δ = today / build − 1.
