# survey-library · vue3 · 25.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51698862174

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 548 | +1% | 0% | 🟢 **−12%** |
| complexLogic/answer/type | 286 | −1% | −1% | 🟢 **−31%** |
| complexLogic/load/paint | 2501 | +1% | +1% | 🟢 **−15%** |
| expressions/load/paint | 4517 | +1% | +1% | −4% |
| large/load/paint | 569 | +4% | +6% | +2% |
| manyPages/load/paint | 514 | +4% | +3% | +3% |
| manyPages/pages/next10 | 482 | +4% | +5% | +5% |
| records-10k/load/paint | 1399 | +2% | −2% | 🟢 **−12%** |
| records-10k/records/edit-cell@orders | 250 | −2% | −4% | 🟢 **−23%** |
| records-10k/records/sort-header@orders | 382 | +2% | −5% | 🟢 **−24%** |
| records-1k/load/paint | 989 | 0% | −4% | −8% |
| records-plain/records/sort-header@orders30 | 91.8 | +1% | −8% | 🟢 **−16%** |
| records-plain/records/sort-header@ordersPaged | 44.1 | −1% | −11% | −11% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 627.43 | 625.81 | 624.01 | 🔴 **469.67** |
|  | blinkHeapGrowth | -31.2 | -32.08 | -42.14 | 🟢 **25.85** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −17%..−8% | −10% | −12% | −15% | −12% | −14% | 🟢 |
| complexLogic/answer/type | −31% | −37%..−26% | −30% | −35% | −31% | −33% | −29% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−13% | −15% | −14% | −15% | −14% | −14% | 🟢 |
| records-10k/load/paint | −12% | −19%..−7% | −15% | −14% | −9% | −16% | −12% | 🟢 |
| records-10k/records/edit-cell@orders | −23% | −25%..−21% | −23% | −24% | −22% | −23% | −22% | 🟢 |
| records-10k/records/sort-header@orders | −24% | −26%..−22% | −23% | −26% | −24% | −23% | −24% | 🟢 |
| records-plain/records/sort-header@orders30 | −16% | −19%..−11% | −16% | −14% | −18% | −14% | −14% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 343.25 → 346.46 (heap), blinkHeapGrowth -21.24 → -16.86 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 326.19 → 343.97 (heap), blinkHeapGrowth -21.02 → -19.19 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 336.8 → 344.43 (heap), blinkHeapGrowth -2.3 → -2.58 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 136.84 → 138.5 (heap), blinkHeapGrowth 1.86 → 1.65 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 135.04 → 136.57 (heap), blinkHeapGrowth 1.96 → 1.71 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 134.63 → 137.63 (heap), blinkHeapGrowth 1.91 → 1.7 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 66.12 → 66.49 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 58.39 → 66.87 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 59.3 → 69.09 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 122.69 → 123.95 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 122.21 → 123.48 (heap), blinkHeapGrowth 41.17 → 26.92 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 115.82 → 123.88 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 94.73 → 94.13 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 92.39 → 93.8 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 89.39 → 94.32 (heap)

Δ = today / build − 1.
