# survey-library · vue3 · 19.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50422776518

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 608 | +1% | 0% | 🟢 **−11%** |
| complexLogic/answer/type | 299 | −4% | −2% | 🟢 **−29%** |
| complexLogic/load/paint | 1851 | −1% | 0% | 🟢 **−15%** |
| expressions/load/paint | 4537 | +2% | 0% | −5% |
| large/load/paint | 526 | 0% | −1% | −3% |
| manyPages/load/paint | 657 | 0% | 0% | +4% |
| manyPages/pages/next10 | 479 | −1% | 0% | −2% |
| records-10k/load/paint | 1987 | −3% | −3% | 🟢 **−15%** |
| records-10k/records/edit-cell@orders | 237 | −6% | −6% | 🟢 **−25%** |
| records-10k/records/sort-header@orders | 381 | −4% | −7% | 🟢 **−23%** |
| records-1k/load/paint | 771 | −2% | −4% | −7% |
| records-plain/records/sort-header@orders30 | 154 | 🟢 **−13%** | 🟢 **−13%** | 🟢 **−15%** |
| records-plain/records/sort-header@ordersPaged | 82.4 | −5% | −11% | −8% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 627.88 | 625.56 | 622.29 | 🔴 **314.44** |
|  | blinkHeapGrowth | -34.78 | -36.75 | -34.13 | 🟢 **25.85** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −13% | −17%..−9% | −14% | −12% | −11% | −15% | −14% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −13% | −21%..−7% | −17% | −12% | −16% | −10% | −18% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −12%..−9% | −11% | −11% | −10% | −12% | −11% | 🟢 |
| complexLogic/answer/type | −29% | −32%..−25% | −29% | −30% | −26% | −29% | −30% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−13% | −15% | −15% | −16% | −13% | −15% | 🟢 |
| records-10k/load/paint | −15% | −16%..−13% | −15% | −16% | −14% | −14% | −14% | 🟢 |
| records-10k/records/edit-cell@orders | −25% | −27%..−21% | −26% | −23% | −23% | −26% | −23% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −26%..−19% | −20% | −24% | −22% | −24% | −22% | 🟢 |
| records-plain/records/sort-header@orders30 | −15% | −19%..−11% | −17% | −12% | −14% | −15% | −16% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 325.39 → 335.95 (heap), blinkHeapGrowth -21.15 → -19.31 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 328.11 → 323.42 (heap), blinkHeapGrowth -19.52 → -20.96 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 326.6 → 326.44 (heap), blinkHeapGrowth -2.3 → -20.99 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 134.69 → 134.89 (heap), blinkHeapGrowth 2.15 → 2.13 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 132.12 → 134.93 (heap), blinkHeapGrowth 2.24 → 2.25 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 144.25 → 134.9 (heap), blinkHeapGrowth 2.01 → 2.2 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 62.3 → 64.58 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 61.39 → 62.07 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 76.7 → 65.08 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 169.19 → 171.91 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 169.96 → 171.4 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 162.02 → 171.46 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 93.72 → 97.85 (heap), blinkHeapGrowth 13.12 → 33.86 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 91.68 → 96.54 (heap), blinkHeapGrowth 13.12 → 33.85 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 91.7 → 97.43 (heap), blinkHeapGrowth 38.12 → 33.85 (heap)

Δ = today / build − 1.
