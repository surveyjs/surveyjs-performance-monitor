# survey-library · vue3 · 03.12.2026 01:20 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47010723395

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 400 | 0% | 🟢 **−12%** | 🟢 **−10%** |
| complexLogic/answer/type | 528 | 0% | 🟢 **−19%** | 🟢 **−11%** |
| complexLogic/load/paint | 2624 | 0% | −5% | −4% |
| expressions/load/paint | 3765 | 0% | −5% | −3% |
| large/load/paint | 1029 | 0% | −4% | −9% |
| manyPages/load/paint | 662 | −1% | −1% | −1% |
| manyPages/pages/next10 | 290 | +1% | −2% | −1% |
| records-10k/load/paint | 1403 | −1% | +1% | 🟢 **−25%** |
| records-10k/records/edit-cell@orders | 298 | +2% | −2% | −1% |
| records-10k/records/sort-header@orders | 298 | +1% | +2% | 🟢 **−54%** |
| records-1k/load/paint | 1428 | +1% | −1% | 🟢 **−9%** |
| records-plain/records/sort-header@orders30 | 101 | +1% | −2% | 🟢 **−80%** |
| records-plain/records/sort-header@ordersPaged | 52.3 | +1% | +3% | 🟢 **−73%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **6520** |
|  | nodeGrowth | 0 | = | = | 🟢 **21628** |
|  | jsHeapGrowth | 626.3 | 625.81 | 629.94 | 🟢 **50401.65** |
|  | blinkHeapGrowth | -25 | -25.02 | -22.09 | 🟢 **7081.67** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **6000** |
|  | nodeGrowth | 0 | = | = | 🟢 **20772** |
|  | jsHeapGrowth | 117.64 | 117.3 | 116.08 | 🟢 **35416.94** |
|  | blinkHeapGrowth | 26.92 | = | = | 🟢 **6247.14** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **2000** |
|  | nodeGrowth | 0 | = | = | 🟢 **6925** |
|  | jsHeapGrowth | 91.25 | 90.88 | 92.78 | 🟢 **11955.68** |
|  | blinkHeapGrowth | 8.86 | = | = | 🟢 **2109.49** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −16%..−8% | −11% | −15% | −11% | −13% | −11% | 🟢 |
| complexLogic/answer/type | −19% | −25%..−11% | −20% | −15% | −16% | −16% | −23% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −13%..−8% | −9% | −10% | −12% | −11% | −9% | 🟢 |
| complexLogic/answer/type | −11% | −18%..−6% | −9% | −13% | −12% | −16% | −11% | 🟢 |
| records-10k/load/paint | −25% | −26%..−25% | −25% | −25% | −25% | −25% | −26% | 🟢 |
| records-10k/records/sort-header@orders | −54% | −56%..−53% | −54% | −54% | −55% | −54% | −55% | 🟢 |
| records-1k/load/paint | −9% | −10%..−9% | −9% | −9% | −9% | −10% | −9% | 🟢 |
| records-plain/records/sort-header@orders30 | −80% | −81%..−78% | −81% | −79% | −79% | −80% | −79% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −73% | −73%..−72% | −72% | −73% | −73% | −73% | −73% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 322.98 → 323.77 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 330.03 → 325.55 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 313.28 → 322.11 (heap), blinkHeapGrowth -2.16 → -2.3 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 135.06 → 134.32 (heap), blinkHeapGrowth -33.17 → -43.68 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 133.11 → 135.34 (heap), blinkHeapGrowth 1.79 → 1.83 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 138.13 → 133.78 (heap), blinkHeapGrowth -37.82 → -36.03 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 80912 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 80912 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 63.6 → 62.56 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work), jsHeapGrowth 60.96 → 64.8 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work), jsHeapGrowth 64.72 → 60.93 (heap)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 8912 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 8912 (work)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
