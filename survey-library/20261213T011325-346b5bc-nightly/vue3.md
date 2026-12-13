# survey-library · vue3 · 13.12.2026 01:13 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49049899555

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 635 | = today | +1% | 🟢 **−12%** |
| complexLogic/answer/type | 738 | = today | 🟢 **−11%** | 🟢 **−28%** |
| complexLogic/load/paint | 1424 | = today | 🟢 **−10%** | 🟢 **−16%** |
| expressions/load/paint | 3869 | = today | 0% | −2% |
| large/load/paint | 1053 | = today | +1% | 🟢 **−11%** |
| manyPages/load/paint | 611 | = today | −1% | −1% |
| manyPages/pages/next10 | 525 | = today | −1% | −5% |
| records-10k/load/paint | 2171 | = today | −9% | 🟢 **−33%** |
| records-10k/records/edit-cell@orders | 296 | = today | 🟢 **−14%** | 🟢 **−17%** |
| records-10k/records/sort-header@orders | 413 | = today | 🟢 **−19%** | 🟢 **−18%** |
| records-1k/load/paint | 1021 | = today | −3% | −9% |
| records-plain/records/sort-header@orders30 | 103 | = today | 0% | 0% |
| records-plain/records/sort-header@ordersPaged | 49.5 | = today | −2% | −3% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 622.625 | — | 623.49 | 🔴 **307.68** |
|  | blinkHeapGrowth | -33.915 | — | 🟢 **25.85** | 25.99 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −11% | −13%..−10% | −13% | −11% | −12% | −12% | −11% | 🟢 |
| complexLogic/load/paint | −10% | −12%..−7% | −9% | −8% | −9% | −11% | −9% | 🟢 |
| records-10k/records/edit-cell@orders | −14% | −17%..−10% | −15% | −12% | −16% | −14% | −12% | 🟢 |
| records-10k/records/sort-header@orders | −19% | −22%..−17% | −19% | −21% | −18% | −20% | −19% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−11% | −12% | −12% | −11% | −12% | −12% | 🟢 |
| complexLogic/answer/type | −28% | −35%..−18% | −29% | −26% | −31% | −28% | −20% | 🟢 |
| complexLogic/load/paint | −16% | −18%..−12% | −15% | −17% | −16% | −16% | −13% | 🟢 |
| large/load/paint | −11% | −12%..−9% | −10% | −11% | −12% | −10% | −10% | 🟢 |
| records-10k/load/paint | −33% | −34%..−33% | −33% | −34% | −34% | −33% | −34% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −20%..−14% | −16% | −20% | −16% | −16% | −17% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −24%..−15% | −18% | −19% | −21% | −18% | −22% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (7D): jsHeapGrowth 321.93 → 330.28 (heap), blinkHeapGrowth 2.58 → 1.91 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 322.3 → 329.9 (heap), blinkHeapGrowth 2.58 → 1.91 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (7D): jsHeapGrowth 134.14 → 132.95 (heap), blinkHeapGrowth 14.8 → 10.9 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 148.71 → 132.84 (heap), blinkHeapGrowth 36.22 → 3.73 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 64.83 → 61.62 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 73.18 → 59.13 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 120.08 → 121.79 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 117.32 → 121.78 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 90.26 → 93.04 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 91.44 → 91.79 (heap)

Δ = today / build − 1.
