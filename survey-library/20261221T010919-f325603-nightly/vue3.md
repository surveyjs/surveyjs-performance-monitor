# survey-library · vue3 · 21.12.2026 01:09 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50705517437

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 738 | 0% | 0% | 🟢 **−11%** |
| complexLogic/answer/type | 428 | −1% | +1% | 🟢 **−27%** |
| complexLogic/load/paint | 1352 | +1% | 0% | 🟢 **−15%** |
| expressions/load/paint | 5931 | +1% | 0% | −6% |
| large/load/paint | 631 | 0% | −1% | −4% |
| manyPages/load/paint | 796 | +1% | 0% | +1% |
| manyPages/pages/next10 | 406 | −2% | 0% | −1% |
| records-10k/load/paint | 1460 | +1% | −3% | 🟢 **−15%** |
| records-10k/records/edit-cell@orders | 381 | −2% | −5% | 🟢 **−21%** |
| records-10k/records/sort-header@orders | 315 | +2% | −8% | 🟢 **−22%** |
| records-1k/load/paint | 1005 | +1% | −4% | −8% |
| records-plain/records/sort-header@orders30 | 84.6 | −1% | 🟢 **−14%** | 🟢 **−16%** |
| records-plain/records/sort-header@ordersPaged | 58.2 | +1% | −9% | −9% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 627.14 | 629.11 | 622.73 | 🔴 **317.64** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −14% | −18%..−10% | −16% | −14% | −16% | −12% | −13% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −13%..−10% | −11% | −11% | −12% | −12% | −12% | 🟢 |
| complexLogic/answer/type | −27% | −30%..−24% | −27% | −28% | −28% | −26% | −24% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−13% | −15% | −15% | −13% | −15% | −14% | 🟢 |
| records-10k/load/paint | −15% | −19%..−10% | −14% | −12% | −17% | −15% | −13% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −23%..−18% | −22% | −21% | −22% | −20% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −22% | −24%..−20% | −22% | −22% | −24% | −21% | −23% | 🟢 |
| records-plain/records/sort-header@orders30 | −16% | −21%..−14% | −17% | −18% | −19% | −15% | −18% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 336.71 → 330.97 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 328.77 → 336.64 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 330.79 → 324.71 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 135.09 → 134.92 (heap), blinkHeapGrowth 2.44 → 2.37 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 133.01 → 135.07 (heap), blinkHeapGrowth 2.61 → 2.49 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 134.16 → 133.65 (heap), blinkHeapGrowth 2.31 → 2.54 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 64.94 → 61.91 (heap), blinkHeapGrowth -29.14 → -30.43 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 61.26 → 61.77 (heap), blinkHeapGrowth -39.67 → -30.92 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 59.99 → 64.61 (heap), blinkHeapGrowth -40.74 → -29.14 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 25.85 → 21.69 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 121.64 → 121.71 (heap), blinkHeapGrowth 7.45 → 12.62 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 121.61 → 121.21 (heap), blinkHeapGrowth 26.92 → 1.75 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 116.34 → 121.67 (heap), blinkHeapGrowth 26.92 → 7.73 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 93.79 → 94.95 (heap), blinkHeapGrowth 8.97 → 8.89 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 91.12 → 93.77 (heap), blinkHeapGrowth 9.01 → 8.93 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 87.46 → 93.96 (heap), blinkHeapGrowth 8.9 → 8.89 (heap)

Δ = today / build − 1.
