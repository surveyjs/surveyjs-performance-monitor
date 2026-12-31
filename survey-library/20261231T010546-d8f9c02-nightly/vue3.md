# survey-library · vue3 · 31.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52875773100

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 747 | +1% | +2% | +3% |
| complexLogic/answer/type | 484 | +6% | +3% | 🟢 **−20%** |
| complexLogic/load/paint | 1732 | −1% | 0% | 🟢 **−15%** |
| expressions/load/paint | 4562 | +2% | +3% | 0% |
| large/load/paint | 1088 | +2% | +3% | +4% |
| manyPages/load/paint | 480 | +1% | +2% | +6% |
| manyPages/pages/next10 | 295 | +1% | +1% | +5% |
| records-10k/load/paint | 1613 | 0% | +1% | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 236 | −2% | +1% | 🟢 **−25%** |
| records-10k/records/sort-header@orders | 346 | +3% | −1% | 🟢 **−26%** |
| records-1k/load/paint | 1156 | 0% | +1% | −8% |
| records-plain/records/sort-header@orders30 | 159 | +2% | +4% | −9% |
| records-plain/records/sort-header@ordersPaged | 59.9 | +3% | −2% | −11% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | blinkHeapGrowth | -26.04 | -35.76 | -30.73 | 🟢 **25.85** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −20% | −25%..−14% | −15% | −20% | −23% | −19% | −21% | 🟢 |
| complexLogic/load/paint | −15% | −17%..−13% | −15% | −16% | −15% | −13% | −14% | 🟢 |
| records-10k/load/paint | −17% | −18%..−16% | −18% | −17% | −17% | −17% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −25% | −28%..−22% | −24% | −27% | −26% | −24% | −24% | 🟢 |
| records-10k/records/sort-header@orders | −26% | −31%..−21% | −26% | −28% | −22% | −27% | −25% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 336.56 → 334.59 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 331.14 → 333.69 (heap), blinkHeapGrowth -2.57 → -2.56 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 336.57 → 336.63 (heap), blinkHeapGrowth -2.3 → -2.57 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 137.05 → 138.71 (heap), blinkHeapGrowth 1.83 → 1.79 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 137.66 → 137.27 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 135.21 → 137.44 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 64.95 → 69.54 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 67.71 → 67.47 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 64.89 → 67.14 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 629.97 → 634.98 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 627.43 → 635.05 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 630.48 → 635.38 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 175.71 → 176.17 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 172.92 → 176.93 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 164.34 → 177.08 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 92.97 → 92.85 (heap), blinkHeapGrowth 8.93 → 8.79 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 97.12 → 92.94 (heap), blinkHeapGrowth 8.72 → 8.67 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 91.7 → 92.58 (heap), blinkHeapGrowth 9.01 → 8.75 (heap)

Δ = today / build − 1.
