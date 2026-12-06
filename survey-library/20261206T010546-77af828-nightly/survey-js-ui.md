# survey-library · survey-js-ui · 06.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47591252932

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 359 | = today | 🟢 **−11%** | 🟢 **−13%** |
| complexLogic/answer/first | 163 | = today | 🟢 **−30%** | 🟢 **−32%** |
| complexLogic/answer/type | 283 | = today | 🟢 **−18%** | 🟢 **−16%** |
| complexLogic/load/paint | 1459 | = today | −6% | −6% |
| expressions/load/paint | 4094 | = today | +1% | −8% |
| large/load/paint | 739 | = today | 0% | 🟢 **−12%** |
| manyPages/load/paint | 480 | = today | +1% | −2% |
| manyPages/pages/locale | 58.9 | = today | +2% | −3% |
| manyPages/pages/next10 | 341 | = today | −1% | −2% |
| records-10k/load/paint | 1227 | = today | −7% | 🟢 **−32%** |
| records-10k/records/add-row@orders | 298 | = today | −4% | −1% |
| records-10k/records/edit-cell@orders | 299 | = today | −6% | −1% |
| records-10k/records/filter-set@orders | 707 | = today | −1% | 0% |
| records-10k/records/last@orders | 245 | = today | 0% | +2% |
| records-10k/records/next@orders | 240 | = today | −1% | +1% |
| records-10k/records/sort-header@orders | 259 | = today | −3% | −1% |
| records-1k/load/paint | 721 | = today | −2% | −8% |
| records-1k/records/next@ordersPanel | 91.1 | = today | +2% | 🟢 **−72%** |
| records-plain/records/next@panelsPaged | 51.3 | = today | 0% | 🟢 **−72%** |
| records-plain/records/sort-1@panels30 | 107 | = today | −3% | 🟢 **−76%** |
| records-plain/records/sort-1@panelsPaged | 47.7 | = today | +2% | 🟢 **−73%** |
| records-plain/records/sort-header@orders30 | 92.6 | = today | −1% | −2% |
| records-plain/records/sort-header@ordersPaged | 59.4 | = today | −3% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 491.74 | — | 483.17 | 🔴 **272.67** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | — | = | 🟢 **341** |
|  | nodeGrowth | 0 | — | = | 🟢 **489** |
|  | jsHeapGrowth | 465.08500000000004 | — | 462.2 | 🟢 **2438.77** |
|  | blinkHeapGrowth | 30.45 | — | = | 🟢 **305.8** |
| records-1k/records/next@ordersPanel | jsHeapGrowth | 128.17000000000002 | — | 119.78 | 🟢 **239.7** |
|  | blinkHeapGrowth | 61.11 | — | 61.45 | 🔴 **5.15** |
| records-plain/records/next@panelsPaged | jsHeapGrowth | 110.47 | — | 108.11 | 🟢 **250.94** |
| records-plain/records/sort-1@panels30 | jsHeapGrowth | 120.27000000000001 | — | 117.16 | 🟢 **238.92** |
|  | blinkHeapGrowth | 43.3 | — | = | 🔴 **1.93** |
| records-plain/records/sort-1@panelsPaged | jsHeapGrowth | 111.01 | — | 110.46 | 🟢 **251.25** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −14%..−7% | −9% | −9% | −13% | −11% | −10% | 🟢 |
| complexLogic/answer/first | −30% | −32%..−26% | −28% | −29% | −30% | −28% | −32% | 🟢 |
| complexLogic/answer/type | −18% | −19%..−15% | −18% | −17% | −18% | −15% | −17% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −14%..−12% | −13% | −13% | −13% | −13% | −12% | 🟢 |
| complexLogic/answer/first | −32% | −34%..−29% | −32% | −31% | −32% | −33% | −30% | 🟢 |
| complexLogic/answer/type | −16% | −20%..−13% | −17% | −15% | −19% | −17% | −15% | 🟢 |
| large/load/paint | −12% | −13%..−10% | −10% | −12% | −11% | −12% | −13% | 🟢 |
| records-10k/load/paint | −32% | −33%..−32% | −32% | −32% | −33% | −33% | −32% | 🟢 |
| records-1k/records/next@ordersPanel | −72% | −73%..−70% | −72% | −71% | −72% | −72% | −71% | 🟢 |
| records-plain/records/next@panelsPaged | −72% | −74%..−70% | −71% | −73% | −74% | −72% | −72% | 🟢 |
| records-plain/records/sort-1@panels30 | −76% | −76%..−75% | −75% | −75% | −76% | −76% | −76% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −73% | −73%..−71% | −73% | −73% | −73% | −72% | −72% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 296.42 → 303.07 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 350.78 → 305.12 (heap), blinkHeapGrowth -2.15 → -2.29 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 333.69 → 296.81 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 282.95 → 296.77 (heap), blinkHeapGrowth -2.15 → -2.29 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (7D): jsHeapGrowth 38.65 → 38.64 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 40.73 → 38.18 (heap), blinkHeapGrowth 2.46 → 2.32 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 129.13 → 130.06 (heap), blinkHeapGrowth -16.99 → -13.41 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 140.67 → 130.53 (heap), blinkHeapGrowth 6.35 → -22.67 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 239.48 → 238.75 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 258.16 → 239.82 (heap), blinkHeapGrowth 1.82 → 2.25 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 72.1 → 70.38 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), jsHeapGrowth 77.58 → 69.59 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 261.5 → 258 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 250.92 → 258.09 (heap), blinkHeapGrowth -2.86 → -2.75 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.46 → 42.42 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 156.13 → 164.53 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 160.24 → 162.12 (heap)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 94 → 1 (render), recalcStyleCount 94 → 1 (render)
- records-plain/records/next@panelsPaged (7D): blinkHeapGrowth 12.72 → 12.71 (heap)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 104 → 1 (render), recalcStyleCount 104 → 1 (render), blinkHeapGrowth 2.71 → 12.71 (heap)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 181 → 1 (render), recalcStyleCount 181 → 1 (render)
- records-plain/records/sort-1@panelsPaged (7D): blinkHeapGrowth -1.46 → -3.23 (heap)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 94 → 1 (render), recalcStyleCount 94 → 1 (render), blinkHeapGrowth 3.52 → 16.52 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 116.45 → 121.9 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 115.78 → 122.73 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 97.88 → 97.68 (heap), blinkHeapGrowth -18.11 → 10.05 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 95.58 → 98.21 (heap), blinkHeapGrowth -15.77 → 9.94 (heap)

Δ = today / build − 1.
