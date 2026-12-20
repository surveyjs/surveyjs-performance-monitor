# survey-library · vue3 · 20.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50562896656

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 672 | 0% | +1% | 🟢 **−14%** |
| complexLogic/answer/type | 379 | +1% | 0% | 🟢 **−27%** |
| complexLogic/load/paint | 2446 | 0% | 0% | 🟢 **−16%** |
| expressions/load/paint | 3641 | −1% | 0% | −6% |
| large/load/paint | 1069 | 0% | 0% | −4% |
| manyPages/load/paint | 902 | +1% | 0% | +1% |
| manyPages/pages/next10 | 383 | +2% | −1% | +1% |
| records-10k/load/paint | 1555 | −2% | −2% | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 432 | +1% | −4% | 🟢 **−20%** |
| records-10k/records/sort-header@orders | 217 | −3% | −8% | 🟢 **−22%** |
| records-1k/load/paint | 827 | −2% | −4% | −7% |
| records-plain/records/sort-header@orders30 | 109 | +1% | 🟢 **−15%** | 🟢 **−16%** |
| records-plain/records/sort-header@ordersPaged | 77 | −1% | −8% | −10% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | blinkHeapGrowth | -29.14 | -29.14 | -39.67 | 🟢 **0.66** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 629.17 | 627.27 | 622.37 | 🔴 **318.52** |
| records-plain/records/sort-header@ordersPaged | blinkHeapGrowth | 11.11 | = | 🟢 **31.44** | 39.37 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −15% | −20%..−11% | −13% | −19% | −15% | −16% | −14% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −14%..−13% | −13% | −13% | −13% | −13% | −13% | 🟢 |
| complexLogic/answer/type | −27% | −30%..−25% | −27% | −30% | −27% | −28% | −26% | 🟢 |
| complexLogic/load/paint | −16% | −16%..−15% | −16% | −15% | −15% | −16% | −16% | 🟢 |
| records-10k/load/paint | −17% | −22%..−12% | −19% | −15% | −19% | −20% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −22%..−20% | −20% | −21% | −21% | −21% | −22% | 🟢 |
| records-10k/records/sort-header@orders | −22% | −24%..−20% | −21% | −21% | −22% | −22% | −23% | 🟢 |
| records-plain/records/sort-header@orders30 | −16% | −21%..−12% | −19% | −13% | −17% | −18% | −16% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −10% | −17%..−4% | −9% | −13% | −11% | −6% | −14% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 331.39 → 329.54 (heap), blinkHeapGrowth -21.79 → -21.77 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 331.95 → 325.23 (heap), blinkHeapGrowth 2.52 → 2.38 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 327.03 → 329.13 (heap), blinkHeapGrowth -2.3 → 2.28 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 134.55 → 135.16 (heap), blinkHeapGrowth 2.32 → 2.33 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 133.89 → 135.97 (heap), blinkHeapGrowth 2.32 → 2.31 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 134 → 134.9 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 63.3 → 62.57 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 60.38 → 64.16 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 59.17 → 64.21 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth -29.36 → 25.51 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth -25.15 → 25.51 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 142.75 → 142.92 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 142.56 → 143.15 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 138.07 → 142.85 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 104.24 → 103.73 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 93.41 → 104.38 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 86.81 → 102.32 (heap)

Δ = today / build − 1.
