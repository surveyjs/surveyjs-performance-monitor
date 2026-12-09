# survey-library · angular · 09.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48201850389

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 424 | 0% | 0% | 🟢 **−13%** |
| complexLogic/answer/type | 370 | −2% | −3% | 🟢 **−14%** |
| complexLogic/load/paint | 1617 | +1% | −1% | −4% |
| expressions/load/paint | 3821 | 0% | −2% | −4% |
| large/load/paint | 1068 | 0% | −1% | 🟢 **−12%** |
| manyPages/load/paint | 696 | 0% | 0% | −5% |
| manyPages/pages/next10 | 363 | +3% | −2% | −7% |
| records-10k/load/paint | 1715 | −1% | 🟢 **−16%** | 🟢 **−38%** |
| records-10k/records/edit-cell@orders | 246 | −2% | 🟢 **−15%** | 🟢 **−33%** |
| records-10k/records/sort-header@orders | 375 | 0% | 🟢 **−19%** | 🟢 **−24%** |
| records-1k/load/paint | 1112 | 0% | −4% | 🟢 **−16%** |
| records-plain/records/sort-header@orders30 | 183 | −1% | 0% | 🟢 **−32%** |
| records-plain/records/sort-header@ordersPaged | 43.8 | −1% | −2% | 🟢 **−31%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| manyPages/pages/next10 | blinkHeapGrowth | -66.79 | -67.41 | -63.68 | 🟢 **57.45** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 73.68 | 73.62 | 73 | 🟢 **118.03** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 532.92 | 531.51 | 535.05 | 🔴 **300.09** |
|  | blinkHeapGrowth | -42.31 | -38.16 | 26.91 | 🟢 **27.05** |
| records-plain/records/sort-header@ordersPaged | blinkHeapGrowth | -38.95 | -40.63 | -36.01 | 🟢 **10.35** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −16% | −18%..−15% | −17% | −16% | −17% | −15% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −15% | −16%..−13% | −14% | −15% | −13% | −13% | −15% | 🟢 |
| records-10k/records/sort-header@orders | −19% | −25%..−16% | −19% | −19% | −22% | −24% | −21% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −14%..−12% | −13% | −13% | −13% | −13% | −13% | 🟢 |
| complexLogic/answer/type | −14% | −18%..−7% | −13% | −13% | −14% | −13% | −8% | 🟢 |
| large/load/paint | −12% | −14%..−9% | −12% | −12% | −10% | −13% | −10% | 🟢 |
| records-10k/load/paint | −38% | −39%..−38% | −39% | −38% | −39% | −38% | −38% | 🟢 |
| records-10k/records/edit-cell@orders | −33% | −35%..−31% | −34% | −34% | −33% | −32% | −33% | 🟢 |
| records-10k/records/sort-header@orders | −24% | −26%..−23% | −25% | −23% | −25% | −25% | −23% | 🟢 |
| records-1k/load/paint | −16% | −17%..−15% | −16% | −16% | −16% | −15% | −16% | 🟢 |
| records-plain/records/sort-header@orders30 | −32% | −36%..−29% | −34% | −30% | −34% | −33% | −31% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −31% | −35%..−27% | −31% | −31% | −31% | −29% | −34% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 277.87 → 276.15 (heap), blinkHeapGrowth -2.22 → -2.2 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 313.1 → 278.98 (heap), blinkHeapGrowth -2.22 → -2.2 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 333.58 → 275.56 (heap), blinkHeapGrowth -2.08 → -2.2 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 202.87 → 203.08 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 202.83 → 200.51 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 202.17 → 202.29 (heap)
- records-10k/load/paint (7D): expressionRuns 80912 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/edit-cell@orders (7D): expressionRuns 20784 → 20184 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-1k/load/paint (7D): expressionRuns 8912 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 185.48 → 186.12 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 181.33 → 186.2 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 170.9 → 185.5 (heap), blinkHeapGrowth 53.44 → 36.06 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 104.75 → 104.43 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 102.48 → 104.93 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 102.55 → 104.58 (heap)

Δ = today / build − 1.
