# survey-library · vue3 · 24.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51479083311

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 739 | 0% | 0% | 🟢 **−11%** |
| complexLogic/answer/type | 271 | −2% | −1% | 🟢 **−29%** |
| complexLogic/load/paint | 1475 | +2% | +5% | 🟢 **−15%** |
| expressions/load/paint | 3548 | 0% | −2% | −7% |
| large/load/paint | 557 | 0% | 0% | −5% |
| manyPages/load/paint | 904 | 0% | +1% | 0% |
| manyPages/pages/next10 | 406 | +2% | +2% | +4% |
| records-10k/load/paint | 1304 | −1% | 0% | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 344 | −2% | −4% | 🟢 **−22%** |
| records-10k/records/sort-header@orders | 350 | +2% | −6% | 🟢 **−23%** |
| records-1k/load/paint | 760 | 0% | −4% | −7% |
| records-plain/records/sort-header@orders30 | 142 | −1% | 🟢 **−10%** | 🟢 **−13%** |
| records-plain/records/sort-header@ordersPaged | 46.8 | −3% | −11% | −9% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -2.58 | = | -2.32 | 🔴 **-25.72** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 627.36 | 629.74 | 622.85 | 🔴 **316.75** |
|  | blinkHeapGrowth | -32.08 | -27.48 | -37.68 | 🟢 **25.85** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −10% | −12%..−7% | −10% | −9% | −10% | −9% | −12% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −13%..−10% | −11% | −12% | −11% | −12% | −12% | 🟢 |
| complexLogic/answer/type | −29% | −35%..−23% | −32% | −27% | −32% | −29% | −26% | 🟢 |
| complexLogic/load/paint | −15% | −19%..−9% | −12% | −15% | −14% | −18% | −13% | 🟢 |
| records-10k/load/paint | −16% | −21%..−9% | −12% | −15% | −15% | −20% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −27%..−20% | −25% | −21% | −25% | −23% | −22% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −25%..−21% | −21% | −24% | −23% | −23% | −23% | 🟢 |
| records-plain/records/sort-header@orders30 | −13% | −17%..−10% | −13% | −14% | −13% | −17% | −12% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 332.1 → 340.45 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 330.05 → 341.04 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 332.12 → 336.57 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 137.16 → 136.92 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 134.93 → 137.04 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 132.82 → 137.78 (heap), blinkHeapGrowth 2.27 → 2.33 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 65.18 → 68.03 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 61.15 → 67.68 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 59.62 → 65.85 (heap), blinkHeapGrowth -32.24 → 0.66 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 171.9 → 172.79 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 169.59 → 172.41 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 161.46 → 173.02 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 95.55 → 95.08 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 92.13 → 94.91 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 90.54 → 95.07 (heap)

Δ = today / build − 1.
