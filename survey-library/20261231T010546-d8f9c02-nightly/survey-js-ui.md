# survey-library · survey-js-ui · 31.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52875773100

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 434 | +4% | +1% | +3% |
| complexLogic/answer/first | 159 | +1% | 0% | 🟢 **−36%** |
| complexLogic/answer/type | 293 | +2% | +3% | 🟢 **−23%** |
| complexLogic/load/paint | 2245 | 0% | +1% | 🟢 **−15%** |
| expressions/load/paint | 3665 | +1% | +3% | +1% |
| large/load/paint | 565 | +3% | +3% | +4% |
| manyPages/load/paint | 651 | −2% | +2% | +3% |
| manyPages/pages/locale | 89 | −1% | −5% | −2% |
| manyPages/pages/next10 | 388 | +2% | +3% | +4% |
| records-10k/load/paint | 1555 | +1% | +4% | 🟢 **−15%** |
| records-10k/records/add-row@orders | 240 | +1% | 0% | 🟢 **−22%** |
| records-10k/records/edit-cell@orders | 252 | 0% | 0% | 🟢 **−22%** |
| records-10k/records/filter-set@orders | 427 | 0% | 0% | 🟢 **−14%** |
| records-10k/records/last@orders | 258 | 0% | −3% | 🟢 **−26%** |
| records-10k/records/next@orders | 177 | +1% | −2% | 🟢 **−28%** |
| records-10k/records/sort-header@orders | 309 | −3% | −5% | 🟢 **−26%** |
| records-1k/load/paint | 663 | +1% | 0% | −8% |
| records-1k/records/next@ordersPanel | 45 | +3% | 0% | +3% |
| records-plain/records/next@panelsPaged | 45.3 | −3% | −1% | +1% |
| records-plain/records/sort-1@panels30 | 107 | −1% | 0% | 0% |
| records-plain/records/sort-1@panelsPaged | 55.2 | −1% | +4% | +5% |
| records-plain/records/sort-header@orders30 | 123 | 0% | +1% | 🟢 **−13%** |
| records-plain/records/sort-header@ordersPaged | 69.6 | +1% | −3% | −9% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -2.57 | = | = | 🔴 **-24.89** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −36% | −40%..−32% | −38% | −34% | −35% | −39% | −36% | 🟢 |
| complexLogic/answer/type | −23% | −25%..−22% | −24% | −23% | −24% | −23% | −23% | 🟢 |
| complexLogic/load/paint | −15% | −15%..−14% | −15% | −14% | −15% | −15% | −15% | 🟢 |
| records-10k/load/paint | −15% | −21%..−11% | −20% | −15% | −13% | −14% | −17% | 🟢 |
| records-10k/records/add-row@orders | −22% | −27%..−17% | −21% | −21% | −26% | −22% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −28%..−16% | −21% | −27% | −19% | −22% | −23% | 🟢 |
| records-10k/records/filter-set@orders | −14% | −16%..−10% | −13% | −11% | −14% | −14% | −13% | 🟢 |
| records-10k/records/last@orders | −26% | −28%..−23% | −25% | −24% | −25% | −27% | −27% | 🟢 |
| records-10k/records/next@orders | −28% | −29%..−25% | −27% | −28% | −29% | −27% | −27% | 🟢 |
| records-10k/records/sort-header@orders | −26% | −29%..−22% | −24% | −27% | −27% | −25% | −23% | 🟢 |
| records-plain/records/sort-header@orders30 | −13% | −14%..−13% | −13% | −13% | −13% | −13% | −13% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 321.21 → 324.58 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 323.58 → 321.81 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 295.06 → 323.56 (heap), blinkHeapGrowth 11.66 → -2.57 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 323.11 → 321.53 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 319.37 → 323.41 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 335.19 → 323.49 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 40.18 → 40.11 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 40.16 → 39.97 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 38.68 → 40.15 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 131.44 → 132.04 (heap), blinkHeapGrowth 25.43 → 29.88 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 130.88 → 132.61 (heap), blinkHeapGrowth 28.36 → 30.83 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 130.25 → 132.74 (heap), blinkHeapGrowth 27.4 → 27.65 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 255.69 → 256.87 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 248.24 → 255.79 (heap), blinkHeapGrowth 1.48 → 1.36 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 239.61 → 254.85 (heap), blinkHeapGrowth 2.25 → 1.36 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 75.21 → 78.58 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 78.08 → 80.46 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 77.14 → 78.22 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 246.79 → 244.02 (heap), blinkHeapGrowth 59.96 → 74.96 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 245.61 → 246.2 (heap), blinkHeapGrowth 70.36 → 67.28 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 264.9 → 243.63 (heap)
- records-10k/records/last@orders (1D): jsHeapGrowth 482.34 → 481.53 (heap), blinkHeapGrowth 26.85 → 26.23 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 482.98 → 481.72 (heap), blinkHeapGrowth 85.13 → 24.96 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 480.95 → 481.52 (heap), blinkHeapGrowth 42.46 → 29.46 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 156.99 → 156.3 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 155.79 → 154.48 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 157.77 → 153.58 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 468.29 → 465.38 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 463.96 → 465.1 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 467.44 → 465.55 (heap), blinkHeapGrowth 26.46 → 22.04 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 101.07 → 100.99 (heap), blinkHeapGrowth 17.27 → 17.29 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 101.4 → 101.14 (heap), blinkHeapGrowth 17.3 → 17.29 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 97.11 → 100.98 (heap), blinkHeapGrowth 17.27 → 17.31 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 108.76 → 110.4 (heap), blinkHeapGrowth -10.34 → -10.28 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 108.24 → 107.07 (heap), blinkHeapGrowth -16.12 → -10.32 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 105.4 → 108.75 (heap), blinkHeapGrowth -11.27 → -10.36 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 121.19 → 120.95 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 120.51 → 115.84 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 115.01 → 120.11 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 115.02 → 114.08 (heap), blinkHeapGrowth 16.38 → 16.37 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 113.58 → 113.73 (heap), blinkHeapGrowth 16.41 → 16.47 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 107.13 → 113.94 (heap), blinkHeapGrowth 16.48 → 16.41 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 140.31 → 140.47 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 141.19 → 144.75 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 139.12 → 144.71 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 99.42 → 98.3 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.38 → 101.5 (heap), blinkHeapGrowth 10.09 → 10.32 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 97.67 → 101.26 (heap), blinkHeapGrowth 10.09 → 10.39 (heap)

Δ = today / build − 1.
