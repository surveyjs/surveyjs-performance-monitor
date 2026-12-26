# survey-library · angular · 26.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51874973357

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 624 | 0% | 0% | 🟢 **−10%** |
| complexLogic/answer/type | 302 | 0% | −2% | 🟢 **−30%** |
| complexLogic/load/paint | 2518 | 0% | +1% | 🟢 **−14%** |
| expressions/load/paint | 6143 | 0% | 0% | −4% |
| large/load/paint | 828 | 0% | +5% | +2% |
| manyPages/load/paint | 542 | 0% | +4% | +2% |
| manyPages/pages/next10 | 528 | −2% | +3% | +4% |
| records-10k/load/paint | 2308 | 0% | 0% | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 235 | −2% | −2% | 🟢 **−22%** |
| records-10k/records/sort-header@orders | 214 | −2% | −2% | 🟢 **−23%** |
| records-1k/load/paint | 848 | 0% | +1% | −7% |
| records-plain/records/sort-header@orders30 | 78.7 | −1% | +2% | −12% |
| records-plain/records/sort-header@ordersPaged | 45.4 | +2% | −3% | −12% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −12%..−9% | −10% | −11% | −10% | −11% | −10% | 🟢 |
| complexLogic/answer/type | −30% | −34%..−22% | −28% | −33% | −29% | −26% | −27% | 🟢 |
| complexLogic/load/paint | −14% | −15%..−13% | −15% | −14% | −14% | −13% | −14% | 🟢 |
| records-10k/load/paint | −16% | −18%..−14% | −15% | −15% | −16% | −16% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −24%..−19% | −21% | −21% | −20% | −21% | −23% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −27%..−20% | −23% | −24% | −26% | −22% | −23% | 🟢 |
| records-plain/records/sort-header@orders30 | −12% | −18%..−4% | −8% | −9% | −12% | −12% | −16% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 338.2 → 343.03 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 314.1 → 342.64 (heap), blinkHeapGrowth -2.23 → -2.5 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 350.12 → 342.07 (heap), blinkHeapGrowth -2.22 → -2.5 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 199.67 → 199.38 (heap), blinkHeapGrowth 1.95 → 1.85 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 197.33 → 199.71 (heap), blinkHeapGrowth 1.44 → 1.86 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 200.2 → 200.13 (heap), blinkHeapGrowth 1.17 → 1.82 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 78.48 → 79.79 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 75.64 → 79 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 70.73 → 80.94 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 528.86 → 529.35 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 529.68 → 528.44 (heap), blinkHeapGrowth 26.6 → 68.3 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 532.64 → 528.39 (heap), blinkHeapGrowth 31.15 → 26.99 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 141.62 → 141.49 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 138.57 → 141.44 (heap), blinkHeapGrowth 10.28 → 6.11 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 131.63 → 141.17 (heap), blinkHeapGrowth 10.09 → 6.13 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 110.1 → 108.55 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 112.53 → 108.86 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 100.24 → 108.89 (heap)

Δ = today / build − 1.
