# survey-library · angular · 11.12.2026 01:12 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48688133283

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 434 | 0% | 0% | 🟢 **−12%** |
| complexLogic/answer/type | 527 | −2% | 0% | 🟢 **−14%** |
| complexLogic/load/paint | 2623 | 0% | +1% | −6% |
| expressions/load/paint | 3857 | 0% | 0% | −2% |
| large/load/paint | 1049 | 0% | −1% | 🟢 **−10%** |
| manyPages/load/paint | 523 | −1% | −1% | −2% |
| manyPages/pages/next10 | 392 | −2% | 0% | −5% |
| records-10k/load/paint | 1379 | 0% | −8% | 🟢 **−33%** |
| records-10k/records/edit-cell@orders | 277 | +1% | −9% | 🟢 **−32%** |
| records-10k/records/sort-header@orders | 383 | 0% | 🟢 **−19%** | 🟢 **−23%** |
| records-1k/load/paint | 843 | 0% | −1% | 🟢 **−10%** |
| records-plain/records/sort-header@orders30 | 148 | −1% | 0% | 🟢 **−33%** |
| records-plain/records/sort-header@ordersPaged | 46 | −1% | +1% | 🟢 **−32%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | jsHeapGrowth | 74.84 | 73.03 | 73.98 | 🟢 **119.38** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 532.16 | 532.52 | 532.95 | 🔴 **293.27** |
|  | blinkHeapGrowth | -42.3 | -42.33 | 🟢 **26.91** | 🟢 **27.05** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/records/edit-cell@orders | −9% | −21%..+2% | −6% | −15% | −9% | −4% | −16% | 🔴 |
| records-10k/records/sort-header@orders | −19% | −23%..−15% | −21% | −21% | −19% | −17% | −18% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−10% | −12% | −12% | −11% | −12% | −13% | 🟢 |
| complexLogic/answer/type | −14% | −20%..−9% | −17% | −14% | −11% | −17% | −14% | 🟢 |
| large/load/paint | −10% | −11%..−9% | −9% | −10% | −10% | −10% | −10% | 🟢 |
| records-10k/load/paint | −33% | −36%..−31% | −34% | −35% | −32% | −34% | −33% | 🟢 |
| records-10k/records/edit-cell@orders | −32% | −35%..−29% | −35% | −33% | −30% | −31% | −32% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −27%..−16% | −24% | −22% | −21% | −24% | −18% | 🟢 |
| records-1k/load/paint | −10% | −12%..−9% | −11% | −10% | −11% | −11% | −10% | 🟢 |
| records-plain/records/sort-header@orders30 | −33% | −35%..−29% | −33% | −31% | −31% | −31% | −34% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −32% | −35%..−27% | −31% | −32% | −32% | −28% | −32% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 277.89 → 280.11 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 277.31 → 281.68 (heap), blinkHeapGrowth -2.22 → -2.2 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 334.39 → 278.36 (heap), blinkHeapGrowth -2.08 → -2.2 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 199.58 → 201.93 (heap), blinkHeapGrowth 58.32 → -0.2 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 201.2 → 200.91 (heap), blinkHeapGrowth 56.06 → 59.74 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 190.52 → 201.41 (heap), blinkHeapGrowth 2.21 → 58.19 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 185.48 → 185.71 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 184.14 → 185.35 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 159.41 → 185.93 (heap), blinkHeapGrowth 35.25 → 36.06 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 104.63 → 104.57 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 103.9 → 104.4 (heap), blinkHeapGrowth -34.43 → 9.76 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 96.39 → 104.55 (heap), blinkHeapGrowth 10.35 → -38.77 (heap)

Δ = today / build − 1.
