# survey-library · angular · 30.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52651487587

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 807 | 0% | 0% | 🟢 **−9%** |
| complexLogic/answer/type | 427 | +1% | −2% | 🟢 **−26%** |
| complexLogic/load/paint | 2274 | 0% | +1% | 🟢 **−14%** |
| expressions/load/paint | 3825 | 0% | −1% | −1% |
| large/load/paint | 1102 | 0% | +4% | +5% |
| manyPages/load/paint | 535 | 0% | +2% | +4% |
| manyPages/pages/next10 | 468 | 0% | +2% | +8% |
| records-10k/load/paint | 1818 | +2% | 0% | 🟢 **−15%** |
| records-10k/records/edit-cell@orders | 236 | +1% | −2% | 🟢 **−24%** |
| records-10k/records/sort-header@orders | 207 | 0% | −1% | 🟢 **−24%** |
| records-1k/load/paint | 1342 | −1% | 0% | −7% |
| records-plain/records/sort-header@orders30 | 152 | 0% | +2% | −10% |
| records-plain/records/sort-header@ordersPaged | 41.7 | 0% | 0% | −8% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −9% | −10%..−9% | −9% | −9% | −10% | −9% | −9% | 🟢 |
| complexLogic/answer/type | −26% | −30%..−22% | −25% | −24% | −28% | −28% | −27% | 🟢 |
| complexLogic/load/paint | −14% | −15%..−13% | −14% | −14% | −14% | −13% | −14% | 🟢 |
| records-10k/load/paint | −15% | −16%..−13% | −16% | −14% | −14% | −15% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −24% | −25%..−22% | −23% | −24% | −24% | −23% | −23% | 🟢 |
| records-10k/records/sort-header@orders | −24% | −29%..−19% | −21% | −23% | −26% | −24% | −26% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 332.41 → 329.43 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 318.54 → 332.36 (heap), blinkHeapGrowth -2.49 → -2.5 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 390.25 → 332.66 (heap), blinkHeapGrowth -2.22 → -2.5 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 200.38 → 200.29 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 198.73 → 200.87 (heap), blinkHeapGrowth 2.09 → 1.44 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 200.51 → 200.05 (heap), blinkHeapGrowth 2.2 → 1.38 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 79.29 → 80.19 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 80.45 → 80.03 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 74.71 → 79.23 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 531.43 → 532.24 (heap), blinkHeapGrowth 69.96 → 71.36 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 528.89 → 531.52 (heap), blinkHeapGrowth 73.7 → 75.21 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 532.82 → 531.61 (heap), blinkHeapGrowth 31.15 → 75.87 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 190.85 → 190.57 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 185.65 → 191.31 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 182.11 → 191.5 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 107.5 → 107.27 (heap), blinkHeapGrowth -31.59 → -34.23 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 111.66 → 107.19 (heap), blinkHeapGrowth -36.54 → -31.67 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 103.96 → 107.66 (heap), blinkHeapGrowth -36.69 → -31.6 (heap)

Δ = today / build − 1.
