# survey-library · vue3 · 02.12.2026 01:18 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46786070855

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 408 | 0% | 🟢 **−11%** | 🟢 **−10%** |
| complexLogic/answer/type | 534 | 🟢 **−12%** | 🟢 **−17%** | 🟢 **−12%** |
| complexLogic/load/paint | 1488 | −4% | −5% | −2% |
| expressions/load/paint | 3828 | +1% | −4% | −4% |
| large/load/paint | 558 | +1% | −3% | −6% |
| manyPages/load/paint | 693 | +2% | −2% | +1% |
| manyPages/pages/next10 | 327 | +1% | +1% | +1% |
| records-10k/load/paint | 1426 | −1% | +2% | 🟢 **−15%** |
| records-10k/records/edit-cell@orders | 308 | −8% | −2% | −1% |
| records-10k/records/sort-header@orders | 270 | −1% | +1% | 🟢 **−53%** |
| records-1k/load/paint | 818 | −1% | 0% | −8% |
| records-plain/records/sort-header@orders30 | 130 | −1% | −2% | 🟢 **−77%** |
| records-plain/records/sort-header@ordersPaged | 82.3 | 0% | −1% | 🟢 **−70%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **6520** |
|  | nodeGrowth | 0 | = | = | 🟢 **21628** |
|  | jsHeapGrowth | 626.37 | 628.37 | 🔴 **469.35** | 🟢 **50155.97** |
|  | blinkHeapGrowth | -24.99 | = | -24.99 | 🟢 **7081.72** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **6000** |
|  | nodeGrowth | 0 | = | = | 🟢 **20772** |
|  | jsHeapGrowth | 138.38 | 140.74 | 137.48 | 🟢 **35239.12** |
|  | blinkHeapGrowth | 32.04 | = | = | 🟢 **6248.41** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **2000** |
|  | nodeGrowth | 0 | = | = | 🟢 **6925** |
|  | jsHeapGrowth | 90.33 | 91.66 | 92.6 | 🟢 **11897.87** |
|  | blinkHeapGrowth | 29.94 | 11.11 | = | 🟢 **2139.54** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −12% | −17%..−8% | −14% | −9% | −15% | −13% | −11% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −13%..−10% | −11% | −11% | −12% | −11% | −13% | 🟢 |
| complexLogic/answer/type | −17% | −20%..−14% | −18% | −16% | −17% | −19% | −16% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −13%..−7% | −9% | −9% | −12% | −9% | −12% | 🟢 |
| complexLogic/answer/type | −12% | −18%..−6% | −11% | −8% | −13% | −16% | −12% | 🟢 |
| records-10k/load/paint | −15% | −16%..−15% | −16% | −15% | −16% | −15% | −16% | 🟢 |
| records-10k/records/sort-header@orders | −53% | −54%..−52% | −53% | −52% | −53% | −54% | −53% | 🟢 |
| records-plain/records/sort-header@orders30 | −77% | −79%..−74% | −76% | −76% | −77% | −76% | −78% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −70% | −72%..−69% | −70% | −71% | −71% | −69% | −70% | 🟢 |

## Counters (information)
- calculations/load/paint (1D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 337.57 → 324.86 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 338.88 → 323.15 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 311.33 → 325.27 (heap), blinkHeapGrowth -2.17 → -2.3 (heap)
- complexLogic/load/paint (1D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (1D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 135.2 → 137.02 (heap), blinkHeapGrowth -1.62 → 7.87 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 135.69 → 135.99 (heap), blinkHeapGrowth -0.1 → 1.29 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 141.82 → 134.72 (heap), blinkHeapGrowth 4.34 → 4.04 (heap)
- records-10k/load/paint (1D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 80912 (work)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 80912 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 80912 (work)
- records-10k/records/edit-cell@orders (1D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work), jsHeapGrowth 64.81 → 61.77 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work), jsHeapGrowth 60.38 → 62.31 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work), jsHeapGrowth 67.76 → 63.6 (heap)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (1D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 8912 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 8912 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 8912 (work)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
