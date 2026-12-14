# survey-library · angular · 14.12.2026 01:15 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49190443274

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 834 | = today | 0% | 🟢 **−12%** |
| complexLogic/answer/type | 464 | = today | 🟢 **−12%** | 🟢 **−25%** |
| complexLogic/load/paint | 1310 | = today | 🟢 **−11%** | 🟢 **−17%** |
| expressions/load/paint | 3810 | = today | 0% | −3% |
| large/load/paint | 772 | = today | −1% | 🟢 **−11%** |
| manyPages/load/paint | 879 | = today | 0% | −4% |
| manyPages/pages/next10 | 341 | = today | −2% | −6% |
| records-10k/load/paint | 1288 | = today | −9% | 🟢 **−37%** |
| records-10k/records/edit-cell@orders | 283 | = today | −15% | 🟢 **−32%** |
| records-10k/records/sort-header@orders | 219 | = today | 🟢 **−18%** | 🟢 **−22%** |
| records-1k/load/paint | 1145 | = today | −3% | 🟢 **−14%** |
| records-plain/records/sort-header@orders30 | 126 | = today | −2% | 🟢 **−34%** |
| records-plain/records/sort-header@ordersPaged | 44.3 | = today | −1% | 🟢 **−29%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | jsHeapGrowth | 75.31 | — | 73.81 | 🟢 **121.36** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 530.845 | — | 533.33 | 🔴 **294.08** |
| records-plain/records/sort-header@ordersPaged | blinkHeapGrowth | -39.12 | — | -37.52 | 🟢 **10.35** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −12% | −18%..−6% | −15% | −15% | −10% | −15% | −9% | 🟢 |
| complexLogic/load/paint | −11% | −13%..−10% | −11% | −12% | −10% | −12% | −12% | 🟢 |
| records-10k/records/edit-cell@orders | −15% | −32%..+6% | −13% | −24% | −1% | −23% | −13% | 🔴 |
| records-10k/records/sort-header@orders | −18% | −19%..−14% | −15% | −16% | −16% | −18% | −18% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−10% | −11% | −11% | −12% | −13% | −13% | 🟢 |
| complexLogic/answer/type | −25% | −31%..−20% | −22% | −27% | −29% | −26% | −25% | 🟢 |
| complexLogic/load/paint | −17% | −18%..−16% | −16% | −16% | −17% | −17% | −17% | 🟢 |
| large/load/paint | −11% | −12%..−11% | −12% | −11% | −12% | −11% | −12% | 🟢 |
| records-10k/load/paint | −37% | −38%..−36% | −37% | −36% | −37% | −36% | −37% | 🟢 |
| records-10k/records/edit-cell@orders | −32% | −35%..−29% | −35% | −31% | −32% | −32% | −31% | 🟢 |
| records-10k/records/sort-header@orders | −22% | −26%..−18% | −19% | −24% | −21% | −23% | −22% | 🟢 |
| records-1k/load/paint | −14% | −15%..−12% | −14% | −15% | −14% | −14% | −13% | 🟢 |
| records-plain/records/sort-header@orders30 | −34% | −35%..−32% | −33% | −33% | −35% | −35% | −33% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −29% | −33%..−27% | −30% | −29% | −30% | −32% | −30% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (7D): jsHeapGrowth 283.34 → 310.06 (heap), blinkHeapGrowth -2.22 → -2.23 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 343.21 → 307.31 (heap), blinkHeapGrowth -2.08 → -2.23 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (7D): jsHeapGrowth 201.94 → 202.14 (heap), blinkHeapGrowth -65.34 → -60.79 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 190.65 → 201.69 (heap), blinkHeapGrowth 0.66 → 0.68 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 31.52 → 26.57 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 31.12 → 26.57 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 162.52 → 165.84 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 159.09 → 165.52 (heap), blinkHeapGrowth 36.06 → 31.99 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 103.71 → 104.74 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 96.5 → 105.41 (heap)

Δ = today / build − 1.
