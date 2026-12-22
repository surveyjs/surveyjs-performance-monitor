# survey-library · vue3 · 22.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50941357007

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 523 | +1% | +1% | 🟢 **−9%** |
| complexLogic/answer/type | 423 | 0% | −1% | 🟢 **−27%** |
| complexLogic/load/paint | 1273 | +1% | +1% | 🟢 **−16%** |
| expressions/load/paint | 3717 | 0% | 0% | −5% |
| large/load/paint | 588 | +2% | −1% | −5% |
| manyPages/load/paint | 800 | −1% | +1% | 0% |
| manyPages/pages/next10 | 315 | +3% | +4% | +4% |
| records-10k/load/paint | 1161 | +1% | −3% | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 238 | −1% | −6% | 🟢 **−23%** |
| records-10k/records/sort-header@orders | 224 | −1% | −9% | 🟢 **−22%** |
| records-1k/load/paint | 748 | 0% | −5% | −9% |
| records-plain/records/sort-header@orders30 | 152 | −1% | 🟢 **−12%** | 🟢 **−15%** |
| records-plain/records/sort-header@ordersPaged | 66.6 | −1% | −8% | −6% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 629.18 | 627.37 | 621.71 | 🔴 **317.61** |
|  | blinkHeapGrowth | 25.51 | = | 🔴 **-33.46** | -25.13 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −12% | −16%..−10% | −14% | −14% | −12% | −13% | −12% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −9% | −15%..−4% | −8% | −13% | −12% | −8% | −8% | 🟢 |
| complexLogic/answer/type | −27% | −30%..−26% | −27% | −28% | −27% | −29% | −29% | 🟢 |
| complexLogic/load/paint | −16% | −19%..−13% | −17% | −18% | −17% | −15% | −15% | 🟢 |
| records-10k/load/paint | −16% | −19%..−13% | −17% | −18% | −15% | −14% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −23% | −24%..−21% | −23% | −24% | −22% | −23% | −23% | 🟢 |
| records-10k/records/sort-header@orders | −22% | −27%..−19% | −23% | −22% | −21% | −26% | −23% | 🟢 |
| records-plain/records/sort-header@orders30 | −15% | −19%..−11% | −14% | −16% | −17% | −16% | −13% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 332.59 → 332.29 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 330.31 → 332.25 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 337.53 → 335.3 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 135.55 → 133.64 (heap), blinkHeapGrowth -3.18 → -11.59 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 135.01 → 133.92 (heap), blinkHeapGrowth -2.05 → 5.82 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 133.7 → 134.08 (heap), blinkHeapGrowth -46.66 → 4.78 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 65.67 → 63.49 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 58.7 → 61.42 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 58.62 → 63.28 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 171.59 → 171.82 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 169.84 → 171.08 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 161.32 → 170.98 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 103.78 → 103.52 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 96.61 → 103.36 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 92.81 → 102.9 (heap)

Δ = today / build − 1.
