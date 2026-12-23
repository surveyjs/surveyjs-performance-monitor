# survey-library · vue3 · 23.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51214771919

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 397 | 0% | +2% | 🟢 **−10%** |
| complexLogic/answer/type | 460 | −1% | +1% | 🟢 **−25%** |
| complexLogic/load/paint | 1297 | 0% | 0% | 🟢 **−17%** |
| expressions/load/paint | 3715 | +1% | 0% | −5% |
| large/load/paint | 781 | −2% | +1% | −5% |
| manyPages/load/paint | 823 | +1% | 0% | 0% |
| manyPages/pages/next10 | 292 | +1% | −1% | +1% |
| records-10k/load/paint | 1200 | −1% | −3% | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 336 | −1% | −4% | 🟢 **−21%** |
| records-10k/records/sort-header@orders | 226 | 0% | −5% | 🟢 **−23%** |
| records-1k/load/paint | 738 | +1% | −4% | −8% |
| records-plain/records/sort-header@orders30 | 77.5 | 0% | 🟢 **−15%** | 🟢 **−17%** |
| records-plain/records/sort-header@ordersPaged | 56.5 | −2% | −9% | −10% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | blinkHeapGrowth | 0.66 | = | = | 🔴 **-32.69** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 631.06 | 627.8 | 621.98 | 🔴 **316.9** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −15% | −18%..−11% | −13% | −13% | −14% | −17% | −16% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −11%..−10% | −11% | −10% | −10% | −10% | −11% | 🟢 |
| complexLogic/answer/type | −25% | −30%..−22% | −28% | −23% | −26% | −27% | −26% | 🟢 |
| complexLogic/load/paint | −17% | −19%..−15% | −17% | −17% | −17% | −16% | −19% | 🟢 |
| records-10k/load/paint | −16% | −19%..−13% | −15% | −15% | −16% | −16% | −18% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −23%..−19% | −22% | −21% | −20% | −21% | −22% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −27%..−20% | −22% | −22% | −25% | −26% | −24% | 🟢 |
| records-plain/records/sort-header@orders30 | −17% | −21%..−14% | −20% | −18% | −17% | −15% | −17% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 325.75 → 334.82 (heap), blinkHeapGrowth -2.3 → -2.57 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 328 → 329.57 (heap), blinkHeapGrowth -2.3 → -2.57 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 339.42 → 334.14 (heap), blinkHeapGrowth -2.3 → -2.57 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 134.6 → 137.34 (heap), blinkHeapGrowth -38.71 → -50.66 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 133.42 → 136.71 (heap), blinkHeapGrowth -42.15 → -56.94 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 134.27 → 137.31 (heap), blinkHeapGrowth 1.83 → -58.99 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 61.41 → 65.54 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 62.57 → 66.18 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 59.98 → 65.07 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth -31.11 → -19.39 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth -25.13 → 25.51 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 121.74 → 121.93 (heap), blinkHeapGrowth 7.29 → 5.11 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 122.24 → 122.17 (heap), blinkHeapGrowth 12.19 → 10.48 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 116.38 → 121.9 (heap), blinkHeapGrowth 8.18 → 27.19 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 94.47 → 95.1 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 91.46 → 94.95 (heap), blinkHeapGrowth 8.93 → 8.89 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 87.62 → 94.73 (heap), blinkHeapGrowth 9.11 → 8.89 (heap)

Δ = today / build − 1.
