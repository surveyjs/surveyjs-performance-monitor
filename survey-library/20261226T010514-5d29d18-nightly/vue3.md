# survey-library · vue3 · 26.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51874973357

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 400 | 0% | 0% | 🟢 **−12%** |
| complexLogic/answer/type | 250 | +2% | +1% | 🟢 **−32%** |
| complexLogic/load/paint | 1944 | +1% | +2% | 🟢 **−15%** |
| expressions/load/paint | 3701 | 0% | 0% | −5% |
| large/load/paint | 800 | 0% | +6% | +1% |
| manyPages/load/paint | 690 | 0% | +3% | +3% |
| manyPages/pages/next10 | 415 | +3% | +3% | +2% |
| records-10k/load/paint | 1618 | 0% | +1% | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 341 | 0% | −2% | 🟢 **−22%** |
| records-10k/records/sort-header@orders | 225 | 0% | −3% | 🟢 **−24%** |
| records-1k/load/paint | 778 | −1% | −1% | −8% |
| records-plain/records/sort-header@orders30 | 163 | 0% | +5% | 🟢 **−12%** |
| records-plain/records/sort-header@ordersPaged | 44.2 | −5% | −2% | −13% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -2.58 | = | -2.32 | 🔴 **-25.18** |
| records-10k/records/edit-cell@orders | blinkHeapGrowth | 0.66 | = | = | 🔴 **-40.21** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−11% | −12% | −11% | −12% | −13% | −12% | 🟢 |
| complexLogic/answer/type | −32% | −35%..−29% | −34% | −31% | −30% | −32% | −33% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−14% | −14% | −16% | −14% | −15% | −15% | 🟢 |
| records-10k/load/paint | −16% | −18%..−14% | −17% | −15% | −17% | −16% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −27%..−17% | −23% | −25% | −19% | −22% | −23% | 🟢 |
| records-10k/records/sort-header@orders | −24% | −27%..−18% | −21% | −25% | −26% | −21% | −22% | 🟢 |
| records-plain/records/sort-header@orders30 | −12% | −16%..−9% | −10% | −12% | −14% | −12% | −14% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 333.8 → 345.25 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 332.32 → 344.62 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 332.87 → 344.14 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 138.01 → 138.18 (heap), blinkHeapGrowth 2.33 → 2.27 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 135.04 → 138.45 (heap), blinkHeapGrowth 2.38 → 2.27 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 134.89 → 138.22 (heap), blinkHeapGrowth 2.42 → 2.38 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 66.56 → 67.25 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 63.27 → 65.69 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 59.98 → 66.71 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 627.74 → 629.94 (heap), blinkHeapGrowth 25.51 → 25.15 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 629.85 → 629.38 (heap), blinkHeapGrowth -26.87 → -20.99 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 625.76 → 629.93 (heap), blinkHeapGrowth 30.06 → 25.51 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 174.56 → 175.35 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 171.41 → 175.18 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 160.94 → 175.07 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 94.09 → 94.1 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 94.19 → 92.74 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 91.68 → 92.9 (heap)

Δ = today / build − 1.
