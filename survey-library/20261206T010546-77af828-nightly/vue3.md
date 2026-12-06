# survey-library · vue3 · 06.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47591252932

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 421 | = today | 🟢 **−13%** | 🟢 **−12%** |
| complexLogic/answer/type | 321 | = today | 🟢 **−19%** | 🟢 **−14%** |
| complexLogic/load/paint | 1471 | = today | −6% | −6% |
| expressions/load/paint | 5828 | = today | +1% | −4% |
| large/load/paint | 614 | = today | −1% | 🟢 **−13%** |
| manyPages/load/paint | 497 | = today | +1% | −3% |
| manyPages/pages/next10 | 314 | = today | +3% | −5% |
| records-10k/load/paint | 1322 | = today | −7% | 🟢 **−31%** |
| records-10k/records/edit-cell@orders | 557 | = today | −1% | +1% |
| records-10k/records/sort-header@orders | 292 | = today | −2% | +3% |
| records-1k/load/paint | 818 | = today | −1% | 🟢 **−10%** |
| records-plain/records/sort-header@orders30 | 105 | = today | 0% | −3% |
| records-plain/records/sort-header@ordersPaged | 48.5 | = today | −4% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 624.37 | — | 625.06 | 🔴 **311.99** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −17%..−9% | −10% | −13% | −16% | −13% | −13% | 🟢 |
| complexLogic/answer/type | −19% | −23%..−12% | −14% | −21% | −19% | −17% | −19% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −12%..−11% | −12% | −12% | −12% | −12% | −11% | 🟢 |
| complexLogic/answer/type | −14% | −19%..−9% | −16% | −13% | −14% | −16% | −10% | 🟢 |
| large/load/paint | −13% | −20%..−3% | −9% | −7% | −14% | −16% | −14% | 🟢 |
| records-10k/load/paint | −31% | −33%..−29% | −32% | −31% | −29% | −31% | −31% | 🟢 |
| records-1k/load/paint | −10% | −12%..−7% | −11% | −10% | −11% | −9% | −9% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 342.47 → 320.44 (heap), blinkHeapGrowth -24.81 → -24.44 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 286.24 → 320.13 (heap), blinkHeapGrowth -25.69 → -24.45 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (7D): jsHeapGrowth 135.05 → 135.19 (heap), blinkHeapGrowth -36.8 → -6.31 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 147.84 → 133.85 (heap), blinkHeapGrowth -3.61 → 1.04 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 65.78 → 62.2 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 65.16 → 62.55 (heap), blinkHeapGrowth -3.41 → 0.66 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth -25.1 → -25.01 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth -23.12 → -25.02 (heap)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 118.57 → 120.45 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 117.22 → 120.32 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 91.97 → 87.97 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 91.2 → 90.44 (heap)

Δ = today / build − 1.
