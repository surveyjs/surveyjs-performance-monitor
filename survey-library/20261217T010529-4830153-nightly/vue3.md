# survey-library · vue3 · 17.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49947388445

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 530 | 0% | 0% | 🟢 **−11%** |
| complexLogic/answer/type | 295 | +2% | 🟢 **−15%** | 🟢 **−25%** |
| complexLogic/load/paint | 1327 | 0% | 🟢 **−12%** | 🟢 **−16%** |
| expressions/load/paint | 4780 | +1% | 0% | −3% |
| large/load/paint | 1040 | 0% | 0% | 🟢 **−9%** |
| manyPages/load/paint | 499 | −1% | +1% | −2% |
| manyPages/pages/next10 | 281 | −1% | +1% | −3% |
| records-10k/load/paint | 1459 | 0% | +1% | 🟢 **−33%** |
| records-10k/records/edit-cell@orders | 247 | −1% | 0% | 🟢 **−18%** |
| records-10k/records/sort-header@orders | 367 | −2% | +4% | 🟢 **−16%** |
| records-1k/load/paint | 1052 | −1% | −1% | −8% |
| records-plain/records/sort-header@orders30 | 179 | +2% | 0% | −1% |
| records-plain/records/sort-header@ordersPaged | 45.1 | 0% | −1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 623.91 | 622.17 | 621.86 | 🔴 **308.23** |
|  | blinkHeapGrowth | -37.48 | -42.53 | -35.62 | 🟢 **25.99** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −15% | −19%..−11% | −15% | −17% | −17% | −14% | −13% | 🟢 |
| complexLogic/load/paint | −12% | −14%..−10% | −12% | −12% | −11% | −12% | −14% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −12%..−11% | −12% | −12% | −11% | −11% | −12% | 🟢 |
| complexLogic/answer/type | −25% | −29%..−23% | −28% | −26% | −27% | −25% | −24% | 🟢 |
| complexLogic/load/paint | −16% | −16%..−15% | −15% | −16% | −16% | −16% | −16% | 🟢 |
| large/load/paint | −9% | −11%..−8% | −10% | −9% | −9% | −9% | −8% | 🟢 |
| records-10k/load/paint | −33% | −34%..−32% | −33% | −33% | −33% | −32% | −32% | 🟢 |
| records-10k/records/edit-cell@orders | −18% | −19%..−18% | −19% | −19% | −18% | −19% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −16% | −22%..−11% | −20% | −16% | −14% | −15% | −18% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 330.12 → 331.99 (heap), blinkHeapGrowth -21.02 → -19.61 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 328.47 → 324.7 (heap), blinkHeapGrowth -27.75 → -20.87 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 322.94 → 328.61 (heap), blinkHeapGrowth 5.88 → -19.34 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 137.15 → 135.78 (heap), blinkHeapGrowth 0.72 → 1.83 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 134.44 → 135.59 (heap), blinkHeapGrowth 1.83 → 1.78 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 145.98 → 135.11 (heap), blinkHeapGrowth 1.79 → 0.72 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 61.59 → 59.12 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 58.91 → 57.48 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 73.77 → 58.62 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 169.51 → 168.87 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 167.59 → 168.5 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 161.85 → 170.42 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 91.65 → 92.05 (heap), blinkHeapGrowth -16.15 → -16.25 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 92.47 → 91.21 (heap), blinkHeapGrowth -18.83 → -16.17 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 92.03 → 91.14 (heap), blinkHeapGrowth -19.55 → -19.89 (heap)

Δ = today / build − 1.
