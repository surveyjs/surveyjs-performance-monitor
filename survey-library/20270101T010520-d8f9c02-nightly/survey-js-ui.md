# survey-library · survey-js-ui · 01.01.2027 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53066578010

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 367 | = today | +1% | +2% |
| complexLogic/answer/first | 250 | = today | +2% | −9% |
| complexLogic/answer/type | 279 | = today | +7% | 🟢 **−11%** |
| complexLogic/load/paint | 2006 | = today | 0% | 🟢 **−11%** |
| expressions/load/paint | 4441 | = today | +1% | −1% |
| large/load/paint | 912 | = today | 0% | +4% |
| manyPages/load/paint | 857 | = today | −1% | +4% |
| manyPages/pages/locale | 90.9 | = today | +1% | −2% |
| manyPages/pages/next10 | 312 | = today | +1% | +5% |
| records-10k/load/paint | 1610 | = today | +2% | 🟢 **−17%** |
| records-10k/records/add-row@orders | 261 | = today | 0% | 🟢 **−15%** |
| records-10k/records/edit-cell@orders | 385 | = today | −3% | 🟢 **−20%** |
| records-10k/records/filter-set@orders | 727 | = today | 0% | 🟢 **−15%** |
| records-10k/records/last@orders | 339 | = today | −4% | 🟢 **−26%** |
| records-10k/records/next@orders | 172 | = today | +1% | 🟢 **−28%** |
| records-10k/records/sort-header@orders | 193 | = today | −2% | 🟢 **−26%** |
| records-1k/load/paint | 924 | = today | +2% | −7% |
| records-1k/records/next@ordersPanel | 86.8 | = today | −2% | 0% |
| records-plain/records/next@panelsPaged | 88.4 | = today | −1% | +4% |
| records-plain/records/sort-1@panels30 | 172 | = today | 0% | 0% |
| records-plain/records/sort-1@panelsPaged | 91.1 | = today | 0% | +1% |
| records-plain/records/sort-header@orders30 | 85.6 | = today | +1% | −9% |
| records-plain/records/sort-header@ordersPaged | 55.7 | = today | −1% | −9% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −11% | −22%..−3% | −12% | −15% | −13% | −6% | −18% | 🟢 |
| complexLogic/load/paint | −11% | −15%..−8% | −11% | −9% | −13% | −13% | −13% | 🟢 |
| records-10k/load/paint | −17% | −18%..−16% | −16% | −16% | −17% | −18% | −17% | 🟢 |
| records-10k/records/add-row@orders | −15% | −18%..−10% | −15% | −11% | −16% | −14% | −14% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −25%..−13% | −18% | −15% | −23% | −19% | −20% | 🟢 |
| records-10k/records/filter-set@orders | −15% | −18%..−9% | −10% | −15% | −16% | −13% | −15% | 🟢 |
| records-10k/records/last@orders | −26% | −29%..−23% | −24% | −28% | −25% | −27% | −26% | 🟢 |
| records-10k/records/next@orders | −28% | −30%..−26% | −28% | −29% | −28% | −29% | −27% | 🟢 |
| records-10k/records/sort-header@orders | −26% | −31%..−20% | −25% | −26% | −24% | −30% | −25% | 🟢 |
| records-plain/records/sort-header@orders30 | −9% | −19%..+1% | −15% | −14% | −8% | −3% | −7% | 🔴 |

## Counters (information)
- complexLogic/answer/first (7D): jsHeapGrowth 323.56 → 320.4 (heap), blinkHeapGrowth 13.53 → 13.7 (heap)
- complexLogic/answer/first (30D): jsHeapGrowth 324.63 → 324.02 (heap), blinkHeapGrowth -2.48 → 12.55 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 323.61 → 325.75 (heap)
- complexLogic/answer/type (30D): jsHeapGrowth 290.54 → 321.97 (heap), blinkHeapGrowth -31.44 → -2.57 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 39.98 → 39.69 (heap), blinkHeapGrowth 2.43 → 2.46 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 38.09 → 40.28 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 130.54 → 132.5 (heap), blinkHeapGrowth -29.98 → -34.33 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 128.76 → 132.37 (heap), blinkHeapGrowth -47.64 → -28.83 (heap)
- records-10k/load/paint (30D): expressionRuns 80912 → 60722 (work)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 249.51 → 252.99 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 20053 → 20034 (work), expressionRuns 20529 → 20091 (work), jsHeapGrowth 245.51 → 255.35 (heap), blinkHeapGrowth 2.37 → 59.04 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 78.13 → 81.93 (heap)
- records-10k/records/edit-cell@orders (30D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 71.51 → 80.92 (heap), blinkHeapGrowth -26.18 → 0.66 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 244.65 → 243.42 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 257.8 → 243.17 (heap), blinkHeapGrowth -3 → -3.27 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 480.89 → 481.94 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 483.47 → 480.85 (heap), blinkHeapGrowth 38.22 → 38.3 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 152.82 → 154.67 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 157.33 → 155.15 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 464 → 465.91 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 461.36 → 465.82 (heap), blinkHeapGrowth 30.63 → 26.51 (heap)
- records-1k/load/paint (30D): expressionRuns 8912 → 6722 (work)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 124.98 → 123.87 (heap), blinkHeapGrowth 47.63 → 46.77 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 122.66 → 123.15 (heap), blinkHeapGrowth 62.02 → 47.4 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 128.92 → 124.99 (heap), blinkHeapGrowth 15.4 → 15.39 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 117.89 → 127.82 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 135.43 → 138.39 (heap), blinkHeapGrowth 41.33 → 41.46 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 132.53 → 138.19 (heap), blinkHeapGrowth 39 → 41.35 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 132.82 → 131.85 (heap), blinkHeapGrowth 19.83 → 19.84 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 122.56 → 127.8 (heap), blinkHeapGrowth 19.84 → 19.83 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 123.3 → 121.33 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 120.78 → 121.2 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 104.18 → 100.51 (heap), blinkHeapGrowth -19.05 → 10.02 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 98.36 → 100.51 (heap), blinkHeapGrowth 10.16 → 9.98 (heap)

Δ = today / build − 1.
