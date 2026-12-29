# survey-library · vue3 · 29.12.2026 01:10 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52422941717

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 533 | 0% | +1% | 🟢 **−11%** |
| complexLogic/answer/type | 272 | +4% | 0% | 🟢 **−28%** |
| complexLogic/load/paint | 1312 | 0% | +1% | 🟢 **−15%** |
| expressions/load/paint | 3701 | 0% | 0% | +1% |
| large/load/paint | 567 | 0% | +6% | +4% |
| manyPages/load/paint | 510 | 0% | +2% | +3% |
| manyPages/pages/next10 | 517 | 0% | +5% | +8% |
| records-10k/load/paint | 1156 | +1% | +2% | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 254 | −1% | 0% | 🟢 **−23%** |
| records-10k/records/sort-header@orders | 210 | −3% | 0% | 🟢 **−27%** |
| records-1k/load/paint | 740 | +1% | +1% | −8% |
| records-plain/records/sort-header@orders30 | 152 | 0% | +3% | 🟢 **−10%** |
| records-plain/records/sort-header@ordersPaged | 56.5 | +2% | −3% | −11% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -2.58 | -2.58 | -2.32 | 🔴 **-25.21** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −12%..−10% | −11% | −11% | −12% | −11% | −11% | 🟢 |
| complexLogic/answer/type | −28% | −32%..−21% | −23% | −28% | −25% | −30% | −28% | 🟢 |
| complexLogic/load/paint | −15% | −17%..−14% | −16% | −16% | −14% | −15% | −16% | 🟢 |
| records-10k/load/paint | −16% | −19%..−14% | −16% | −18% | −15% | −15% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −23% | −26%..−18% | −25% | −21% | −23% | −20% | −23% | 🟢 |
| records-10k/records/sort-header@orders | −27% | −29%..−24% | −27% | −25% | −27% | −28% | −26% | 🟢 |
| records-plain/records/sort-header@orders30 | −10% | −13%..−8% | −12% | −10% | −10% | −11% | −10% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −11% | −21%..−8% | −19% | −13% | −13% | −16% | −11% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 344.07 → 345.21 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 324.46 → 344.49 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 346.19 → 347.13 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 137.59 → 136.79 (heap), blinkHeapGrowth -19.55 → 31.71 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 134.32 → 139.19 (heap), blinkHeapGrowth 2.23 → -21.28 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 134.33 → 137.34 (heap), blinkHeapGrowth 2.37 → -16.49 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 66.83 → 65.34 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 64.2 → 65.02 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 63.3 → 65.45 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 630.65 → 631.34 (heap), blinkHeapGrowth 25.91 → 25.51 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 630.29 → 630.94 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 625.19 → 630.3 (heap), blinkHeapGrowth -29.41 → 25.51 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 175.66 → 175.88 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 171.35 → 176 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 164.04 → 176.03 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 93.08 → 93.54 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 94.1 → 93.42 (heap), blinkHeapGrowth 8.79 → 8.89 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 92.29 → 93.41 (heap), blinkHeapGrowth 9.01 → 8.89 (heap)

Δ = today / build − 1.
