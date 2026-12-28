# survey-library · vue3 · 28.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52199679187

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 391 | 0% | 0% | 🟢 **−11%** |
| complexLogic/answer/type | 456 | 0% | +1% | 🟢 **−24%** |
| complexLogic/load/paint | 1593 | 0% | +2% | 🟢 **−14%** |
| expressions/load/paint | 6079 | 0% | 0% | +1% |
| large/load/paint | 826 | +2% | +6% | +9% |
| manyPages/load/paint | 681 | 0% | +3% | +4% |
| manyPages/pages/next10 | 432 | −2% | +6% | +3% |
| records-10k/load/paint | 2097 | 0% | 0% | 🟢 **−18%** |
| records-10k/records/edit-cell@orders | 398 | +1% | −1% | 🟢 **−21%** |
| records-10k/records/sort-header@orders | 217 | −3% | −2% | 🟢 **−25%** |
| records-1k/load/paint | 755 | +1% | 0% | −7% |
| records-plain/records/sort-header@orders30 | 156 | −1% | +3% | 🟢 **−11%** |
| records-plain/records/sort-header@ordersPaged | 41 | +2% | −3% | −12% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | blinkHeapGrowth | -25.82 | -25.5 | -30.43 | 🟢 **0.66** |
| records-10k/records/sort-header@orders | blinkHeapGrowth | 25.51 | -23.21 | = | 🔴 **-25.02** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −13%..−9% | −10% | −10% | −12% | −11% | −11% | 🟢 |
| complexLogic/answer/type | −24% | −27%..−21% | −26% | −23% | −26% | −24% | −23% | 🟢 |
| complexLogic/load/paint | −14% | −18%..−9% | −16% | −12% | −14% | −11% | −16% | 🟢 |
| records-10k/load/paint | −18% | −18%..−16% | −18% | −18% | −17% | −16% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −23%..−19% | −23% | −22% | −21% | −21% | −20% | 🟢 |
| records-10k/records/sort-header@orders | −25% | −29%..−21% | −25% | −23% | −26% | −27% | −25% | 🟢 |
| records-plain/records/sort-header@orders30 | −11% | −14%..−8% | −14% | −10% | −11% | −10% | −11% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 344.42 → 343.98 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 325.29 → 342.86 (heap), blinkHeapGrowth -2.3 → -2.57 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 349.29 → 341.57 (heap), blinkHeapGrowth -2.3 → -2.57 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 138.32 → 138.18 (heap), blinkHeapGrowth 1.32 → 2.13 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 134.82 → 138.26 (heap), blinkHeapGrowth 2.51 → 2.19 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 134.64 → 136.8 (heap), blinkHeapGrowth 2.51 → 2.13 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 63.97 → 68.06 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 61.19 → 66.12 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 63.12 → 64.36 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 629.81 → 630.25 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 628.46 → 632.01 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 624.83 → 630.3 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 175.02 → 174.94 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 171.33 → 174.18 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 164.01 → 174.87 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 92.67 → 92.59 (heap), blinkHeapGrowth -12.8 → -12.34 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 94.18 → 94.11 (heap), blinkHeapGrowth -18.22 → -11.25 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 93.26 → 93.22 (heap), blinkHeapGrowth 8.86 → -8.64 (heap)

Δ = today / build − 1.
