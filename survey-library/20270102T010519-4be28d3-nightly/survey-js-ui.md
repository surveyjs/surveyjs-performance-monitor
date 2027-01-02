# survey-library · survey-js-ui · 02.01.2027 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53227023369

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 678 | 0% | 0% | +1% |
| complexLogic/answer/first | 175 | 0% | +2% | −9% |
| complexLogic/answer/type | 462 | 0% | +4% | 🟢 **−14%** |
| complexLogic/load/paint | 1352 | +1% | 0% | 🟢 **−13%** |
| expressions/load/paint | 6005 | 0% | +1% | −3% |
| large/load/paint | 783 | −1% | −1% | +2% |
| manyPages/load/paint | 636 | −1% | −1% | +2% |
| manyPages/pages/locale | 61.1 | +8% | +2% | −5% |
| manyPages/pages/next10 | 251 | +1% | 0% | +3% |
| records-10k/load/paint | 1109 | 0% | +1% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 314 | −1% | +2% | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 288 | +2% | 0% | 🟢 **−16%** |
| records-10k/records/filter-set@orders | 425 | 0% | +1% | 🟢 **−14%** |
| records-10k/records/last@orders | 188 | 0% | +1% | 🟢 **−24%** |
| records-10k/records/next@orders | 291 | 0% | +2% | 🟢 **−27%** |
| records-10k/records/sort-header@orders | 314 | −1% | 0% | 🟢 **−27%** |
| records-1k/load/paint | 895 | −1% | +1% | −7% |
| records-1k/records/next@ordersPanel | 70.7 | +3% | +2% | +5% |
| records-plain/records/next@panelsPaged | 72 | −2% | 0% | +7% |
| records-plain/records/sort-1@panels30 | 146 | +2% | −1% | 0% |
| records-plain/records/sort-1@panelsPaged | 52.5 | −3% | −3% | −2% |
| records-plain/records/sort-header@orders30 | 84.7 | −2% | +2% | −11% |
| records-plain/records/sort-header@ordersPaged | 45.9 | −2% | +1% | −10% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/next@orders | blinkHeapGrowth | 51.72 | 50.05 | 54.5 | 🔴 **27.18** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −14% | −20%..−4% | −8% | −18% | −11% | −11% | −13% | 🟢 |
| complexLogic/load/paint | −13% | −14%..−11% | −12% | −11% | −12% | −13% | −13% | 🟢 |
| records-10k/load/paint | −16% | −18%..−14% | −16% | −15% | −15% | −17% | −18% | 🟢 |
| records-10k/records/add-row@orders | −16% | −20%..−12% | −19% | −17% | −15% | −14% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −16% | −22%..−10% | −21% | −14% | −14% | −15% | −15% | 🟢 |
| records-10k/records/filter-set@orders | −14% | −16%..−12% | −15% | −15% | −13% | −14% | −13% | 🟢 |
| records-10k/records/last@orders | −24% | −28%..−21% | −26% | −24% | −26% | −23% | −24% | 🟢 |
| records-10k/records/next@orders | −27% | −30%..−24% | −26% | −28% | −28% | −25% | −28% | 🟢 |
| records-10k/records/sort-header@orders | −27% | −30%..−23% | −27% | −27% | −28% | −23% | −28% | 🟢 |
| records-plain/records/sort-header@orders30 | −11% | −17%..−5% | −8% | −11% | −13% | −15% | −10% | 🔴 |

## Counters (information)
- complexLogic/answer/first (1D): jsHeapGrowth 323.99 → 323.01 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 321.39 → 322 (heap)
- complexLogic/answer/first (30D): jsHeapGrowth 327.31 → 322.03 (heap), blinkHeapGrowth -7.46 → -2.55 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 325.27 → 324.42 (heap), blinkHeapGrowth 2.42 → 2.48 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 321.43 → 324.72 (heap), blinkHeapGrowth 2.23 → 1.63 (heap)
- complexLogic/answer/type (30D): jsHeapGrowth 292.95 → 325.17 (heap), blinkHeapGrowth -2.29 → 2.29 (heap)
- manyPages/pages/locale (1D): jsHeapGrowth 40.57 → 40.31 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 39.84 → 39.95 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 38.35 → 39.96 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 122.25 → 122.42 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 122.45 → 123.52 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 114.54 → 122.49 (heap), blinkHeapGrowth 0.66 → 2.26 (heap)
- records-10k/load/paint (30D): expressionRuns 80912 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 255.04 → 256.04 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 248.87 → 254.38 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 20053 → 20034 (work), expressionRuns 20529 → 20091 (work), jsHeapGrowth 244.67 → 256.42 (heap), blinkHeapGrowth 2.37 → 1.98 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 79.48 → 82.2 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 80.37 → 81.03 (heap)
- records-10k/records/edit-cell@orders (30D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 72.54 → 83.58 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 243.45 → 244.47 (heap), blinkHeapGrowth 59.36 → 72.58 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 246.59 → 242.84 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 258.8 → 246.69 (heap), blinkHeapGrowth 1.2 → 1.45 (heap)
- records-10k/records/last@orders (1D): jsHeapGrowth 481.13 → 483.47 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 482.68 → 481.97 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 482.53 → 479.47 (heap), blinkHeapGrowth 42.1 → 38.34 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 153.95 → 153.8 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 155.81 → 153.64 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 157.28 → 155.21 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 465.93 → 466.47 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 464.33 → 465.26 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 462.36 → 467.1 (heap), blinkHeapGrowth 26.46 → 22.04 (heap)
- records-1k/load/paint (30D): expressionRuns 8912 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 110.21 → 101.89 (heap), blinkHeapGrowth 45.43 → 17.89 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 101.44 → 102.09 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 110.94 → 110.41 (heap), blinkHeapGrowth 39.16 → 21.2 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 110.61 → 110.71 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 111.55 → 110.32 (heap), blinkHeapGrowth 13.05 → 13.06 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 107.01 → 110.54 (heap), blinkHeapGrowth 13.05 → 13.06 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 139.53 → 138.09 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 138.8 → 137.91 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 134.72 → 140.46 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 113.83 → 114.23 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 115.89 → 114.14 (heap), blinkHeapGrowth 16.37 → 16.38 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 109.49 → 113.91 (heap), blinkHeapGrowth -8.75 → 16.38 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 121.41 → 121.21 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 123.78 → 124.82 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 120.32 → 124.55 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 102.33 → 100.04 (heap), blinkHeapGrowth -14.5 → -15.33 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 103.68 → 101.87 (heap), blinkHeapGrowth -20.85 → -21.05 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 96.57 → 100.33 (heap), blinkHeapGrowth -16.91 → -15.33 (heap)

Δ = today / build − 1.
