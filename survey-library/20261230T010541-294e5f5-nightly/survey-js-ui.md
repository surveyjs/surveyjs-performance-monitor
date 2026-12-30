# survey-library · survey-js-ui · 30.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52651487587

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 403 | 0% | −1% | 🟢 **−11%** |
| complexLogic/answer/first | 228 | +1% | +1% | 🟢 **−36%** |
| complexLogic/answer/type | 453 | +2% | +2% | 🟢 **−25%** |
| complexLogic/load/paint | 1308 | 0% | +1% | 🟢 **−16%** |
| expressions/load/paint | 5621 | 0% | 0% | 0% |
| large/load/paint | 1028 | 0% | +2% | +3% |
| manyPages/load/paint | 642 | 0% | +2% | +4% |
| manyPages/pages/locale | 90.3 | +2% | −1% | −2% |
| manyPages/pages/next10 | 288 | 0% | +2% | +4% |
| records-10k/load/paint | 1091 | −1% | +1% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 234 | −2% | +1% | 🟢 **−23%** |
| records-10k/records/edit-cell@orders | 255 | −1% | +3% | 🟢 **−21%** |
| records-10k/records/filter-set@orders | 424 | 0% | −3% | 🟢 **−14%** |
| records-10k/records/last@orders | 332 | 0% | −7% | 🟢 **−26%** |
| records-10k/records/next@orders | 173 | 0% | −3% | 🟢 **−25%** |
| records-10k/records/sort-header@orders | 271 | 0% | −2% | 🟢 **−24%** |
| records-1k/load/paint | 970 | 0% | 0% | −8% |
| records-1k/records/next@ordersPanel | 48.5 | +1% | +3% | −1% |
| records-plain/records/next@panelsPaged | 92.9 | 0% | +2% | +7% |
| records-plain/records/sort-1@panels30 | 98.6 | −3% | +2% | +2% |
| records-plain/records/sort-1@panelsPaged | 49.2 | −3% | +3% | +3% |
| records-plain/records/sort-header@orders30 | 109 | −2% | +5% | 🟢 **−15%** |
| records-plain/records/sort-header@ordersPaged | 39.6 | +2% | −1% | −9% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −12%..−10% | −12% | −11% | −12% | −11% | −12% | 🟢 |
| complexLogic/answer/first | −36% | −38%..−31% | −38% | −35% | −34% | −34% | −33% | 🟢 |
| complexLogic/answer/type | −25% | −29%..−20% | −22% | −25% | −23% | −26% | −28% | 🟢 |
| complexLogic/load/paint | −16% | −17%..−16% | −16% | −16% | −16% | −16% | −16% | 🟢 |
| records-10k/load/paint | −16% | −18%..−15% | −17% | −16% | −16% | −17% | −16% | 🟢 |
| records-10k/records/add-row@orders | −23% | −24%..−19% | −23% | −23% | −20% | −21% | −21% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −27%..−17% | −24% | −21% | −23% | −18% | −24% | 🟢 |
| records-10k/records/filter-set@orders | −14% | −21%..−4% | −8% | −12% | −11% | −19% | −13% | 🟢 |
| records-10k/records/last@orders | −26% | −30%..−23% | −27% | −27% | −29% | −25% | −26% | 🟢 |
| records-10k/records/next@orders | −25% | −30%..−20% | −28% | −25% | −21% | −25% | −25% | 🟢 |
| records-10k/records/sort-header@orders | −24% | −28%..−21% | −25% | −27% | −24% | −22% | −24% | 🟢 |
| records-plain/records/sort-header@orders30 | −15% | −21%..−7% | −15% | −19% | −15% | −12% | −10% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 322.34 → 324.99 (heap), blinkHeapGrowth 12.81 → 14.06 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 325.19 → 320.5 (heap), blinkHeapGrowth 12.78 → 12.71 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 293.29 → 325.14 (heap), blinkHeapGrowth -2.32 → 12.65 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 322.39 → 323.44 (heap), blinkHeapGrowth 2.38 → 2.42 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 322.2 → 320.96 (heap), blinkHeapGrowth 2.41 → 2.26 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 335.61 → 324.49 (heap), blinkHeapGrowth -2.29 → 2.62 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 39.96 → 40.16 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 40.53 → 40.46 (heap), blinkHeapGrowth 2.46 → 2.43 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 38.52 → 40.25 (heap), blinkHeapGrowth 2.46 → 2.43 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 132.65 → 131.77 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 130.01 → 133.77 (heap), blinkHeapGrowth 1.78 → 1.77 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 129.7 → 131.35 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 254.13 → 254.05 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 246.56 → 253.4 (heap), blinkHeapGrowth 1.48 → 1.36 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 240.93 → 251.42 (heap), blinkHeapGrowth 1.76 → 1.36 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 76.4 → 76.02 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 77.5 → 76.16 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 71.86 → 76.7 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 247.35 → 245.93 (heap), blinkHeapGrowth 1.44 → 1.2 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 246.01 → 246.97 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 262.72 → 246.15 (heap), blinkHeapGrowth -3.01 → 1.2 (heap)
- records-10k/records/last@orders (1D): jsHeapGrowth 483.03 → 483.07 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 481.83 → 482.82 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 481.51 → 483.87 (heap), blinkHeapGrowth 38.22 → 38.3 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 156 → 154.52 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 152.31 → 154.67 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 157.2 → 156.61 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 464.72 → 464.78 (heap), blinkHeapGrowth 66.79 → 26.54 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 464.92 → 465.19 (heap), blinkHeapGrowth 78.99 → 69.01 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 462.62 → 465.65 (heap), blinkHeapGrowth 26.46 → 26.54 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 101.13 → 102.04 (heap), blinkHeapGrowth 17.55 → 17.66 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 101.51 → 100.99 (heap), blinkHeapGrowth 17.52 → 17.45 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 100.38 → 99.95 (heap), blinkHeapGrowth 17.41 → 17.37 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 128.88 → 129.5 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 126.99 → 124.44 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 122.45 → 127.77 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 119.45 → 120.92 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 121 → 121.78 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 117.08 → 120.75 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 113.33 → 111.6 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 114.05 → 114.95 (heap), blinkHeapGrowth -8.66 → 16.37 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 109.82 → 110.97 (heap), blinkHeapGrowth -9.57 → -1.11 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 120.01 → 124.54 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 115.83 → 125.27 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 120.38 → 124.76 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 100.86 → 99.34 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 106.57 → 100.49 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 98.18 → 100.66 (heap)

Δ = today / build − 1.
