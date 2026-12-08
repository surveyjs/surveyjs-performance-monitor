# survey-library · vue3 · 08.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47959664207

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 384 | +1% | +1% | 🟢 **−12%** |
| complexLogic/answer/type | 319 | +1% | 🟢 **−14%** | 🟢 **−15%** |
| complexLogic/load/paint | 2693 | +1% | −6% | −6% |
| expressions/load/paint | 3806 | +1% | +1% | −3% |
| large/load/paint | 540 | +1% | −1% | 🟢 **−11%** |
| manyPages/load/paint | 656 | 0% | +2% | −3% |
| manyPages/pages/next10 | 390 | +1% | +1% | −6% |
| records-10k/load/paint | 1171 | 🟢 **−9%** | 🟢 **−17%** | 🟢 **−39%** |
| records-10k/records/edit-cell@orders | 402 | 🟢 **−16%** | 🟢 **−21%** | 🟢 **−19%** |
| records-10k/records/sort-header@orders | 224 | 🟢 **−19%** | 🟢 **−22%** | 🟢 **−18%** |
| records-1k/load/paint | 1247 | −2% | −5% | 🟢 **−12%** |
| records-plain/records/sort-header@orders30 | 103 | +2% | −3% | −2% |
| records-plain/records/sort-header@ordersPaged | 48.2 | −3% | +2% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 622.53 | 622.48 | 630.3 | 🔴 **310.74** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −9% | −11%..−8% | −10% | −11% | −9% | −9% | −10% | 🟢 |
| records-10k/records/edit-cell@orders | −16% | −20%..−13% | −17% | −16% | −14% | −16% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −19% | −22%..−15% | −17% | −18% | −19% | −17% | −21% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −14% | −17%..−8% | −15% | −14% | −13% | −11% | −10% | 🟢 |
| records-10k/load/paint | −17% | −18%..−16% | −17% | −17% | −18% | −17% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −24%..−14% | −21% | −17% | −16% | −22% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −22% | −24%..−19% | −23% | −20% | −20% | −23% | −21% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −12%..−10% | −11% | −12% | −11% | −11% | −11% | 🟢 |
| complexLogic/answer/type | −15% | −20%..−9% | −15% | −17% | −18% | −12% | −12% | 🟢 |
| large/load/paint | −11% | −12%..−9% | −12% | −12% | −10% | −11% | −11% | 🟢 |
| records-10k/load/paint | −39% | −40%..−38% | −39% | −39% | −39% | −39% | −38% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −24%..−13% | −16% | −21% | −17% | −17% | −22% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −22%..−15% | −19% | −20% | −20% | −16% | −18% | 🟢 |
| records-1k/load/paint | −12% | −16%..−9% | −12% | −12% | −11% | −15% | −12% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 318.63 → 319.37 (heap), blinkHeapGrowth -24.34 → -24.65 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 327.86 → 315.47 (heap), blinkHeapGrowth -25.23 → -2.3 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 292.31 → 321.31 (heap), blinkHeapGrowth -25.74 → -24.2 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 134.11 → 134.1 (heap), blinkHeapGrowth 2.32 → 2.33 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 134.18 → 134.5 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 147.03 → 133.73 (heap), blinkHeapGrowth 2.41 → 2.37 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 61 → 59.68 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 64.34 → 59.99 (heap), blinkHeapGrowth 0.66 → -39.32 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 66.29 → 61.56 (heap), blinkHeapGrowth -37.68 → -39.77 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth -24.99 → 29.67 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth -25.08 → 29.67 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 30.43 → 29.67 (heap)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 120.48 → 120.42 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 118.56 → 120.64 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 116.6 → 120.68 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 89.47 → 90.27 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 91.34 → 91.13 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 91.84 → 90.77 (heap)

Δ = today / build − 1.
