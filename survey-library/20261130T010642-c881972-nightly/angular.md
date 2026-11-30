# survey-library · angular · 30.11.2026 01:06 UTC

> cancelled: 1 scenario not measured · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46332857862

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 583 | +1% | −1% | −1% |
| complexLogic/answer/type | 579 | 0% | −6% | 0% |
| complexLogic/load/paint | 1789 | −3% | −1% | +2% |
| expressions/load/paint | 6210 | 0% | −3% | −5% |
| large/load/paint | 1061 | 0% | −4% | −8% |
| manyPages/load/paint | 962 | +1% | −1% | −1% |
| manyPages/pages/next10 | 407 | +1% | +7% | −5% |
| records-10k/load/paint | 2490 | 0% | +2% | 🟢 **−19%** |
| records-10k/records/edit-cell@orders | 311 | 0% | +1% | 🟢 **−15%** |
| records-10k/records/sort-header@orders | 416 | 0% | +3% | 🟢 **−57%** |
| records-1k/load/paint | 902 | −1% | 0% | 🟢 **−11%** |
| records-plain/records/sort-header@orders30 | 94.9 | +1% | +2% | 🟢 **−83%** |
| records-plain/records/sort-header@ordersPaged | 43.9 | −1% | 0% | 🟢 **−78%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 389.55 | 391.12 | 346.07 | 🔴 **224.4** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 74.06 | 76.12 | 70.34 | 🟢 **115.58** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **1260** |
|  | nodeGrowth | 0 | = | = | 🟢 **38288** |
|  | jsHeapGrowth | 531.89 | 532.54 | 🔴 **332.23** | 🟢 **31285.8** |
|  | blinkHeapGrowth | -32.11 | = | -27.88 | 🟢 **8842.56** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **900** |
|  | nodeGrowth | 0 | = | = | 🟢 **35952** |
|  | jsHeapGrowth | 136.59 | 136.52 | 129.82 | 🟢 **12568.61** |
|  | blinkHeapGrowth | 10 | 10.1 | 10.14 | 🟢 **7953.72** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **300** |
|  | nodeGrowth | 0 | = | = | 🟢 **11985** |
|  | jsHeapGrowth | 103.85 | 103.95 | 98.17 | 🟢 **4308.27** |
|  | blinkHeapGrowth | -35.05 | 9.56 | -36.05 | 🟢 **2635.91** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −19% | −20%..−19% | −20% | −19% | −19% | −19% | −20% | 🟢 |
| records-10k/records/edit-cell@orders | −15% | −19%..−12% | −16% | −15% | −15% | −15% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −57% | −58%..−56% | −57% | −57% | −57% | −56% | −58% | 🟢 |
| records-1k/load/paint | −11% | −13%..−8% | −12% | −10% | −12% | −9% | −12% | 🟢 |
| records-plain/records/sort-header@orders30 | −83% | −84%..−81% | −83% | −83% | −83% | −82% | −81% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −78% | −79%..−77% | −78% | −78% | −77% | −78% | −78% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (30D): blinkHeapGrowth -2.11 → -2.22 (heap)
- expressions/load/paint (30D): layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 201.72 → 201.91 (heap), blinkHeapGrowth 54 → 2.03 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 200.64 → 201.6 (heap), blinkHeapGrowth 52.87 → 51.72 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 186.85 → 200.43 (heap), blinkHeapGrowth 1.93 → 55.06 (heap)
- records-10k/load/paint (30D): conditionRuns 40125 → 40080 (work), expressionRuns 81030 → 80940 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 4080 (work), expressionRuns 9030 → 8940 (work)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
