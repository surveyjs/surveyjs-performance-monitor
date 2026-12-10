# survey-library · survey-js-ui · 10.12.2026 01:12 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48446444618

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 361 | 0% | +1% | 🟢 **−12%** |
| complexLogic/answer/first | 164 | +2% | +1% | 🟢 **−33%** |
| complexLogic/answer/type | 466 | −1% | 0% | 🟢 **−13%** |
| complexLogic/load/paint | 2643 | 0% | −2% | −6% |
| expressions/load/paint | 3726 | +1% | 0% | −3% |
| large/load/paint | 558 | 0% | +1% | 🟢 **−11%** |
| manyPages/load/paint | 867 | 0% | 0% | −2% |
| manyPages/pages/locale | 53.7 | 0% | 0% | −3% |
| manyPages/pages/next10 | 234 | −2% | −8% | −2% |
| records-10k/load/paint | 1097 | +1% | 🟢 **−16%** | 🟢 **−38%** |
| records-10k/records/add-row@orders | 247 | 0% | 🟢 **−13%** | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 343 | 0% | 🟢 **−15%** | 🟢 **−16%** |
| records-10k/records/filter-set@orders | 465 | 0% | −8% | −7% |
| records-10k/records/last@orders | 211 | 0% | 🟢 **−19%** | 🟢 **−17%** |
| records-10k/records/next@orders | 340 | +1% | 🟢 **−21%** | 🟢 **−16%** |
| records-10k/records/sort-header@orders | 336 | 0% | 🟢 **−19%** | 🟢 **−18%** |
| records-1k/load/paint | 716 | 0% | −3% | −8% |
| records-1k/records/next@ordersPanel | 48.6 | −5% | −1% | +5% |
| records-plain/records/next@panelsPaged | 51.7 | −1% | +2% | +5% |
| records-plain/records/sort-1@panels30 | 113 | 0% | +2% | 0% |
| records-plain/records/sort-1@panelsPaged | 95.3 | +1% | +1% | +12% |
| records-plain/records/sort-header@orders30 | 89 | 0% | −1% | 0% |
| records-plain/records/sort-header@ordersPaged | 46.7 | +2% | +1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 487.59 | 488.66 | 483.24 | 🔴 **268.71** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **341** |
|  | nodeGrowth | 0 | = | = | 🟢 **489** |
|  | jsHeapGrowth | 463.1 | 463.88 | 462.22 | 🟢 **2437.64** |
|  | blinkHeapGrowth | 22.3 | = | 26.46 | 🟢 **311.67** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −16% | −19%..−14% | −17% | −19% | −16% | −16% | −16% | 🟢 |
| records-10k/records/add-row@orders | −13% | −17%..−8% | −14% | −10% | −11% | −14% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −15% | −18%..−11% | −12% | −15% | −15% | −17% | −14% | 🟢 |
| records-10k/records/last@orders | −19% | −22%..−15% | −17% | −21% | −18% | −19% | −17% | 🟢 |
| records-10k/records/next@orders | −21% | −26%..−19% | −23% | −21% | −22% | −25% | −21% | 🟢 |
| records-10k/records/sort-header@orders | −19% | −26%..−11% | −15% | −22% | −22% | −14% | −20% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −15%..−9% | −13% | −13% | −10% | −11% | −12% | 🟢 |
| complexLogic/answer/first | −33% | −38%..−28% | −35% | −32% | −30% | −32% | −35% | 🟢 |
| complexLogic/answer/type | −13% | −15%..−12% | −13% | −13% | −14% | −12% | −14% | 🟢 |
| large/load/paint | −11% | −15%..−6% | −13% | −9% | −13% | −10% | −8% | 🟢 |
| records-10k/load/paint | −38% | −40%..−37% | −39% | −38% | −38% | −39% | −38% | 🟢 |
| records-10k/records/add-row@orders | −17% | −22%..−12% | −13% | −19% | −16% | −17% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −16% | −19%..−13% | −14% | −16% | −15% | −18% | −16% | 🟢 |
| records-10k/records/last@orders | −17% | −22%..−10% | −19% | −19% | −17% | −13% | −13% | 🟢 |
| records-10k/records/next@orders | −16% | −19%..−14% | −16% | −16% | −18% | −15% | −16% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −22%..−12% | −19% | −17% | −13% | −18% | −18% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 304.8 → 303.18 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 322.5 → 301.95 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 334.55 → 300.27 (heap), blinkHeapGrowth -2.15 → -2.29 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 293.12 → 292.71 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 295.46 → 292.71 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 288.67 → 294.8 (heap), blinkHeapGrowth -2.15 → -2.29 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 38.21 → 38.44 (heap), blinkHeapGrowth 2.16 → 2.46 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 38.02 → 38.26 (heap), blinkHeapGrowth 2.31 → 2.32 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 39.29 → 38.1 (heap), blinkHeapGrowth 2.46 → 2.16 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 116.76 → 116.97 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 115.81 → 114.71 (heap), blinkHeapGrowth 0.66 → -0.25 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 118.75 → 114.43 (heap), blinkHeapGrowth 0.66 → 0.67 (heap)
- records-10k/load/paint (7D): expressionRuns 80912 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 244.64 → 244.31 (heap)
- records-10k/records/add-row@orders (7D): expressionRuns 20529 → 20129 (work), jsHeapGrowth 246.11 → 243.63 (heap), blinkHeapGrowth 1.76 → 1.75 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 253.26 → 244.83 (heap), blinkHeapGrowth 1.82 → 1.75 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 75.95 → 76.19 (heap)
- records-10k/records/edit-cell@orders (7D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 71.13 → 74.04 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), jsHeapGrowth 75.45 → 74.49 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 259.94 → 258.24 (heap), blinkHeapGrowth 1.2 → 1.45 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 258.06 → 259.13 (heap), blinkHeapGrowth -3.01 → 1.2 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 254.42 → 259.02 (heap), blinkHeapGrowth -2.87 → 1.2 (heap)
- records-10k/records/last@orders (1D): blinkHeapGrowth 38.63 → -4.76 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 42.1 → 38.27 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.1 → 38.27 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 155.89 → 155.21 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 154.73 → 157.1 (heap), blinkHeapGrowth 27.19 → 31.39 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 145.61 → 156.17 (heap), blinkHeapGrowth 27.32 → 31.39 (heap)
- records-1k/load/paint (7D): expressionRuns 8912 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 105.04 → 104.15 (heap), blinkHeapGrowth 17.56 → 17.57 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 100.27 → 104.97 (heap), blinkHeapGrowth 17.52 → 17.5 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 97.7 → 104.84 (heap), blinkHeapGrowth 17.45 → 17.61 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 111.72 → 108.52 (heap), blinkHeapGrowth 12.61 → 12.72 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 106.84 → 111.14 (heap), blinkHeapGrowth 12.72 → 12.61 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 102.13 → 111.7 (heap), blinkHeapGrowth 12.72 → 12.71 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 120.76 → 120.78 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 112.64 → 120.82 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 118.6 → 120.01 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 130.63 → 128.95 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 125.41 → 131.38 (heap), blinkHeapGrowth 19.83 → 19.84 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 116.54 → 136.56 (heap), blinkHeapGrowth 19.83 → 24.31 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 120.7 → 122.53 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 105.63 → 122.76 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 100.16 → 99.62 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 96.53 → 101.37 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 90.02 → 101.33 (heap)

Δ = today / build − 1.
