# survey-library · angular · 07.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47726775725

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 804 | = today | 🟢 **−10%** | 🟢 **−12%** |
| complexLogic/answer/type | 288 | = today | 🟢 **−17%** | 🟢 **−16%** |
| complexLogic/load/paint | 1504 | = today | −6% | −6% |
| expressions/load/paint | 3911 | = today | 0% | −2% |
| large/load/paint | 569 | = today | 0% | 🟢 **−10%** |
| manyPages/load/paint | 542 | = today | +2% | −3% |
| manyPages/pages/next10 | 381 | = today | +1% | −6% |
| records-10k/load/paint | 1646 | = today | −4% | 🟢 **−27%** |
| records-10k/records/edit-cell@orders | 299 | = today | −4% | 🟢 **−22%** |
| records-10k/records/sort-header@orders | 461 | = today | −2% | −8% |
| records-1k/load/paint | 879 | = today | −1% | 🟢 **−11%** |
| records-plain/records/sort-header@orders30 | 99.7 | = today | −2% | 🟢 **−37%** |
| records-plain/records/sort-header@ordersPaged | 81.4 | = today | 0% | 🟢 **−31%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 276.07 | — | 🟢 **394.63** | 317.2 |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 72.525 | — | 73.73 | 🟢 **116.58** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 532.44 | — | 530.74 | 🔴 **302.7** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −12%..−7% | −12% | −10% | −9% | −10% | −9% | 🟢 |
| complexLogic/answer/type | −17% | −18%..−16% | −16% | −17% | −17% | −16% | −17% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−10% | −13% | −12% | −11% | −13% | −13% | 🟢 |
| complexLogic/answer/type | −16% | −18%..−14% | −17% | −15% | −18% | −15% | −16% | 🟢 |
| large/load/paint | −10% | −13%..−7% | −11% | −9% | −11% | −8% | −11% | 🟢 |
| records-10k/load/paint | −27% | −29%..−23% | −23% | −27% | −26% | −27% | −27% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −25%..−18% | −23% | −21% | −22% | −23% | −18% | 🟢 |
| records-1k/load/paint | −11% | −12%..−10% | −11% | −10% | −11% | −11% | −11% | 🟢 |
| records-plain/records/sort-header@orders30 | −37% | −39%..−35% | −36% | −38% | −36% | −38% | −38% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −31% | −35%..−27% | −30% | −30% | −34% | −29% | −32% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), blinkHeapGrowth -2.22 → -24.4 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), blinkHeapGrowth -2.08 → -27.66 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (7D): jsHeapGrowth 201.99 → 199.52 (heap), blinkHeapGrowth -3.73 → -10.11 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 196.99 → 200.96 (heap), blinkHeapGrowth 52.08 → -8.07 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 27.05 → 26.91 (heap)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 136.27 → 138.83 (heap), blinkHeapGrowth 26.92 → 20.51 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 147.4 → 139.29 (heap), blinkHeapGrowth 31.99 → 20.56 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 106.95 → 107.16 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 120.06 → 102.2 (heap)

Δ = today / build − 1.
