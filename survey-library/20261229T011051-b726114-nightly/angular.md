# survey-library · angular · 29.12.2026 01:10 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52422941717

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 707 | +1% | 0% | 🟢 **−10%** |
| complexLogic/answer/type | 381 | −4% | +1% | 🟢 **−26%** |
| complexLogic/load/paint | 2347 | 0% | +2% | 🟢 **−14%** |
| expressions/load/paint | 6192 | +1% | −1% | 0% |
| large/load/paint | 846 | 0% | +6% | +6% |
| manyPages/load/paint | 522 | +1% | +2% | +4% |
| manyPages/pages/next10 | 559 | 0% | +2% | +5% |
| records-10k/load/paint | 2287 | 0% | 0% | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 266 | 0% | −4% | 🟢 **−20%** |
| records-10k/records/sort-header@orders | 207 | 0% | −2% | 🟢 **−24%** |
| records-1k/load/paint | 1432 | +1% | +1% | −8% |
| records-plain/records/sort-header@orders30 | 82.7 | +3% | +1% | −11% |
| records-plain/records/sort-header@ordersPaged | 67.9 | +3% | −2% | −11% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −11%..−8% | −11% | −9% | −9% | −11% | −9% | 🟢 |
| complexLogic/answer/type | −26% | −33%..−19% | −28% | −22% | −24% | −27% | −31% | 🟢 |
| complexLogic/load/paint | −14% | −15%..−13% | −14% | −14% | −15% | −14% | −14% | 🟢 |
| records-10k/load/paint | −16% | −17%..−15% | −16% | −16% | −16% | −16% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −27%..−14% | −18% | −20% | −18% | −24% | −25% | 🟢 |
| records-10k/records/sort-header@orders | −24% | −26%..−21% | −25% | −23% | −22% | −23% | −23% | 🟢 |
| records-plain/records/sort-header@orders30 | −11% | −18%..−5% | −15% | −11% | −15% | −7% | −10% | 🔴 |
| records-plain/records/sort-header@ordersPaged | −11% | −18%..−3% | −7% | −13% | −16% | −10% | −8% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 336.67 → 334.79 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 321.23 → 331.9 (heap), blinkHeapGrowth -2.23 → -2.5 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 389.69 → 332.38 (heap), blinkHeapGrowth -2.22 → -2.5 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 200.14 → 201.83 (heap), blinkHeapGrowth 3.43 → -1.75 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 200.21 → 200.9 (heap), blinkHeapGrowth -50.36 → 1.38 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 201.53 → 201.01 (heap), blinkHeapGrowth -16.44 → 5.2 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 77.34 → 79.07 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 75.33 → 77.56 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 75.07 → 81.06 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 529.65 → 531.86 (heap), blinkHeapGrowth 74.63 → 81.23 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 529.35 → 530.89 (heap), blinkHeapGrowth 71.08 → 75.09 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 531.71 → 532.31 (heap), blinkHeapGrowth 31.15 → 79.02 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 141.77 → 142.99 (heap), blinkHeapGrowth 6.16 → 6.18 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 139.18 → 142.47 (heap), blinkHeapGrowth 10.29 → 6.14 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 136.54 → 143.27 (heap), blinkHeapGrowth 10.1 → 6.17 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 111.66 → 111.45 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 114.55 → 111.18 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 107.7 → 111.07 (heap)

Δ = today / build − 1.
