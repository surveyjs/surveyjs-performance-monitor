# survey-library · survey-js-ui · 29.12.2026 01:10 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52422941717

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 702 | 0% | 0% | 🟢 **−10%** |
| complexLogic/answer/first | 144 | 0% | +5% | 🟢 **−40%** |
| complexLogic/answer/type | 289 | 0% | −2% | 🟢 **−29%** |
| complexLogic/load/paint | 1864 | 0% | +1% | 🟢 **−14%** |
| expressions/load/paint | 5862 | 0% | 0% | 0% |
| large/load/paint | 769 | −2% | +3% | +6% |
| manyPages/load/paint | 485 | −1% | 0% | +3% |
| manyPages/pages/locale | 57.4 | 0% | −5% | −3% |
| manyPages/pages/next10 | 281 | 0% | +5% | +5% |
| records-10k/load/paint | 1973 | +1% | 0% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 252 | 0% | −1% | 🟢 **−22%** |
| records-10k/records/edit-cell@orders | 384 | 0% | −1% | 🟢 **−22%** |
| records-10k/records/filter-set@orders | 522 | 0% | −1% | 🟢 **−15%** |
| records-10k/records/last@orders | 259 | +1% | −4% | 🟢 **−25%** |
| records-10k/records/next@orders | 287 | 0% | −3% | 🟢 **−25%** |
| records-10k/records/sort-header@orders | 195 | +1% | −3% | 🟢 **−24%** |
| records-1k/load/paint | 1272 | +1% | +1% | 🟢 **−9%** |
| records-1k/records/next@ordersPanel | 62.4 | +2% | +3% | −2% |
| records-plain/records/next@panelsPaged | 88.5 | −1% | +1% | +5% |
| records-plain/records/sort-1@panels30 | 143 | +2% | +3% | 0% |
| records-plain/records/sort-1@panelsPaged | 83 | +2% | +2% | +5% |
| records-plain/records/sort-header@orders30 | 93.6 | +2% | 0% | −11% |
| records-plain/records/sort-header@ordersPaged | 43.8 | +1% | −4% | −9% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -2.57 | = | -2.31 | 🔴 **-24.7** |
| records-10k/records/edit-cell@orders | blinkHeapGrowth | 0.66 | = | = | 🔴 **-26.18** |
| records-10k/records/next@orders | blinkHeapGrowth | 54.58 | 51.72 | 55.8 | 🔴 **31.39** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −12%..−8% | −9% | −9% | −10% | −11% | −11% | 🟢 |
| complexLogic/answer/first | −40% | −47%..−31% | −40% | −46% | −36% | −38% | −39% | 🟢 |
| complexLogic/answer/type | −29% | −31%..−27% | −28% | −28% | −30% | −29% | −30% | 🟢 |
| complexLogic/load/paint | −14% | −16%..−13% | −14% | −14% | −15% | −14% | −16% | 🟢 |
| records-10k/load/paint | −16% | −17%..−16% | −16% | −17% | −16% | −17% | −17% | 🟢 |
| records-10k/records/add-row@orders | −22% | −26%..−17% | −24% | −18% | −22% | −22% | −21% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −26%..−16% | −21% | −20% | −25% | −21% | −20% | 🟢 |
| records-10k/records/filter-set@orders | −15% | −16%..−13% | −15% | −14% | −15% | −16% | −15% | 🟢 |
| records-10k/records/last@orders | −25% | −28%..−20% | −22% | −24% | −26% | −25% | −22% | 🟢 |
| records-10k/records/next@orders | −25% | −28%..−21% | −25% | −27% | −25% | −25% | −22% | 🟢 |
| records-10k/records/sort-header@orders | −24% | −28%..−21% | −23% | −24% | −23% | −26% | −25% | 🟢 |
| records-1k/load/paint | −9% | −12%..−6% | −7% | −10% | −9% | −11% | −8% | 🟢 |
| records-plain/records/sort-header@orders30 | −11% | −22%..+1% | −7% | −9% | −19% | −16% | −6% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 323.26 → 323.76 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 319.65 → 323.44 (heap), blinkHeapGrowth -2.31 → -2.57 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 297.82 → 322.62 (heap), blinkHeapGrowth 11.72 → -2.57 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 321.34 → 322.61 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 313.3 → 324.04 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 329.11 → 323.34 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 39.58 → 39.73 (heap), blinkHeapGrowth 2.46 → 2.32 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 39.11 → 39.72 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 38.14 → 39.51 (heap), blinkHeapGrowth 2.46 → 2.32 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 132.77 → 132.44 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 124.8 → 130.76 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 129.01 → 132.61 (heap), blinkHeapGrowth 1.81 → 1.8 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 250.23 → 251.8 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 246.76 → 253.86 (heap), blinkHeapGrowth 1.75 → 1.36 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 241.24 → 253.83 (heap), blinkHeapGrowth 1.87 → 1.36 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 77.32 → 75.69 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 76 → 75 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 74.76 → 75.31 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 246.55 → 247.08 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 245.61 → 247.26 (heap), blinkHeapGrowth -3.01 → -3.28 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 261.57 → 246.99 (heap), blinkHeapGrowth -3.01 → -3.28 (heap)
- records-10k/records/last@orders (1D): jsHeapGrowth 482.53 → 483.46 (heap), blinkHeapGrowth 32.81 → 32.22 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 482.6 → 483.26 (heap), blinkHeapGrowth 78.99 → 39.88 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 480.84 → 483.71 (heap), blinkHeapGrowth 42.46 → 22.46 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 155.31 → 155.09 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 156.78 → 156.31 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 157.5 → 158.71 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 463.04 → 465.42 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 465.31 → 464.45 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 463.58 → 466.1 (heap), blinkHeapGrowth 30.63 → 26.15 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 101.41 → 101.54 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 101.45 → 101.64 (heap), blinkHeapGrowth 17.9 → 17.89 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 95.69 → 101.59 (heap), blinkHeapGrowth 17.9 → 17.89 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 128.64 → 128.53 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 126.41 → 128.5 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 123.15 → 124.74 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 141.99 → 143.77 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 141.33 → 143.97 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 136.34 → 142.04 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 115.95 → 115.34 (heap), blinkHeapGrowth 16.82 → 16.81 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 112.59 → 114.77 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 111.11 → 114.93 (heap), blinkHeapGrowth 16.81 → 16.82 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 123.14 → 120.02 (heap), blinkHeapGrowth 11.61 → 22.23 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 120.5 → 125.18 (heap), blinkHeapGrowth 11.66 → 11.82 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 118.59 → 125.04 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 103.2 → 99.17 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.95 → 101 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 98.34 → 102.48 (heap)

Δ = today / build − 1.
