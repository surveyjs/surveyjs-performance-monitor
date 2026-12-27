# survey-library · vue3 · 27.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52035619972

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 397 | −1% | +1% | 🟢 **−11%** |
| complexLogic/answer/type | 336 | +2% | +1% | 🟢 **−28%** |
| complexLogic/load/paint | 2511 | −1% | +1% | 🟢 **−13%** |
| expressions/load/paint | 3683 | 0% | +1% | 0% |
| large/load/paint | 834 | 0% | +5% | +5% |
| manyPages/load/paint | 684 | 0% | +3% | +5% |
| manyPages/pages/next10 | 308 | +3% | +4% | +5% |
| records-10k/load/paint | 1160 | 0% | +2% | 🟢 **−18%** |
| records-10k/records/edit-cell@orders | 242 | −1% | +2% | 🟢 **−23%** |
| records-10k/records/sort-header@orders | 225 | +3% | 0% | 🟢 **−26%** |
| records-1k/load/paint | 1341 | 0% | 0% | −9% |
| records-plain/records/sort-header@orders30 | 98.5 | −2% | +4% | −12% |
| records-plain/records/sort-header@ordersPaged | 57.1 | +3% | −1% | −10% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −12%..−10% | −12% | −10% | −11% | −11% | −11% | 🟢 |
| complexLogic/answer/type | −28% | −33%..−22% | −25% | −28% | −32% | −26% | −26% | 🟢 |
| complexLogic/load/paint | −13% | −16%..−11% | −15% | −15% | −13% | −12% | −14% | 🟢 |
| records-10k/load/paint | −18% | −20%..−13% | −17% | −17% | −14% | −19% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −23% | −27%..−18% | −26% | −23% | −22% | −22% | −21% | 🟢 |
| records-10k/records/sort-header@orders | −26% | −32%..−18% | −22% | −27% | −26% | −22% | −29% | 🟢 |
| records-plain/records/sort-header@orders30 | −12% | −19%..−4% | −9% | −16% | −14% | −13% | −8% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 345.57 → 346.02 (heap), blinkHeapGrowth -16.57 → -18.04 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 330.97 → 341.13 (heap), blinkHeapGrowth -20.96 → -16.81 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 341.56 → 345.29 (heap), blinkHeapGrowth -2.3 → -16.81 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 138.43 → 136.77 (heap), blinkHeapGrowth -22.91 → -22.34 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 137.29 → 137.97 (heap), blinkHeapGrowth -35.11 → -22.79 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 135.32 → 139.11 (heap), blinkHeapGrowth -36.7 → -55.58 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 65.46 → 65.05 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 62.26 → 63.95 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 64.8 → 65.74 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 630.65 → 631.12 (heap), blinkHeapGrowth 25.51 → -29.69 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 628.11 → 630.61 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 627.37 → 630.47 (heap), blinkHeapGrowth -29.49 → 25.51 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 123.8 → 123.94 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 121.17 → 123.79 (heap), blinkHeapGrowth 26.92 → 35.26 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 140.38 → 124.03 (heap), blinkHeapGrowth 32.04 → 26.92 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 93.12 → 94.7 (heap), blinkHeapGrowth 8.89 → 8.93 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 94.03 → 94.88 (heap), blinkHeapGrowth 8.97 → 8.89 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 92.06 → 94.87 (heap), blinkHeapGrowth 8.93 → 8.89 (heap)

Δ = today / build − 1.
