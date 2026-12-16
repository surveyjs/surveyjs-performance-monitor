# survey-library · angular · 16.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49689527381

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 605 | +3% | +2% | 🟢 **−14%** |
| complexLogic/answer/type | 287 | 0% | 🟢 **−15%** | 🟢 **−28%** |
| complexLogic/load/paint | 1453 | 0% | −7% | 🟢 **−15%** |
| expressions/load/paint | 3992 | −1% | +1% | −3% |
| large/load/paint | 913 | 0% | 0% | 🟢 **−11%** |
| manyPages/load/paint | 514 | 0% | 0% | −3% |
| manyPages/pages/next10 | 611 | 0% | −2% | −7% |
| records-10k/load/paint | 1281 | 0% | +1% | 🟢 **−36%** |
| records-10k/records/edit-cell@orders | 254 | −1% | −2% | 🟢 **−33%** |
| records-10k/records/sort-header@orders | 222 | −2% | +2% | 🟢 **−24%** |
| records-1k/load/paint | 1458 | −1% | 0% | 🟢 **−13%** |
| records-plain/records/sort-header@orders30 | 98 | −2% | 0% | 🟢 **−36%** |
| records-plain/records/sort-header@ordersPaged | 43.6 | −1% | +1% | 🟢 **−31%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | jsHeapGrowth | 74.1 | 74.54 | 75.38 | 🟢 **120.64** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 531.5 | 532.09 | 533.1 | 🔴 **294.21** |
| records-plain/records/sort-header@ordersPaged | blinkHeapGrowth | -39.01 | -38.91 | -39.37 | 🟢 **10.35** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −15% | −19%..−10% | −13% | −12% | −18% | −16% | −14% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −21%..−3% | −15% | −4% | −13% | −14% | −15% | 🟢 |
| complexLogic/answer/type | −28% | −36%..−20% | −30% | −29% | −21% | −29% | −31% | 🟢 |
| complexLogic/load/paint | −15% | −17%..−13% | −15% | −15% | −15% | −13% | −15% | 🟢 |
| large/load/paint | −11% | −12%..−10% | −12% | −10% | −11% | −12% | −11% | 🟢 |
| records-10k/load/paint | −36% | −38%..−35% | −37% | −36% | −35% | −36% | −37% | 🟢 |
| records-10k/records/edit-cell@orders | −33% | −36%..−31% | −33% | −34% | −35% | −32% | −34% | 🟢 |
| records-10k/records/sort-header@orders | −24% | −25%..−22% | −24% | −23% | −24% | −23% | −25% | 🟢 |
| records-1k/load/paint | −13% | −14%..−12% | −12% | −13% | −13% | −13% | −13% | 🟢 |
| records-plain/records/sort-header@orders30 | −36% | −38%..−33% | −36% | −37% | −35% | −34% | −36% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −31% | −33%..−30% | −32% | −31% | −33% | −31% | −31% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 312.1 → 313.8 (heap), blinkHeapGrowth -22.56 → -27.13 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 272.83 → 314 (heap), blinkHeapGrowth -2.2 → -7.08 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 342.46 → 310.43 (heap), blinkHeapGrowth -2.08 → -23.6 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 196.19 → 197.63 (heap), blinkHeapGrowth 3.56 → 3.71 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 197.87 → 197.78 (heap), blinkHeapGrowth -0.2 → 0.23 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 189.06 → 198.08 (heap), blinkHeapGrowth 2.62 → 0.43 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 31.12 → 26.57 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 141.4 → 140.99 (heap), blinkHeapGrowth 9.94 → 21.41 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 139.73 → 141.37 (heap), blinkHeapGrowth 9.88 → 9.94 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 135.14 → 141.38 (heap), blinkHeapGrowth 31.99 → 9.95 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 104.83 → 105 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 104.68 → 105.34 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 98.01 → 105.08 (heap)

Δ = today / build − 1.
