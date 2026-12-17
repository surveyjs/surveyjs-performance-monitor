# survey-library · survey-js-ui · 17.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49947388445

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 346 | 0% | +1% | 🟢 **−12%** |
| complexLogic/answer/first | 341 | 🔴 **+89%** | 🔴 **+69%** | 🔴 **+15%** |
| complexLogic/answer/type | 262 | 0% | 🟢 **−12%** | 🟢 **−28%** |
| complexLogic/load/paint | 1839 | −1% | 🟢 **−10%** | 🟢 **−14%** |
| expressions/load/paint | 4562 | −1% | 0% | −4% |
| large/load/paint | 749 | 0% | 0% | −9% |
| manyPages/load/paint | 773 | 0% | −1% | −1% |
| manyPages/pages/locale | 82.2 | −1% | +2% | 0% |
| manyPages/pages/next10 | 200 | +3% | 0% | −2% |
| records-10k/load/paint | 1202 | 0% | 0% | 🟢 **−34%** |
| records-10k/records/add-row@orders | 333 | +1% | +1% | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 454 | −1% | 0% | 🟢 **−17%** |
| records-10k/records/filter-set@orders | 584 | +1% | +1% | −9% |
| records-10k/records/last@orders | 303 | +2% | +3% | 🟢 **−14%** |
| records-10k/records/next@orders | 195 | −1% | −1% | −10% |
| records-10k/records/sort-header@orders | 212 | +2% | +1% | 🟢 **−17%** |
| records-1k/load/paint | 705 | 0% | 0% | −8% |
| records-1k/records/next@ordersPanel | 93.1 | 0% | +2% | +5% |
| records-plain/records/next@panelsPaged | 47 | 0% | 0% | +4% |
| records-plain/records/sort-1@panels30 | 102 | 0% | +1% | +1% |
| records-plain/records/sort-1@panelsPaged | 72.6 | +2% | −1% | +4% |
| records-plain/records/sort-header@orders30 | 179 | 0% | +1% | −1% |
| records-plain/records/sort-header@ordersPaged | 79.4 | −2% | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/first | blinkHeapGrowth | 9.79 | -2.29 | 18.97 | 🔴 **-29.6** |
| records-10k/records/last@orders | jsHeapGrowth | 485.76 | 488.57 | 492.38 | 🔴 **263.36** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **341** |
|  | nodeGrowth | 0 | = | = | 🟢 **489** |
|  | jsHeapGrowth | 461.4 | 463.91 | 463.66 | 🟢 **2467.98** |
|  | blinkHeapGrowth | 26.51 | = | 26.87 | 🟢 **315.73** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | +89% | +82%..+102% | +90% | +98% | +88% | +95% | +87% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | +69% | +62%..+79% | +73% | +73% | +64% | +67% | +74% | 🟢 |
| complexLogic/answer/type | −12% | −14%..−10% | −12% | −11% | −11% | −12% | −14% | 🟢 |
| complexLogic/load/paint | −10% | −12%..−8% | −10% | −11% | −9% | −10% | −11% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−12% | −12% | −12% | −12% | −12% | −13% | 🟢 |
| complexLogic/answer/first | +15% | +11%..+20% | +14% | +14% | +17% | +18% | +14% | 🟢 |
| complexLogic/answer/type | −28% | −32%..−23% | −28% | −27% | −31% | −26% | −26% | 🟢 |
| complexLogic/load/paint | −14% | −17%..−12% | −15% | −15% | −13% | −16% | −14% | 🟢 |
| records-10k/load/paint | −34% | −36%..−32% | −33% | −36% | −33% | −34% | −34% | 🟢 |
| records-10k/records/add-row@orders | −17% | −21%..−11% | −14% | −13% | −19% | −18% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −20%..−14% | −16% | −18% | −18% | −17% | −14% | 🟢 |
| records-10k/records/last@orders | −14% | −26%..−3% | −9% | −16% | −11% | −16% | −23% | 🟢 |
| records-10k/records/next@orders | −10% | −23%..−3% | −10% | −18% | −11% | −8% | −18% | 🔴 |
| records-10k/records/sort-header@orders | −17% | −23%..−12% | −22% | −17% | −19% | −15% | −15% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 317.28 → 315.84 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 304.31 → 315.38 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 344.13 → 314.88 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 315.91 → 317.34 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 296.77 → 315.64 (heap), blinkHeapGrowth -2.29 → -2.31 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 307.26 → 313.57 (heap), blinkHeapGrowth -2.15 → -2.31 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 39.51 → 39.27 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 38.74 → 39.42 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 39.24 → 39.47 (heap), blinkHeapGrowth 2.46 → 2.43 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 103.05 → 102.89 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 102.72 → 103.21 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 106.94 → 104.36 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 245.4 → 242.14 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 245.27 → 242.72 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 262.31 → 243.18 (heap), blinkHeapGrowth 2.51 → 2.36 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 71.73 → 72.93 (heap), blinkHeapGrowth -24.92 → -24.9 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 75.72 → 72.87 (heap), blinkHeapGrowth -32.04 → -24.93 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), jsHeapGrowth 82.78 → 71.3 (heap), blinkHeapGrowth -37.67 → -24.93 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 257.97 → 253.39 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 257.19 → 253.76 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 257.32 → 253.99 (heap), blinkHeapGrowth -2.87 → -3.01 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.46 → 79.49 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 157.7 → 154.92 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 161.3 → 154.69 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 144.28 → 156.89 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 126.04 → 124.81 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 125.66 → 124.99 (heap), blinkHeapGrowth 59.49 → 26.18 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 113.05 → 125.66 (heap), blinkHeapGrowth 48.88 → 59.98 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 112.17 → 110.67 (heap), blinkHeapGrowth -12.77 → -12.66 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 111.55 → 110.18 (heap), blinkHeapGrowth -20.42 → -12.8 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 101.18 → 111.45 (heap), blinkHeapGrowth 12.5 → -12.19 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 108.52 → 108.85 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 121.19 → 121.06 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 118.42 → 122.02 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 112.77 → 111.19 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 112.14 → 112.42 (heap), blinkHeapGrowth 16.81 → 16.8 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 101.86 → 112.63 (heap), blinkHeapGrowth 16.82 → 16.81 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 157.54 → 158.48 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 164.73 → 164.82 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 141.17 → 163.72 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 99.51 → 101.36 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 98.14 → 101.78 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 90.3 → 98.65 (heap)

Δ = today / build − 1.
