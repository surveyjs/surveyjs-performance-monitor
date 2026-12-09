# survey-library · vue3 · 09.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48201850389

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 390 | 0% | 0% | 🟢 **−11%** |
| complexLogic/answer/type | 288 | +2% | 0% | 🟢 **−16%** |
| complexLogic/load/paint | 1498 | 0% | −1% | −5% |
| expressions/load/paint | 3740 | 0% | 0% | −4% |
| large/load/paint | 1064 | 0% | +2% | 🟢 **−12%** |
| manyPages/load/paint | 496 | +1% | +1% | −2% |
| manyPages/pages/next10 | 286 | +1% | 0% | −4% |
| records-10k/load/paint | 1187 | +1% | 🟢 **−16%** | 🟢 **−38%** |
| records-10k/records/edit-cell@orders | 253 | −1% | 🟢 **−16%** | 🟢 **−19%** |
| records-10k/records/sort-header@orders | 241 | +1% | 🟢 **−19%** | 🟢 **−18%** |
| records-1k/load/paint | 1384 | 0% | −5% | 🟢 **−11%** |
| records-plain/records/sort-header@orders30 | 141 | +1% | −1% | 0% |
| records-plain/records/sort-header@ordersPaged | 46.1 | 0% | −2% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 623.63 | 621.43 | 626.91 | 🔴 **311.9** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −16% | −17%..−14% | −16% | −15% | −17% | −15% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −16% | −19%..−14% | −16% | −15% | −17% | −19% | −17% | 🟢 |
| records-10k/records/sort-header@orders | −19% | −22%..−14% | −18% | −19% | −17% | −21% | −16% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −13%..−10% | −12% | −11% | −11% | −11% | −12% | 🟢 |
| complexLogic/answer/type | −16% | −19%..−14% | −18% | −15% | −16% | −17% | −17% | 🟢 |
| large/load/paint | −12% | −12%..−11% | −11% | −12% | −12% | −11% | −12% | 🟢 |
| records-10k/load/paint | −38% | −40%..−37% | −39% | −37% | −38% | −39% | −38% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −23%..−16% | −17% | −21% | −20% | −18% | −22% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −20%..−16% | −18% | −18% | −17% | −19% | −17% | 🟢 |
| records-1k/load/paint | −11% | −14%..−8% | −13% | −10% | −10% | −11% | −13% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 318.66 → 323.92 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 321.13 → 324.58 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 297.46 → 321.08 (heap), blinkHeapGrowth -2.16 → -2.3 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 134.08 → 135.08 (heap), blinkHeapGrowth 1.83 → 0.67 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 135.33 → 135.14 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 144.08 → 135.17 (heap), blinkHeapGrowth 0.67 → -34.92 (heap)
- records-10k/load/paint (7D): expressionRuns 80912 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 63.76 → 62.82 (heap)
- records-10k/records/edit-cell@orders (7D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 63.12 → 59.52 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 66.28 → 61.13 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth -25.11 → -30.04 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth -25.02 → -29.41 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth -23.12 → -29.96 (heap)
- records-1k/load/paint (7D): expressionRuns 8912 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 168.55 → 167.44 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 163.22 → 167.62 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 161.61 → 167.4 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 91.06 → 90.88 (heap), blinkHeapGrowth 8.86 → -18.17 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 91.04 → 92.08 (heap), blinkHeapGrowth -23.13 → -19.02 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 91.65 → 90.93 (heap), blinkHeapGrowth -18.32 → -19.23 (heap)

Δ = today / build − 1.
