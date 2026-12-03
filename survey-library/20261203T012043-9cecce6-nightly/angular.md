# survey-library · angular · 03.12.2026 01:20 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47010723395

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 595 | 0% | 🟢 **−11%** | 🟢 **−12%** |
| complexLogic/answer/type | 574 | +4% | 🟢 **−14%** | 🟢 **−15%** |
| complexLogic/load/paint | 2460 | 0% | −4% | −2% |
| expressions/load/paint | 4100 | 0% | −4% | 0% |
| large/load/paint | 569 | 0% | −5% | −9% |
| manyPages/load/paint | 942 | 0% | 0% | −2% |
| manyPages/pages/next10 | 643 | +2% | 0% | −7% |
| records-10k/load/paint | 2703 | 0% | +2% | 🟢 **−23%** |
| records-10k/records/edit-cell@orders | 300 | +1% | −3% | 🟢 **−21%** |
| records-10k/records/sort-header@orders | 280 | −2% | +5% | 🟢 **−56%** |
| records-1k/load/paint | 1562 | 0% | −1% | 🟢 **−13%** |
| records-plain/records/sort-header@orders30 | 86.5 | +2% | 0% | 🟢 **−83%** |
| records-plain/records/sort-header@ordersPaged | 81.8 | −1% | 0% | 🟢 **−75%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | jsHeapGrowth | 72.96 | 71.41 | 70.97 | 🟢 **114.5** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **1260** |
|  | nodeGrowth | 0 | = | = | 🟢 **38288** |
|  | jsHeapGrowth | 534.3 | 534.14 | 532.21 | 🟢 **31509.85** |
|  | blinkHeapGrowth | 31.15 | 31.15 | = | 🟢 **8838.49** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **900** |
|  | nodeGrowth | 0 | = | = | 🟢 **35952** |
|  | jsHeapGrowth | 136.97 | 137.22 | 131.4 | 🟢 **12719.96** |
|  | blinkHeapGrowth | 27.15 | 27.19 | = | 🟢 **7942.7** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **300** |
|  | nodeGrowth | 0 | = | = | 🟢 **11985** |
|  | jsHeapGrowth | 102.9 | 105.09 | 100.38 | 🟢 **4365.12** |
|  | blinkHeapGrowth | 11.96 | = | 11.96 | 🟢 **2637.51** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −12%..−10% | −11% | −10% | −11% | −10% | −12% | 🟢 |
| complexLogic/answer/type | −14% | −21%..−7% | −19% | −12% | −11% | −17% | −14% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−10% | −13% | −11% | −11% | −10% | −12% | 🟢 |
| complexLogic/answer/type | −15% | −20%..−10% | −11% | −14% | −17% | −15% | −18% | 🟢 |
| records-10k/load/paint | −23% | −24%..−22% | −23% | −23% | −23% | −23% | −23% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −22%..−20% | −21% | −21% | −20% | −21% | −21% | 🟢 |
| records-10k/records/sort-header@orders | −56% | −59%..−52% | −56% | −56% | −56% | −52% | −57% | 🟢 |
| records-1k/load/paint | −13% | −14%..−13% | −13% | −13% | −14% | −13% | −13% | 🟢 |
| records-plain/records/sort-header@orders30 | −83% | −84%..−83% | −83% | −83% | −83% | −83% | −83% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −75% | −76%..−73% | −74% | −75% | −74% | −76% | −75% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 310.1 → 308.54 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 349.29 → 308.94 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 243.29 → 311.01 (heap), blinkHeapGrowth 1.99 → -2.22 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 199.19 → 198.4 (heap), blinkHeapGrowth 0.41 → 0.66 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 198.11 → 198.23 (heap), blinkHeapGrowth 0.91 → 1.81 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 188.64 → 199.24 (heap), blinkHeapGrowth 2.69 → 0.63 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 80912 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 80912 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 8912 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 8912 (work)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
