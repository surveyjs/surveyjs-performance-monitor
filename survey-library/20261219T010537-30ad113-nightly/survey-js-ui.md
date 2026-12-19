# survey-library · survey-js-ui · 19.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50422776518

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 476 | 0% | 0% | 🟢 **−12%** |
| complexLogic/answer/first | 220 | −3% | −2% | 🟢 **−40%** |
| complexLogic/answer/type | 319 | −4% | −4% | 🟢 **−26%** |
| complexLogic/load/paint | 2182 | 0% | 0% | 🟢 **−15%** |
| expressions/load/paint | 3608 | −3% | 0% | −3% |
| large/load/paint | 901 | 0% | 0% | −3% |
| manyPages/load/paint | 514 | 0% | −1% | +4% |
| manyPages/pages/locale | 79.9 | 0% | −3% | 0% |
| manyPages/pages/next10 | 280 | +1% | −2% | +1% |
| records-10k/load/paint | 1090 | −3% | −3% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 253 | −5% | −1% | 🟢 **−19%** |
| records-10k/records/edit-cell@orders | 416 | −4% | −5% | 🟢 **−22%** |
| records-10k/records/filter-set@orders | 539 | −5% | −5% | 🟢 **−12%** |
| records-10k/records/last@orders | 303 | −5% | −7% | 🟢 **−20%** |
| records-10k/records/next@orders | 241 | −4% | −8% | 🟢 **−22%** |
| records-10k/records/sort-header@orders | 357 | −5% | −4% | 🟢 **−22%** |
| records-1k/load/paint | 783 | −4% | −3% | −8% |
| records-1k/records/next@ordersPanel | 84.8 | −3% | −2% | +3% |
| records-plain/records/next@panelsPaged | 49.7 | −2% | −1% | +3% |
| records-plain/records/sort-1@panels30 | 97.4 | +1% | −1% | +1% |
| records-plain/records/sort-1@panelsPaged | 91.7 | 0% | +2% | +7% |
| records-plain/records/sort-header@orders30 | 72.9 | 🟢 **−13%** | 🟢 **−13%** | 🟢 **−15%** |
| records-plain/records/sort-header@ordersPaged | 66.4 | −5% | −8% | −7% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 481.66 | 486.51 | 487.03 | 🔴 **270.31** |
| records-10k/records/next@orders | blinkHeapGrowth | 11.04 | 29.11 | 30.23 | 🟢 **46.67** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **341** |
|  | nodeGrowth | 0 | = | = | 🟢 **489** |
|  | jsHeapGrowth | 465.54 | 458.96 | 463.86 | 🟢 **2473.63** |
|  | blinkHeapGrowth | 22.3 | = | = | 🟢 **311.56** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −13% | −16%..−10% | −13% | −14% | −12% | −11% | −15% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −13% | −14%..−12% | −14% | −13% | −13% | −13% | −12% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−11% | −13% | −13% | −12% | −12% | −12% | 🟢 |
| complexLogic/answer/first | −40% | −43%..−39% | −40% | −41% | −41% | −41% | −42% | 🟢 |
| complexLogic/answer/type | −26% | −32%..−20% | −28% | −29% | −23% | −28% | −23% | 🟢 |
| complexLogic/load/paint | −15% | −17%..−14% | −15% | −15% | −14% | −16% | −16% | 🟢 |
| records-10k/load/paint | −16% | −17%..−14% | −16% | −15% | −16% | −17% | −16% | 🟢 |
| records-10k/records/add-row@orders | −19% | −24%..−10% | −19% | −13% | −17% | −17% | −22% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −26%..−17% | −21% | −22% | −20% | −20% | −24% | 🟢 |
| records-10k/records/filter-set@orders | −12% | −15%..−9% | −11% | −12% | −11% | −15% | −12% | 🟢 |
| records-10k/records/last@orders | −20% | −24%..−14% | −15% | −21% | −20% | −19% | −19% | 🟢 |
| records-10k/records/next@orders | −22% | −25%..−18% | −19% | −21% | −22% | −22% | −23% | 🟢 |
| records-10k/records/sort-header@orders | −22% | −25%..−19% | −20% | −24% | −22% | −21% | −22% | 🟢 |
| records-plain/records/sort-header@orders30 | −15% | −17%..−13% | −14% | −16% | −15% | −14% | −16% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 319.5 → 319.93 (heap), blinkHeapGrowth 11.03 → 10.89 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 320.81 → 321.14 (heap), blinkHeapGrowth 9.75 → 10.95 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 359.58 → 324.06 (heap), blinkHeapGrowth -2.32 → 10.95 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 314.4 → 312.11 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 310.5 → 316.37 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 308.5 → 314.28 (heap), blinkHeapGrowth -20.99 → -2.31 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 38.96 → 38.78 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 38.09 → 38.95 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 38.71 → 38.77 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 126.64 → 126.23 (heap), blinkHeapGrowth 1.78 → -41.09 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 128.19 → 128.25 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 138.77 → 125.52 (heap), blinkHeapGrowth 1.78 → 1.81 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 242.06 → 246.95 (heap), blinkHeapGrowth 1.75 → 1.74 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 243.91 → 246.23 (heap), blinkHeapGrowth 2.36 → 59.17 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 259.62 → 245.3 (heap), blinkHeapGrowth 1.88 → 1.75 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 72.62 → 77.17 (heap), blinkHeapGrowth -24.66 → -25.38 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 72.94 → 73.79 (heap), blinkHeapGrowth -31.99 → -24.49 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), jsHeapGrowth 83.79 → 77.72 (heap), blinkHeapGrowth -28.99 → -24.66 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 253.34 → 245.91 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 256.53 → 246.19 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 262.34 → 245.85 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.46 → 38.3 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 156.05 → 156.16 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 156.79 → 156.54 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 151.24 → 157.67 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 125.24 → 122.52 (heap), blinkHeapGrowth 60.05 → 26.18 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 125.87 → 123.05 (heap), blinkHeapGrowth 60.44 → 60.87 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 108.05 → 122.98 (heap), blinkHeapGrowth 44.38 → 61.5 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 111.62 → 108.55 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 108.2 → 107.92 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 100.87 → 108.24 (heap), blinkHeapGrowth 12.61 → 12.67 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 109.1 → 107.49 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 108.72 → 107.28 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 103.95 → 107.59 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 131.68 → 131.11 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 133.11 → 127.73 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 118.64 → 130.86 (heap), blinkHeapGrowth 19.82 → 19.83 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 124.2 → 119.94 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 124.51 → 120.16 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 108.83 → 120.27 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 99.89 → 105.34 (heap), blinkHeapGrowth 10.39 → 10.2 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 101.8 → 105.19 (heap), blinkHeapGrowth 10.39 → 10.2 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 90.53 → 104.98 (heap), blinkHeapGrowth 10.32 → 10.16 (heap)

Δ = today / build − 1.
