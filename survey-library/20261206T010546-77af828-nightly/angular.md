# survey-library · angular · 06.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47591252932

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 483 | = today | −8% | 🟢 **−13%** |
| complexLogic/answer/type | 537 | = today | 🟢 **−12%** | 🟢 **−18%** |
| complexLogic/load/paint | 2688 | = today | −7% | −6% |
| expressions/load/paint | 4172 | = today | −1% | −2% |
| large/load/paint | 792 | = today | 0% | 🟢 **−12%** |
| manyPages/load/paint | 729 | = today | +2% | −5% |
| manyPages/pages/next10 | 362 | = today | +3% | +1% |
| records-10k/load/paint | 1410 | = today | −6% | 🟢 **−32%** |
| records-10k/records/edit-cell@orders | 292 | = today | −4% | 🟢 **−21%** |
| records-10k/records/sort-header@orders | 276 | = today | −2% | −5% |
| records-1k/load/paint | 891 | = today | −1% | 🟢 **−11%** |
| records-plain/records/sort-header@orders30 | 170 | = today | −1% | 🟢 **−34%** |
| records-plain/records/sort-header@ordersPaged | 45 | = today | −1% | 🟢 **−31%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 281.12 | — | 🟢 **388.5** | 312.5 |
| manyPages/pages/next10 | blinkHeapGrowth | -64.005 | — | -77.9 | 🟢 **64.49** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 72.465 | — | 75.11 | 🟢 **116.47** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 532.85 | — | 531.73 | 🔴 **300.1** |
| records-plain/records/sort-header@orders30 | blinkHeapGrowth | 36.06 | — | = | 🟢 **56.11** |
| records-plain/records/sort-header@ordersPaged | blinkHeapGrowth | -36.175 | — | -35.88 | 🟢 **10.35** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −12% | −21%..−4% | −11% | −16% | −8% | −19% | −12% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −17%..−11% | −16% | −14% | −14% | −14% | −12% | 🟢 |
| complexLogic/answer/type | −18% | −19%..−15% | −17% | −17% | −18% | −18% | −16% | 🟢 |
| large/load/paint | −12% | −15%..−10% | −14% | −11% | −11% | −13% | −12% | 🟢 |
| records-10k/load/paint | −32% | −33%..−31% | −32% | −32% | −31% | −32% | −31% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −23%..−18% | −21% | −22% | −19% | −21% | −22% | 🟢 |
| records-1k/load/paint | −11% | −13%..−10% | −11% | −11% | −12% | −12% | −12% | 🟢 |
| records-plain/records/sort-header@orders30 | −34% | −37%..−30% | −32% | −34% | −35% | −36% | −33% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −31% | −33%..−27% | −32% | −32% | −30% | −28% | −31% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), blinkHeapGrowth -2.08 → -2.22 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (7D): jsHeapGrowth 201.38 → 200.13 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 201.7 → 200.6 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 83.62 → 31.12 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 31.12 → 30.76 (heap)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 182.15 → 184.38 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 170.06 → 184.6 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 103.99 → 103.77 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 102.82 → 103.69 (heap)

Δ = today / build − 1.
