# survey-library · angular · 10.12.2026 01:12 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48446444618

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 433 | −2% | 0% | 🟢 **−12%** |
| complexLogic/answer/type | 519 | +1% | −2% | 🟢 **−16%** |
| complexLogic/load/paint | 2710 | 0% | −2% | −6% |
| expressions/load/paint | 4593 | 0% | 0% | −3% |
| large/load/paint | 562 | −1% | 0% | 🟢 **−10%** |
| manyPages/load/paint | 529 | +1% | +1% | −3% |
| manyPages/pages/next10 | 371 | +2% | 0% | −2% |
| records-10k/load/paint | 1255 | 0% | 🟢 **−15%** | 🟢 **−37%** |
| records-10k/records/edit-cell@orders | 346 | +1% | 🟢 **−14%** | 🟢 **−32%** |
| records-10k/records/sort-header@orders | 373 | −2% | 🟢 **−20%** | 🟢 **−23%** |
| records-1k/load/paint | 845 | 0% | −3% | 🟢 **−11%** |
| records-plain/records/sort-header@orders30 | 98.3 | −1% | 0% | 🟢 **−36%** |
| records-plain/records/sort-header@ordersPaged | 43.4 | 0% | +1% | 🟢 **−25%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| manyPages/pages/next10 | blinkHeapGrowth | -16.06 | -67.35 | -14.82 | 🟢 **58.29** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 75.32 | 76.13 | 73.24 | 🟢 **118.87** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 532.3 | 532.32 | 534.05 | 🔴 **293.24** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −15% | −17%..−14% | −16% | −14% | −15% | −16% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −14% | −17%..−10% | −14% | −15% | −11% | −15% | −12% | 🟢 |
| records-10k/records/sort-header@orders | −20% | −22%..−18% | −20% | −20% | −21% | −19% | −19% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−11% | −14% | −11% | −12% | −13% | −12% | 🟢 |
| complexLogic/answer/type | −16% | −19%..−13% | −17% | −18% | −15% | −14% | −16% | 🟢 |
| large/load/paint | −10% | −12%..−9% | −10% | −11% | −10% | −10% | −11% | 🟢 |
| records-10k/load/paint | −37% | −37%..−36% | −36% | −37% | −36% | −37% | −37% | 🟢 |
| records-10k/records/edit-cell@orders | −32% | −34%..−30% | −33% | −34% | −32% | −31% | −31% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −28%..−19% | −21% | −23% | −25% | −26% | −21% | 🟢 |
| records-1k/load/paint | −11% | −11%..−10% | −11% | −11% | −11% | −11% | −11% | 🟢 |
| records-plain/records/sort-header@orders30 | −36% | −38%..−34% | −37% | −35% | −35% | −36% | −37% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −25% | −28%..−21% | −24% | −23% | −24% | −27% | −25% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 281.62 → 278.78 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 310.4 → 275.98 (heap), blinkHeapGrowth -2.22 → -2.2 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 333.14 → 281.5 (heap), blinkHeapGrowth -2.08 → -2.2 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 201.19 → 201.37 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 201.42 → 201.62 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 190.17 → 201.08 (heap)
- records-10k/load/paint (7D): expressionRuns 80912 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/records/edit-cell@orders (7D): expressionRuns 20784 → 20184 (work), blinkHeapGrowth -32.91 → 0.66 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), blinkHeapGrowth -29.48 → 0.66 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 26.91 → -42.24 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 27.05 → 22.72 (heap)
- records-1k/load/paint (7D): expressionRuns 8912 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 139.5 → 139.52 (heap), blinkHeapGrowth 21.22 → 9.91 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 136.98 → 139.58 (heap), blinkHeapGrowth 10.87 → 9.95 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 135.39 → 139.88 (heap), blinkHeapGrowth 31.99 → 26.88 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 104.56 → 104.44 (heap), blinkHeapGrowth -39.34 → -38.95 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 102.14 → 104.93 (heap), blinkHeapGrowth -37.45 → -38.91 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 96.88 → 105.18 (heap), blinkHeapGrowth 9.9 → -39.36 (heap)

Δ = today / build − 1.
