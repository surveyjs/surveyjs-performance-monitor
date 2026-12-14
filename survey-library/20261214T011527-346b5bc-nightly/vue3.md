# survey-library · vue3 · 14.12.2026 01:15 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49190443274

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 393 | = today | 0% | 🟢 **−11%** |
| complexLogic/answer/type | 294 | = today | 🟢 **−11%** | 🟢 **−28%** |
| complexLogic/load/paint | 1688 | = today | 🟢 **−11%** | 🟢 **−15%** |
| expressions/load/paint | 3575 | = today | 0% | −3% |
| large/load/paint | 1022 | = today | 0% | 🟢 **−11%** |
| manyPages/load/paint | 484 | = today | −1% | −2% |
| manyPages/pages/next10 | 296 | = today | −1% | −3% |
| records-10k/load/paint | 1204 | = today | −9% | 🟢 **−36%** |
| records-10k/records/edit-cell@orders | 276 | = today | 🟢 **−17%** | 🟢 **−19%** |
| records-10k/records/sort-header@orders | 231 | = today | 🟢 **−20%** | 🟢 **−16%** |
| records-1k/load/paint | 1184 | = today | −2% | 🟢 **−9%** |
| records-plain/records/sort-header@orders30 | 181 | = today | 0% | +1% |
| records-plain/records/sort-header@ordersPaged | 85.3 | = today | −1% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -2.32 | — | 🔴 **-24.64** | 🔴 **-30.79** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 622.35 | — | 623.8 | 🔴 **307.38** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −11% | −17%..−8% | −9% | −12% | −15% | −12% | −13% | 🟢 |
| complexLogic/load/paint | −11% | −15%..−4% | −8% | −11% | −8% | −13% | −7% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −25%..−9% | −22% | −13% | −16% | −16% | −20% | 🟢 |
| records-10k/records/sort-header@orders | −20% | −25%..−13% | −20% | −16% | −19% | −24% | −18% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −13%..−9% | −11% | −9% | −11% | −12% | −11% | 🟢 |
| complexLogic/answer/type | −28% | −32%..−24% | −26% | −28% | −27% | −28% | −31% | 🟢 |
| complexLogic/load/paint | −15% | −21%..−9% | −18% | −13% | −13% | −14% | −19% | 🟢 |
| large/load/paint | −11% | −12%..−10% | −11% | −11% | −11% | −11% | −11% | 🟢 |
| records-10k/load/paint | −36% | −38%..−34% | −35% | −36% | −37% | −36% | −35% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −27%..−8% | −19% | −10% | −21% | −18% | −22% | 🟢 |
| records-10k/records/sort-header@orders | −16% | −23%..−10% | −15% | −21% | −17% | −18% | −13% | 🟢 |
| records-1k/load/paint | −9% | −14%..−5% | −13% | −9% | −9% | −10% | −7% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (7D): jsHeapGrowth 326.29 → 332.26 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 316.15 → 328.5 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (7D): jsHeapGrowth 134.83 → 133.72 (heap), blinkHeapGrowth -46.84 → -44.98 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 143.51 → 133.94 (heap), blinkHeapGrowth -33.08 → -44.76 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 60.03 → 58.96 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 73.36 → 59.58 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 30.06 → -29.96 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth -21.32 → -29.96 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 166.53 → 168.89 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 161.72 → 169.96 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 87.65 → 91.14 (heap), blinkHeapGrowth 42.27 → 37.07 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 93.69 → 91.88 (heap), blinkHeapGrowth 36.97 → 31.83 (heap)

Δ = today / build − 1.
