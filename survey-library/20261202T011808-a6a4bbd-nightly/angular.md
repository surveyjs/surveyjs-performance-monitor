# survey-library · angular · 02.12.2026 01:18 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46786070855

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 437 | 0% | 🟢 **−10%** | 🟢 **−12%** |
| complexLogic/answer/type | 356 | 🟢 **−10%** | 🟢 **−18%** | 🟢 **−15%** |
| complexLogic/load/paint | 1519 | −4% | −6% | −1% |
| expressions/load/paint | 6367 | +1% | −2% | −3% |
| large/load/paint | 896 | +1% | −5% | −8% |
| manyPages/load/paint | 536 | +2% | −1% | +1% |
| manyPages/pages/next10 | 613 | 0% | +1% | −5% |
| records-10k/load/paint | 1490 | 0% | +1% | 🟢 **−20%** |
| records-10k/records/edit-cell@orders | 415 | −5% | −6% | 🟢 **−18%** |
| records-10k/records/sort-header@orders | 270 | −1% | +3% | 🟢 **−60%** |
| records-1k/load/paint | 1723 | +1% | −1% | 🟢 **−11%** |
| records-plain/records/sort-header@orders30 | 128 | +1% | +1% | 🟢 **−80%** |
| records-plain/records/sort-header@ordersPaged | 77.1 | 0% | +2% | 🟢 **−75%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 311.02 | 🟢 **410.5** | 344.83 | 🔴 **220.88** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 72.27 | 77.83 | 72.17 | 🟢 **115.54** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **1260** |
|  | nodeGrowth | 0 | = | = | 🟢 **38288** |
|  | jsHeapGrowth | 533.99 | 534.53 | 🔴 **331.65** | 🟢 **31281.95** |
|  | blinkHeapGrowth | 31.15 | = | = | 🟢 **8838.48** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **900** |
|  | nodeGrowth | 0 | = | = | 🟢 **35952** |
|  | jsHeapGrowth | 160.91 | 160.78 | 153.42 | 🟢 **12560.51** |
|  | blinkHeapGrowth | 31.99 | = | = | 🟢 **7834.88** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **300** |
|  | nodeGrowth | 0 | = | = | 🟢 **11985** |
|  | jsHeapGrowth | 105.15 | 105.83 | 103.28 | 🟢 **4310.51** |
|  | blinkHeapGrowth | 11.96 | = | = | 🟢 **2636.77** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −10% | −13%..−7% | −8% | −10% | −12% | −10% | −10% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −11%..−9% | −9% | −10% | −11% | −11% | −10% | 🟢 |
| complexLogic/answer/type | −18% | −19%..−16% | −17% | −19% | −18% | −17% | −18% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−11% | −12% | −11% | −12% | −11% | −12% | 🟢 |
| complexLogic/answer/type | −15% | −18%..−13% | −17% | −15% | −16% | −13% | −16% | 🟢 |
| records-10k/load/paint | −20% | −21%..−18% | −19% | −20% | −19% | −20% | −20% | 🟢 |
| records-10k/records/edit-cell@orders | −18% | −21%..−15% | −18% | −17% | −17% | −20% | −18% | 🟢 |
| records-10k/records/sort-header@orders | −60% | −61%..−59% | −60% | −60% | −60% | −60% | −61% | 🟢 |
| records-1k/load/paint | −11% | −15%..−8% | −10% | −9% | −13% | −12% | −13% | 🟢 |
| records-plain/records/sort-header@orders30 | −80% | −81%..−78% | −79% | −80% | −79% | −79% | −80% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −75% | −76%..−74% | −74% | −76% | −75% | −75% | −75% | 🟢 |

## Counters (information)
- calculations/load/paint (1D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), blinkHeapGrowth -2.11 → -2.22 (heap)
- complexLogic/load/paint (1D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (1D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 199.09 → 199.23 (heap), blinkHeapGrowth 3.59 → 3.37 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 200.09 → 199.46 (heap), blinkHeapGrowth 3.21 → 0.44 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 188.95 → 199.09 (heap), blinkHeapGrowth 1.95 → 0.5 (heap)
- records-10k/load/paint (1D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 80912 (work)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 80912 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 80912 (work)
- records-10k/records/edit-cell@orders (1D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work), blinkHeapGrowth -32.85 → -32.91 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work), blinkHeapGrowth -33.01 → -32.91 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work), blinkHeapGrowth -36.24 → -23.45 (heap)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (1D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 8912 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 8912 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 8912 (work)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
