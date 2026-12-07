# survey-library · vue3 · 07.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47726775725

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 377 | = today | 🟢 **−12%** | 🟢 **−12%** |
| complexLogic/answer/type | 437 | = today | 🟢 **−16%** | 🟢 **−10%** |
| complexLogic/load/paint | 2142 | = today | −7% | −7% |
| expressions/load/paint | 5792 | = today | +1% | −4% |
| large/load/paint | 1058 | = today | +1% | 🟢 **−12%** |
| manyPages/load/paint | 881 | = today | +1% | −3% |
| manyPages/pages/next10 | 388 | = today | −1% | −7% |
| records-10k/load/paint | 2362 | = today | −8% | 🟢 **−28%** |
| records-10k/records/edit-cell@orders | 308 | = today | −2% | −1% |
| records-10k/records/sort-header@orders | 440 | = today | −2% | +2% |
| records-1k/load/paint | 811 | = today | −1% | −8% |
| records-plain/records/sort-header@orders30 | 91.7 | = today | −1% | −3% |
| records-plain/records/sort-header@ordersPaged | 49.3 | = today | −1% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 624.555 | — | 625.33 | 🔴 **310.86** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−9% | −12% | −11% | −13% | −13% | −10% | 🟢 |
| complexLogic/answer/type | −16% | −23%..−8% | −21% | −12% | −16% | −14% | −16% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−11% | −12% | −12% | −12% | −12% | −12% | 🟢 |
| complexLogic/answer/type | −10% | −14%..−6% | −11% | −11% | −7% | −10% | −11% | 🟢 |
| large/load/paint | −12% | −13%..−10% | −12% | −12% | −12% | −11% | −11% | 🟢 |
| records-10k/load/paint | −28% | −30%..−27% | −28% | −28% | −29% | −28% | −29% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 344.44 → 325.77 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 293.69 → 324.04 (heap), blinkHeapGrowth -2.16 → -2.3 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (7D): jsHeapGrowth 133.82 → 133.86 (heap), blinkHeapGrowth 2.37 → 2.31 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 148.89 → 133.92 (heap), blinkHeapGrowth 2.17 → 2.38 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 64.46 → 61.82 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 64.67 → 59.77 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 25.99 → 25.85 (heap)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 118.8 → 120.39 (heap), blinkHeapGrowth 7.71 → 7.93 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 116.66 → 120.43 (heap), blinkHeapGrowth 17.57 → 14.56 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 92.06 → 90.38 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 90.68 → 90.14 (heap)

Δ = today / build − 1.
