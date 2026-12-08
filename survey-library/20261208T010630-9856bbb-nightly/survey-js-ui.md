# survey-library · survey-js-ui · 08.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47959664207

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 592 | 0% | 0% | 🟢 **−14%** |
| complexLogic/answer/first | 157 | −1% | 🟢 **−29%** | 🟢 **−30%** |
| complexLogic/answer/type | 522 | −1% | 🟢 **−12%** | 🟢 **−14%** |
| complexLogic/load/paint | 1478 | +2% | −6% | −5% |
| expressions/load/paint | 3787 | 0% | +1% | −3% |
| large/load/paint | 1011 | 0% | 0% | 🟢 **−13%** |
| manyPages/load/paint | 756 | 0% | +1% | −4% |
| manyPages/pages/locale | 56.5 | 0% | −1% | −3% |
| manyPages/pages/next10 | 214 | 0% | +2% | −3% |
| records-10k/load/paint | 1586 | 🟢 **−10%** | 🟢 **−17%** | 🟢 **−38%** |
| records-10k/records/add-row@orders | 328 | 🟢 **−16%** | 🟢 **−20%** | 🟢 **−18%** |
| records-10k/records/edit-cell@orders | 243 | 🟢 **−14%** | 🟢 **−20%** | 🟢 **−20%** |
| records-10k/records/filter-set@orders | 731 | −8% | −9% | 🟢 **−10%** |
| records-10k/records/last@orders | 195 | 🟢 **−20%** | 🟢 **−22%** | 🟢 **−18%** |
| records-10k/records/next@orders | 328 | 🟢 **−20%** | 🟢 **−21%** | 🟢 **−18%** |
| records-10k/records/sort-header@orders | 290 | 🟢 **−17%** | 🟢 **−20%** | 🟢 **−21%** |
| records-1k/load/paint | 701 | −2% | −4% | 🟢 **−11%** |
| records-1k/records/next@ordersPanel | 49.6 | +1% | −1% | 🟢 **−76%** |
| records-plain/records/next@panelsPaged | 63.9 | −2% | +2% | 🟢 **−68%** |
| records-plain/records/sort-1@panels30 | 168 | 0% | +1% | 🟢 **−76%** |
| records-plain/records/sort-1@panelsPaged | 89.7 | +1% | 0% | 🟢 **−67%** |
| records-plain/records/sort-header@orders30 | 99 | 0% | −3% | −2% |
| records-plain/records/sort-header@ordersPaged | 44.4 | −1% | +2% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 490.02 | 492.74 | 484.74 | 🔴 **271.01** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **341** |
|  | nodeGrowth | 0 | = | = | 🟢 **489** |
|  | jsHeapGrowth | 463.38 | 463.54 | 467.95 | 🟢 **2439.69** |
|  | blinkHeapGrowth | 30.67 | 26.46 | 26.46 | 🟢 **311.7** |
| records-1k/records/next@ordersPanel | jsHeapGrowth | 104.8 | 103.87 | 98.2 | 🟢 **234.88** |
| records-plain/records/next@panelsPaged | jsHeapGrowth | 112.21 | 111.24 | 107.89 | 🟢 **250.26** |
| records-plain/records/sort-1@panels30 | jsHeapGrowth | 141 | 139.27 | 137.06 | 🟢 **237.47** |
|  | blinkHeapGrowth | 39.02 | 39.03 | 39.11 | 🔴 **-1.45** |
| records-plain/records/sort-1@panelsPaged | jsHeapGrowth | 130.75 | 127.46 | 126.66 | 🟢 **248.58** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −10% | −12%..−8% | −9% | −10% | −9% | −11% | −11% | 🟢 |
| records-10k/records/add-row@orders | −16% | −22%..−9% | −15% | −12% | −18% | −19% | −13% | 🟢 |
| records-10k/records/edit-cell@orders | −14% | −19%..−8% | −9% | −16% | −15% | −14% | −13% | 🟢 |
| records-10k/records/last@orders | −20% | −30%..−12% | −21% | −17% | −29% | −20% | −20% | 🟢 |
| records-10k/records/next@orders | −20% | −21%..−18% | −19% | −20% | −19% | −19% | −21% | 🟢 |
| records-10k/records/sort-header@orders | −17% | −21%..−15% | −19% | −18% | −15% | −19% | −18% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −29% | −33%..−25% | −29% | −30% | −31% | −28% | −26% | 🟢 |
| complexLogic/answer/type | −12% | −16%..−10% | −11% | −14% | −13% | −12% | −14% | 🟢 |
| records-10k/load/paint | −17% | −18%..−15% | −16% | −17% | −16% | −18% | −17% | 🟢 |
| records-10k/records/add-row@orders | −20% | −22%..−17% | −18% | −20% | −19% | −21% | −21% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −23%..−18% | −21% | −19% | −19% | −20% | −22% | 🟢 |
| records-10k/records/last@orders | −22% | −25%..−17% | −22% | −24% | −20% | −21% | −19% | 🟢 |
| records-10k/records/next@orders | −21% | −23%..−20% | −21% | −21% | −21% | −23% | −21% | 🟢 |
| records-10k/records/sort-header@orders | −20% | −28%..−13% | −20% | −17% | −23% | −26% | −19% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −15%..−12% | −14% | −15% | −14% | −13% | −13% | 🟢 |
| complexLogic/answer/first | −30% | −33%..−26% | −28% | −31% | −28% | −31% | −29% | 🟢 |
| complexLogic/answer/type | −14% | −22%..−5% | −13% | −9% | −12% | −20% | −15% | 🟢 |
| large/load/paint | −13% | −13%..−12% | −13% | −13% | −13% | −12% | −12% | 🟢 |
| records-10k/load/paint | −38% | −39%..−37% | −39% | −37% | −38% | −38% | −37% | 🟢 |
| records-10k/records/add-row@orders | −18% | −21%..−15% | −19% | −20% | −18% | −18% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −22%..−16% | −20% | −17% | −18% | −20% | −20% | 🟢 |
| records-10k/records/filter-set@orders | −10% | −14%..−8% | −10% | −13% | −10% | −12% | −9% | 🟢 |
| records-10k/records/last@orders | −18% | −25%..−10% | −22% | −21% | −14% | −17% | −15% | 🟢 |
| records-10k/records/next@orders | −18% | −22%..−13% | −16% | −18% | −17% | −21% | −18% | 🟢 |
| records-10k/records/sort-header@orders | −21% | −26%..−13% | −19% | −22% | −23% | −14% | −20% | 🟢 |
| records-1k/load/paint | −11% | −12%..−10% | −11% | −11% | −11% | −11% | −11% | 🟢 |
| records-1k/records/next@ordersPanel | −76% | −76%..−74% | −75% | −75% | −76% | −75% | −76% | 🟢 |
| records-plain/records/next@panelsPaged | −68% | −70%..−68% | −69% | −68% | −69% | −69% | −68% | 🟢 |
| records-plain/records/sort-1@panels30 | −76% | −77%..−75% | −76% | −76% | −76% | −76% | −76% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −67% | −68%..−64% | −67% | −67% | −66% | −65% | −67% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 302.73 → 301.5 (heap)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 293.91 → 302.65 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 349.4 → 301.28 (heap), blinkHeapGrowth -2.15 → -2.29 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 299.9 → 297.11 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 333.41 → 293.94 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 288.95 → 296.18 (heap), blinkHeapGrowth -2.15 → -2.29 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 37.84 → 38.12 (heap), blinkHeapGrowth 2.32 → 2.46 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 38.01 → 38.32 (heap), blinkHeapGrowth 2.46 → 2.32 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 38.86 → 38.45 (heap), blinkHeapGrowth 2.32 → 2.46 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 115.35 → 115.08 (heap), blinkHeapGrowth -0.21 → -0.25 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 104.12 → 116.08 (heap), blinkHeapGrowth -0.09 → -0.25 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 119.85 → 115.91 (heap), blinkHeapGrowth 0.65 → -0.19 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 244.63 → 245.34 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 241.17 → 243.71 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 258.97 → 244.9 (heap), blinkHeapGrowth 2.44 → 2.37 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 70.44 → 69.5 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 74.8 → 70.4 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), jsHeapGrowth 75.54 → 71.37 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 258.66 → 256.56 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 264.28 → 256.42 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 251.36 → 260.08 (heap), blinkHeapGrowth -2.86 → -3 (heap)
- records-10k/records/last@orders (1D): blinkHeapGrowth 42.42 → 42.5 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 42.46 → 42.5 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.42 → 42.5 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 160.69 → 156.13 (heap), blinkHeapGrowth 27.18 → 31.39 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 155.63 → 156.41 (heap), blinkHeapGrowth 27.18 → 31.39 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 161.92 → 156.3 (heap), blinkHeapGrowth 27.32 → 31.39 (heap)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-1k/records/next@ordersPanel (1D): blinkHeapGrowth 17.56 → 17.55 (heap)
- records-1k/records/next@ordersPanel (7D): blinkHeapGrowth 17.51 → 17.66 (heap)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 107 → 1 (render), recalcStyleCount 107 → 1 (render), blinkHeapGrowth 3.79 → 17.51 (heap)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 74 → 1 (render), recalcStyleCount 74 → 1 (render), blinkHeapGrowth 4.49 → 13.05 (heap)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 181 → 1 (render), recalcStyleCount 181 → 1 (render)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 98 → 1 (render), recalcStyleCount 98 → 1 (render), blinkHeapGrowth 5.29 → 19.83 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 122.51 → 122.54 (heap), blinkHeapGrowth 22.23 → 27.19 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 119.68 → 122.8 (heap), blinkHeapGrowth 11.01 → 22.23 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 116.41 → 121.65 (heap), blinkHeapGrowth 19.19 → 22.5 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 99.11 → 100.82 (heap), blinkHeapGrowth 9.86 → 9.57 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 96.6 → 100.75 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 96.17 → 99.76 (heap)

Δ = today / build − 1.
