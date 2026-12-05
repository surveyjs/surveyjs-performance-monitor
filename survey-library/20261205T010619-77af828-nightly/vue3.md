# survey-library · vue3 · 05.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47459073022

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 403 | 0% | 🟢 **−12%** | 🟢 **−10%** |
| complexLogic/answer/type | 438 | 0% | 🟢 **−16%** | 🟢 **−11%** |
| complexLogic/load/paint | 2065 | 0% | −6% | −7% |
| expressions/load/paint | 3729 | 0% | 0% | −4% |
| large/load/paint | 544 | −1% | +1% | 🟢 **−9%** |
| manyPages/load/paint | 896 | 0% | +2% | −1% |
| manyPages/pages/next10 | 296 | −1% | −3% | −3% |
| records-10k/load/paint | 1328 | −1% | −7% | 🟢 **−30%** |
| records-10k/records/edit-cell@orders | 313 | +1% | −2% | 0% |
| records-10k/records/sort-header@orders | 295 | +1% | −3% | 🟢 **−53%** |
| records-1k/load/paint | 784 | 0% | −1% | 🟢 **−10%** |
| records-plain/records/sort-header@orders30 | 101 | 0% | −1% | 🟢 **−79%** |
| records-plain/records/sort-header@ordersPaged | 48.8 | +1% | 0% | 🟢 **−73%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 624.15 | 623.27 | 625.57 | 🔴 **224.53** |
| records-plain/records/sort-header@orders30 | jsHeapGrowth | 120.33 | 120.27 | 118.63 | 🟢 **344.64** |
| records-plain/records/sort-header@ordersPaged | jsHeapGrowth | 89.64 | 90.06 | 92.08 | 🟢 **253.36** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−10% | −11% | −13% | −13% | −11% | −11% | 🟢 |
| complexLogic/answer/type | −16% | −20%..−10% | −16% | −15% | −17% | −15% | −11% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −13%..−8% | −8% | −11% | −11% | −10% | −11% | 🟢 |
| complexLogic/answer/type | −11% | −16%..−6% | −11% | −7% | −10% | −12% | −14% | 🟢 |
| large/load/paint | −9% | −11%..−7% | −9% | −9% | −9% | −11% | −8% | 🟢 |
| records-10k/load/paint | −30% | −32%..−29% | −30% | −32% | −30% | −31% | −30% | 🟢 |
| records-10k/records/sort-header@orders | −53% | −55%..−51% | −53% | −52% | −52% | −53% | −54% | 🟢 |
| records-1k/load/paint | −10% | −11%..−9% | −10% | −11% | −10% | −11% | −10% | 🟢 |
| records-plain/records/sort-header@orders30 | −79% | −80%..−78% | −79% | −78% | −79% | −80% | −79% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −73% | −75%..−70% | −75% | −72% | −72% | −72% | −73% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 321.02 → 324.21 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 342.96 → 321.22 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 307.29 → 321.38 (heap), blinkHeapGrowth -2.16 → -2.3 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 135.12 → 133.2 (heap), blinkHeapGrowth -43.31 → -40.93 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 134.41 → 135.23 (heap), blinkHeapGrowth -43.01 → 1.79 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 140.84 → 135.1 (heap), blinkHeapGrowth -42.01 → -39.86 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 59.38 → 60 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 62.42 → 58.35 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 66.15 → 60.79 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth -25.01 → -25.02 (heap)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work), blinkHeapGrowth 2.64 → -25.03 (heap)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work), blinkHeapGrowth 4.56 → 26.92 (heap)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work), blinkHeapGrowth 3.55 → 8.86 (heap)

Δ = today / build − 1.
