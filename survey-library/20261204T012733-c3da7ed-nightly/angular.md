# survey-library · angular · 04.12.2026 01:27 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47243594995

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 753 | 0% | 🟢 **−10%** | 🟢 **−12%** |
| complexLogic/answer/type | 488 | −2% | 🟢 **−14%** | 🟢 **−12%** |
| complexLogic/load/paint | 1470 | −2% | −5% | −5% |
| expressions/load/paint | 3870 | −1% | 0% | −1% |
| large/load/paint | 560 | 0% | −1% | 🟢 **−10%** |
| manyPages/load/paint | 525 | +2% | +2% | −1% |
| manyPages/pages/next10 | 533 | 0% | 0% | −5% |
| records-10k/load/paint | 1359 | −7% | −7% | 🟢 **−31%** |
| records-10k/records/edit-cell@orders | 535 | −1% | −2% | 🟢 **−19%** |
| records-10k/records/sort-header@orders | 469 | 0% | −3% | 🟢 **−56%** |
| records-1k/load/paint | 890 | −1% | −2% | 🟢 **−12%** |
| records-plain/records/sort-header@orders30 | 168 | 0% | +2% | 🟢 **−79%** |
| records-plain/records/sort-header@ordersPaged | 61.9 | 0% | −2% | 🟢 **−74%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 279.85 | 309.53 | 🟢 **394.79** | 239.47 |
| manyPages/pages/next10 | blinkHeapGrowth | -63.86 | -63.93 | -76.36 | 🟢 **58.87** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 72.97 | 74.12 | 74.29 | 🟢 **115** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 533.37 | 534.17 | 531.04 | 🔴 **275.34** |
|  | blinkHeapGrowth | 26.91 | = | = | 🔴 **2.12** |
| records-plain/records/sort-header@orders30 | jsHeapGrowth | 184.33 | 181.77 | 182.09 | 🟢 **314.1** |
|  | blinkHeapGrowth | 36.06 | = | = | 🔴 **-68.54** |
| records-plain/records/sort-header@ordersPaged | jsHeapGrowth | 103.91 | 102.09 | 103.52 | 🟢 **215.4** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −10%..−10% | −10% | −10% | −10% | −10% | −10% | 🟢 |
| complexLogic/answer/type | −14% | −18%..−12% | −16% | −17% | −14% | −14% | −15% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−10% | −12% | −10% | −12% | −12% | −11% | 🟢 |
| complexLogic/answer/type | −12% | −19%..−9% | −14% | −10% | −15% | −15% | −16% | 🟢 |
| large/load/paint | −10% | −12%..−7% | −9% | −10% | −10% | −11% | −8% | 🟢 |
| records-10k/load/paint | −31% | −32%..−30% | −31% | −31% | −30% | −31% | −31% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −21%..−16% | −17% | −19% | −20% | −17% | −18% | 🟢 |
| records-10k/records/sort-header@orders | −56% | −58%..−54% | −57% | −54% | −55% | −57% | −56% | 🟢 |
| records-1k/load/paint | −12% | −14%..−10% | −10% | −12% | −12% | −12% | −13% | 🟢 |
| records-plain/records/sort-header@orders30 | −79% | −80%..−79% | −79% | −79% | −79% | −79% | −79% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −74% | −75%..−73% | −75% | −73% | −74% | −74% | −74% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), blinkHeapGrowth -2.08 → -2.22 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 201.1 → 200.14 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 201.05 → 200.48 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 189.21 → 200.79 (heap)
- records-10k/load/paint (1D): expressionRuns 80912 → 60922 (work)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/edit-cell@orders (1D): expressionRuns 20784 → 20184 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), blinkHeapGrowth -3.4 → -3.54 (heap)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (1D): expressionRuns 8912 → 6922 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (1D): blinkHeapGrowth 9.9 → 9.94 (heap)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work), blinkHeapGrowth 0.83 → 9.94 (heap)

Δ = today / build − 1.
