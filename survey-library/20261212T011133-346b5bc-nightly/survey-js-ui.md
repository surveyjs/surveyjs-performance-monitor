# survey-library · survey-js-ui · 12.12.2026 01:11 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48911106080

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 357 | +1% | 0% | 🟢 **−12%** |
| complexLogic/answer/first | 236 | −7% | −8% | 🟢 **−39%** |
| complexLogic/answer/type | 279 | 🟢 **−14%** | 🟢 **−15%** | 🟢 **−29%** |
| complexLogic/load/paint | 1411 | −5% | −9% | 🟢 **−16%** |
| expressions/load/paint | 3672 | +1% | 0% | −3% |
| large/load/paint | 953 | +1% | +1% | 🟢 **−11%** |
| manyPages/load/paint | 485 | −1% | 0% | −2% |
| manyPages/pages/locale | 54.8 | −2% | −1% | 0% |
| manyPages/pages/next10 | 347 | −1% | +1% | −1% |
| records-10k/load/paint | 1108 | +1% | −9% | 🟢 **−37%** |
| records-10k/records/add-row@orders | 390 | +1% | 🟢 **−15%** | 🟢 **−14%** |
| records-10k/records/edit-cell@orders | 239 | +2% | 🟢 **−14%** | 🟢 **−17%** |
| records-10k/records/filter-set@orders | 560 | +1% | −7% | −8% |
| records-10k/records/last@orders | 207 | +1% | 🟢 **−18%** | 🟢 **−16%** |
| records-10k/records/next@orders | 269 | +1% | 🟢 **−19%** | 🟢 **−14%** |
| records-10k/records/sort-header@orders | 331 | 0% | 🟢 **−18%** | 🟢 **−17%** |
| records-1k/load/paint | 955 | 0% | −4% | 🟢 **−9%** |
| records-1k/records/next@ordersPanel | 66.7 | +2% | +4% | +3% |
| records-plain/records/next@panelsPaged | 54.4 | −1% | −3% | +3% |
| records-plain/records/sort-1@panels30 | 103 | −1% | −1% | −2% |
| records-plain/records/sort-1@panelsPaged | 54.3 | +1% | +5% | +9% |
| records-plain/records/sort-header@orders30 | 99.9 | +1% | 0% | 0% |
| records-plain/records/sort-header@ordersPaged | 60.5 | +1% | −2% | +4% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 488.54 | 488.43 | 492.48 | 🔴 **264.82** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **341** |
|  | nodeGrowth | 0 | = | = | 🟢 **489** |
|  | jsHeapGrowth | 462.91 | 461.34 | 464.61 | 🟢 **2438.17** |
|  | blinkHeapGrowth | 22.3 | = | 26.06 | 🟢 **311.7** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −14% | −18%..−11% | −17% | −14% | −14% | −16% | −13% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −15% | −19%..−10% | −17% | −15% | −16% | −13% | −12% | 🟢 |
| records-10k/records/add-row@orders | −15% | −19%..−10% | −13% | −14% | −13% | −18% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −14% | −18%..−11% | −15% | −14% | −14% | −17% | −12% | 🟢 |
| records-10k/records/last@orders | −18% | −21%..−14% | −18% | −17% | −15% | −20% | −18% | 🟢 |
| records-10k/records/next@orders | −19% | −22%..−15% | −16% | −20% | −20% | −19% | −18% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −22%..−13% | −20% | −20% | −15% | −17% | −16% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −16%..−8% | −11% | −11% | −14% | −14% | −11% | 🟢 |
| complexLogic/answer/first | −39% | −41%..−37% | −38% | −40% | −38% | −40% | −39% | 🟢 |
| complexLogic/answer/type | −29% | −33%..−26% | −29% | −32% | −29% | −29% | −29% | 🟢 |
| complexLogic/load/paint | −16% | −17%..−14% | −16% | −16% | −15% | −15% | −14% | 🟢 |
| large/load/paint | −11% | −12%..−9% | −11% | −11% | −10% | −10% | −11% | 🟢 |
| records-10k/load/paint | −37% | −38%..−37% | −37% | −38% | −38% | −38% | −37% | 🟢 |
| records-10k/records/add-row@orders | −14% | −18%..−11% | −14% | −13% | −17% | −14% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −20%..−15% | −16% | −17% | −17% | −19% | −17% | 🟢 |
| records-10k/records/last@orders | −16% | −19%..−12% | −15% | −14% | −17% | −13% | −17% | 🟢 |
| records-10k/records/next@orders | −14% | −21%..−10% | −15% | −17% | −16% | −11% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −17% | −20%..−15% | −16% | −19% | −18% | −17% | −17% | 🟢 |
| records-1k/load/paint | −9% | −11%..−8% | −9% | −8% | −10% | −9% | −11% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 304.18 → 318.93 (heap), blinkHeapGrowth 32.31 → 7.52 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 303.31 → 318.62 (heap), blinkHeapGrowth -2.29 → 10.94 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 345.71 → 319.95 (heap), blinkHeapGrowth -2.18 → 7.3 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 292.39 → 314.05 (heap), blinkHeapGrowth -2.29 → -2.31 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 300.36 → 313.5 (heap), blinkHeapGrowth -2.29 → -2.31 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 305.04 → 316.51 (heap), blinkHeapGrowth -23.1 → -2.31 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 37.93 → 38.19 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 38.62 → 38.04 (heap), blinkHeapGrowth 2.16 → 2.32 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 38.26 → 37.91 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 128.22 → 130.24 (heap), blinkHeapGrowth -16.25 → -15.73 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 128.96 → 130.49 (heap), blinkHeapGrowth -16.79 → -16.55 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 139.26 → 129.58 (heap), blinkHeapGrowth -2.22 → -12.76 (heap)
- records-10k/load/paint (1D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 244.86 → 245.46 (heap), blinkHeapGrowth 2.36 → 2.35 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 244.44 → 244.15 (heap), blinkHeapGrowth 1.39 → 2.35 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 259.84 → 244.79 (heap), blinkHeapGrowth 1.89 → 2.35 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 66.36 → 67.32 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 73 → 67.86 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), jsHeapGrowth 83.72 → 70.16 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 258.12 → 256.27 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 259.01 → 257.49 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 256.34 → 256.72 (heap), blinkHeapGrowth -2.87 → -3.01 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 42.1 → 38.7 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.46 → 38.34 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 157.14 → 159.85 (heap), blinkHeapGrowth 26.94 → 49.01 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 163.16 → 157.53 (heap), blinkHeapGrowth 31.39 → 48.07 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 145.23 → 156.98 (heap), blinkHeapGrowth 31.39 → 28.66 (heap)
- records-1k/load/paint (1D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 105.16 → 105.14 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 103.77 → 105.39 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 97.64 → 104.82 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 112.09 → 112.3 (heap), blinkHeapGrowth 12.83 → 12.82 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 112.22 → 111.56 (heap), blinkHeapGrowth 12.83 → 12.72 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 102.62 → 111.69 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 119.71 → 120.92 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 120.62 → 119.96 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 119.65 → 120.82 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 110.57 → 113.3 (heap), blinkHeapGrowth 16.37 → 16.36 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 111.09 → 112.29 (heap), blinkHeapGrowth 16.47 → 16.36 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 102.98 → 112.62 (heap), blinkHeapGrowth 16.37 → 16.36 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 119.74 → 124.41 (heap), blinkHeapGrowth 13.23 → 12.16 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 122.22 → 122.67 (heap), blinkHeapGrowth 22.23 → 11.41 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 106.88 → 124.09 (heap), blinkHeapGrowth 11.95 → 12.02 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 99.91 → 101.37 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 99 → 100.39 (heap), blinkHeapGrowth 10.01 → 10.05 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 89.41 → 102.03 (heap), blinkHeapGrowth 9.94 → 10.05 (heap)

Δ = today / build − 1.
