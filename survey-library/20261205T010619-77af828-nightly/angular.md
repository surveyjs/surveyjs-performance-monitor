# survey-library · angular · 05.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47459073022

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 623 | 0% | 🟢 **−9%** | 🟢 **−11%** |
| complexLogic/answer/type | 508 | −2% | 🟢 **−14%** | 🟢 **−12%** |
| complexLogic/load/paint | 2609 | −1% | −6% | −6% |
| expressions/load/paint | 5232 | +4% | −3% | −2% |
| large/load/paint | 544 | 0% | −1% | −9% |
| manyPages/load/paint | 574 | −2% | 0% | −3% |
| manyPages/pages/next10 | 441 | 0% | −2% | −3% |
| records-10k/load/paint | 1401 | 0% | −7% | 🟢 **−31%** |
| records-10k/records/edit-cell@orders | 297 | 0% | −5% | 🟢 **−21%** |
| records-10k/records/sort-header@orders | 262 | 0% | 0% | 🟢 **−60%** |
| records-1k/load/paint | 903 | +1% | −3% | 🟢 **−15%** |
| records-plain/records/sort-header@orders30 | 122 | 0% | −1% | 🟢 **−79%** |
| records-plain/records/sort-header@ordersPaged | 67.3 | +3% | −3% | 🟢 **−76%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 282.99 | 276.16 | 🟢 **387.74** | 240.96 |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 72.88 | 72.66 | 75.23 | 🟢 **116.33** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 532.69 | 533.52 | 531.75 | 🔴 **274.41** |
|  | blinkHeapGrowth | 31.15 | 31.52 | = | 🔴 **-1.8** |
| records-plain/records/sort-header@orders30 | jsHeapGrowth | 162.65 | 162.57 | 160.72 | 🟢 **314.29** |
|  | blinkHeapGrowth | 31.99 | = | = | 🔴 **-11.73** |
| records-plain/records/sort-header@ordersPaged | jsHeapGrowth | 107.07 | 107.27 | 107.26 | 🟢 **214.44** |
|  | blinkHeapGrowth | 35.01 | 30.92 | 32.66 | 🔴 **0.98** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −9% | −12%..−6% | −9% | −10% | −10% | −7% | −10% | 🟢 |
| complexLogic/answer/type | −14% | −17%..−8% | −16% | −10% | −13% | −12% | −13% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −14%..−8% | −12% | −10% | −11% | −12% | −8% | 🟢 |
| complexLogic/answer/type | −12% | −20%..−3% | −13% | −7% | −17% | −9% | −15% | 🟢 |
| records-10k/load/paint | −31% | −32%..−30% | −31% | −31% | −31% | −32% | −31% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −23%..−19% | −21% | −23% | −20% | −21% | −21% | 🟢 |
| records-10k/records/sort-header@orders | −60% | −61%..−59% | −60% | −59% | −60% | −61% | −60% | 🟢 |
| records-1k/load/paint | −15% | −20%..−11% | −15% | −18% | −13% | −17% | −13% | 🟢 |
| records-plain/records/sort-header@orders30 | −79% | −80%..−79% | −79% | −80% | −79% | −79% | −80% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −76% | −77%..−75% | −75% | −76% | −76% | −76% | −76% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), blinkHeapGrowth -2.08 → -2.22 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 200.87 → 201.28 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 201.36 → 201.03 (heap), blinkHeapGrowth 2.03 → 2.2 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 187.64 → 201.12 (heap), blinkHeapGrowth 2.19 → 2.2 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
