# survey-library · vue3 · 18.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50198085837

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 384 | +1% | +1% | 🟢 **−11%** |
| complexLogic/answer/type | 395 | −1% | 🟢 **−14%** | 🟢 **−21%** |
| complexLogic/load/paint | 1260 | +1% | 🟢 **−12%** | 🟢 **−15%** |
| expressions/load/paint | 5756 | 0% | 0% | −4% |
| large/load/paint | 567 | 0% | −2% | −3% |
| manyPages/load/paint | 656 | −1% | 0% | +4% |
| manyPages/pages/next10 | 289 | +2% | +1% | +1% |
| records-10k/load/paint | 2036 | 0% | +1% | 🟢 **−35%** |
| records-10k/records/edit-cell@orders | 249 | +2% | 0% | 🟢 **−19%** |
| records-10k/records/sort-header@orders | 245 | 0% | +2% | 🟢 **−17%** |
| records-1k/load/paint | 806 | 0% | 0% | −9% |
| records-plain/records/sort-header@orders30 | 102 | +1% | −1% | +1% |
| records-plain/records/sort-header@ordersPaged | 67.6 | −3% | +2% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 624.33 | 624.04 | 622.32 | 🔴 **313.56** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −14% | −19%..−8% | −11% | −11% | −17% | −15% | −12% | 🟢 |
| complexLogic/load/paint | −12% | −14%..−11% | −13% | −13% | −12% | −12% | −11% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −14%..−8% | −11% | −10% | −10% | −12% | −13% | 🟢 |
| complexLogic/answer/type | −21% | −30%..−15% | −24% | −24% | −25% | −17% | −26% | 🟢 |
| complexLogic/load/paint | −15% | −17%..−14% | −16% | −15% | −15% | −16% | −16% | 🟢 |
| records-10k/load/paint | −35% | −36%..−33% | −34% | −34% | −35% | −35% | −35% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −23%..−17% | −20% | −22% | −19% | −20% | −18% | 🟢 |
| records-10k/records/sort-header@orders | −17% | −19%..−14% | −19% | −16% | −17% | −16% | −16% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 330.23 → 336.61 (heap), blinkHeapGrowth 2.28 → -2.3 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 322.55 → 331.98 (heap), blinkHeapGrowth -2.3 → 2.45 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 328.7 → 335.4 (heap), blinkHeapGrowth -2.3 → 2.3 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 136.49 → 134.1 (heap), blinkHeapGrowth 1.79 → 0.66 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 135.4 → 134.54 (heap), blinkHeapGrowth -42.74 → 1.79 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 143.76 → 135.87 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 60.44 → 63.2 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 61.65 → 60.43 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 74.64 → 60.9 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth -30.04 → -26.25 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth -22.06 → 25.51 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 121.81 → 122.23 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 120.4 → 121.48 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 116.01 → 121.97 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 99.6 → 94.31 (heap), blinkHeapGrowth 11.11 → 11.03 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 96.31 → 99.1 (heap), blinkHeapGrowth 10.98 → 11.11 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 92.93 → 93.93 (heap), blinkHeapGrowth 8.86 → 8.97 (heap)

Δ = today / build − 1.
