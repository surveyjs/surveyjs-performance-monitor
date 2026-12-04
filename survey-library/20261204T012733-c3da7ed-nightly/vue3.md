# survey-library · vue3 · 04.12.2026 01:27 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47243594995

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 398 | +1% | 🟢 **−13%** | 🟢 **−11%** |
| complexLogic/answer/type | 328 | −1% | 🟢 **−20%** | 🟢 **−14%** |
| complexLogic/load/paint | 2429 | −3% | −6% | −5% |
| expressions/load/paint | 3630 | −1% | 0% | −4% |
| large/load/paint | 760 | 0% | 0% | −9% |
| manyPages/load/paint | 786 | 0% | +1% | −1% |
| manyPages/pages/next10 | 388 | +3% | −3% | −1% |
| records-10k/load/paint | 2330 | −7% | −7% | 🟢 **−27%** |
| records-10k/records/edit-cell@orders | 553 | +1% | −2% | +1% |
| records-10k/records/sort-header@orders | 514 | −1% | −1% | 🟢 **−50%** |
| records-1k/load/paint | 1090 | −3% | −2% | 🟢 **−10%** |
| records-plain/records/sort-header@orders30 | 168 | 0% | −1% | 🟢 **−76%** |
| records-plain/records/sort-header@ordersPaged | 50.7 | +4% | +2% | 🟢 **−73%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 622.58 | 630.24 | 629.23 | 🔴 **219.83** |
|  | blinkHeapGrowth | 25.85 | = | = | 🔴 **7.09** |
| records-plain/records/sort-header@orders30 | jsHeapGrowth | 166.96 | 163.1 | 163.95 | 🟢 **348.5** |
|  | blinkHeapGrowth | 36.12 | = | = | 🔴 **-66.69** |
| records-plain/records/sort-header@ordersPaged | jsHeapGrowth | 89.34 | 89.88 | 93.26 | 🟢 **253.73** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −18%..−5% | −6% | −14% | −13% | −14% | −13% | 🟢 |
| complexLogic/answer/type | −20% | −26%..−11% | −22% | −21% | −15% | −14% | −21% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −14%..−9% | −13% | −13% | −10% | −11% | −12% | 🟢 |
| complexLogic/answer/type | −14% | −15%..−13% | −14% | −13% | −14% | −15% | −14% | 🟢 |
| records-10k/load/paint | −27% | −28%..−26% | −27% | −27% | −27% | −27% | −27% | 🟢 |
| records-10k/records/sort-header@orders | −50% | −52%..−49% | −50% | −50% | −51% | −51% | −51% | 🟢 |
| records-1k/load/paint | −10% | −13%..−7% | −12% | −8% | −10% | −11% | −11% | 🟢 |
| records-plain/records/sort-header@orders30 | −76% | −76%..−74% | −75% | −76% | −75% | −76% | −75% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −73% | −75%..−71% | −74% | −73% | −74% | −72% | −72% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 325.17 → 321.23 (heap), blinkHeapGrowth -23.37 → -22.6 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 342.24 → 326.2 (heap), blinkHeapGrowth -25.36 → -24.43 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 305.75 → 322.85 (heap), blinkHeapGrowth -25.51 → -24.78 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 134.85 → 135 (heap), blinkHeapGrowth 2.21 → 2.37 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 134.74 → 134.57 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 141.16 → 133.78 (heap), blinkHeapGrowth 2.3 → 2.38 (heap)
- records-10k/load/paint (1D): expressionRuns 80912 → 60922 (work)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/edit-cell@orders (1D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 62.21 → 59.85 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 68.41 → 62.17 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 63.68 → 64.17 (heap), blinkHeapGrowth -3.41 → -3.55 (heap)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (1D): expressionRuns 8912 → 6922 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work), blinkHeapGrowth 3.55 → 8.86 (heap)

Δ = today / build − 1.
