# survey-library · vue3 · 16.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49689527381

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 606 | 0% | −1% | 🟢 **−10%** |
| complexLogic/answer/type | 260 | −1% | 🟢 **−14%** | 🟢 **−30%** |
| complexLogic/load/paint | 2514 | +1% | 🟢 **−9%** | 🟢 **−15%** |
| expressions/load/paint | 4021 | 0% | 0% | −2% |
| large/load/paint | 553 | 0% | +1% | 🟢 **−8%** |
| manyPages/load/paint | 507 | 0% | −1% | −1% |
| manyPages/pages/next10 | 288 | 0% | 0% | −5% |
| records-10k/load/paint | 1662 | 0% | 0% | 🟢 **−35%** |
| records-10k/records/edit-cell@orders | 252 | 0% | 0% | 🟢 **−19%** |
| records-10k/records/sort-header@orders | 245 | 0% | +4% | 🟢 **−17%** |
| records-1k/load/paint | 1092 | 0% | −1% | −8% |
| records-plain/records/sort-header@orders30 | 102 | −1% | +1% | −1% |
| records-plain/records/sort-header@ordersPaged | 84.1 | +3% | −2% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -2.32 | = | -2.3 | 🔴 **-25.48** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 623.02 | 622.31 | 624.78 | 🔴 **309.06** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −14% | −23%..−3% | −19% | −10% | −13% | −8% | −18% | 🟢 |
| complexLogic/load/paint | −9% | −10%..−9% | −9% | −9% | −9% | −9% | −9% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −16%..−7% | −15% | −12% | −9% | −13% | −10% | 🟢 |
| complexLogic/answer/type | −30% | −33%..−27% | −31% | −30% | −28% | −32% | −31% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−14% | −16% | −15% | −15% | −16% | −14% | 🟢 |
| large/load/paint | −8% | −13%..−5% | −7% | −11% | −11% | −7% | −10% | 🟢 |
| records-10k/load/paint | −35% | −36%..−34% | −36% | −35% | −35% | −36% | −35% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −21%..−17% | −20% | −18% | −18% | −20% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −17% | −20%..−13% | −19% | −16% | −14% | −17% | −17% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 328.22 → 336.46 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 321.1 → 329.22 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 317.09 → 324.44 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 133.92 → 133.27 (heap), blinkHeapGrowth 1.78 → 1.79 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 134.64 → 133.13 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 143.62 → 133.5 (heap), blinkHeapGrowth -37.31 → -42.21 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 60.66 → 61.3 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 62.89 → 59.52 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 74.93 → 60.01 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth -33.46 → -33.34 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth -29.52 → -29.96 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth -23.2 → -29.49 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 122.01 → 121.71 (heap), blinkHeapGrowth 26.92 → 26.88 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 120.36 → 121.94 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 116.01 → 121.86 (heap), blinkHeapGrowth 26.92 → 36.65 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 91.66 → 91.67 (heap), blinkHeapGrowth 35.63 → 36.01 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 90.17 → 91.38 (heap), blinkHeapGrowth 33.85 → 34.54 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 92.09 → 91.54 (heap), blinkHeapGrowth 38.43 → 33.97 (heap)

Δ = today / build − 1.
