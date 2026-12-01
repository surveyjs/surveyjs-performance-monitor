# survey-library · angular · 01.12.2026 01:20 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46552525451

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 433 | 🟢 **−9%** | 🟢 **−9%** | 🟢 **−13%** |
| complexLogic/answer/type | 474 | −3% | −7% | −4% |
| complexLogic/load/paint | 1779 | 0% | −2% | +3% |
| expressions/load/paint | 3366 | −1% | −3% | 0% |
| large/load/paint | 571 | 0% | −5% | −7% |
| manyPages/load/paint | 495 | −1% | −2% | 0% |
| manyPages/pages/next10 | 372 | −1% | 0% | −7% |
| records-10k/load/paint | 1466 | +1% | +3% | 🟢 **−19%** |
| records-10k/records/edit-cell@orders | 306 | −1% | +2% | 🟢 **−17%** |
| records-10k/records/sort-header@orders | 282 | +1% | +5% | 🟢 **−58%** |
| records-1k/load/paint | 919 | +1% | 0% | 🟢 **−10%** |
| records-plain/records/sort-header@orders30 | 103 | +1% | +2% | 🟢 **−81%** |
| records-plain/records/sort-header@ordersPaged | 46.8 | 0% | +1% | 🟢 **−77%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 411.79 | 387.1 | 345.7 | 🔴 **223.09** |
| manyPages/pages/next10 | blinkHeapGrowth | -21.73 | 4.21 | -30.34 | 🟢 **0.68** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 75.6 | 74.31 | 71.79 | 🟢 **116.86** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **1260** |
|  | nodeGrowth | 0 | = | = | 🟢 **38288** |
|  | jsHeapGrowth | 535.38 | 533.06 | 🔴 **331.87** | 🟢 **31285.16** |
|  | blinkHeapGrowth | 31.15 | 31.12 | 30.76 | 🟢 **8838.48** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **900** |
|  | nodeGrowth | 0 | = | = | 🟢 **35952** |
|  | jsHeapGrowth | 136.45 | 136.63 | 131.91 | 🟢 **12566.59** |
|  | blinkHeapGrowth | 26.92 | 26.88 | 26.88 | 🟢 **7894.43** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **300** |
|  | nodeGrowth | 0 | = | = | 🟢 **11985** |
|  | jsHeapGrowth | 102.77 | 103.75 | 99.97 | 🟢 **4311.24** |
|  | blinkHeapGrowth | -34.84 | -35.99 | = | 🟢 **2635.91** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −9% | −10%..−9% | −10% | −9% | −10% | −9% | −10% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −9% | −12%..−8% | −10% | −9% | −11% | −10% | −9% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −14%..−11% | −12% | −12% | −13% | −13% | −13% | 🟢 |
| records-10k/load/paint | −19% | −21%..−18% | −20% | −19% | −19% | −18% | −20% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −20%..−15% | −16% | −19% | −18% | −17% | −17% | 🟢 |
| records-10k/records/sort-header@orders | −58% | −60%..−56% | −58% | −59% | −57% | −58% | −59% | 🟢 |
| records-1k/load/paint | −10% | −12%..−8% | −9% | −9% | −11% | −9% | −11% | 🟢 |
| records-plain/records/sort-header@orders30 | −81% | −82%..−81% | −81% | −81% | −81% | −81% | −81% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −77% | −79%..−76% | −76% | −77% | −77% | −78% | −78% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (30D): blinkHeapGrowth -2.11 → -2.22 (heap)
- expressions/load/paint (30D): layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 201.91 → 201.51 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 200.14 → 201.66 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 187.53 → 201.68 (heap)
- records-10k/load/paint (30D): conditionRuns 40125 → 40080 (work), expressionRuns 81030 → 80940 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 4080 (work), expressionRuns 9030 → 8940 (work)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
