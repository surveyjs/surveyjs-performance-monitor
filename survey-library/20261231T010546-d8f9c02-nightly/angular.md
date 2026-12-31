# survey-library · angular · 31.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52875773100

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 708 | +1% | +1% | +2% |
| complexLogic/answer/type | 484 | +2% | +6% | 🟢 **−19%** |
| complexLogic/load/paint | 2300 | 0% | +1% | 🟢 **−14%** |
| expressions/load/paint | 4744 | 0% | +1% | 0% |
| large/load/paint | 584 | 0% | +5% | +6% |
| manyPages/load/paint | 536 | +1% | +2% | +4% |
| manyPages/pages/next10 | 398 | −1% | +1% | +3% |
| records-10k/load/paint | 2245 | +1% | +1% | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 433 | −1% | 0% | 🟢 **−23%** |
| records-10k/records/sort-header@orders | 202 | +2% | −1% | 🟢 **−25%** |
| records-1k/load/paint | 1461 | +1% | +1% | −8% |
| records-plain/records/sort-header@orders30 | 119 | −1% | +1% | 🟢 **−11%** |
| records-plain/records/sort-header@ordersPaged | 73.5 | +3% | −1% | −10% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | blinkHeapGrowth | -58.75 | -52.13 | -58.92 | 🟢 **-3.54** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −19% | −24%..−13% | −17% | −21% | −22% | −19% | −15% | 🟢 |
| complexLogic/load/paint | −14% | −15%..−14% | −14% | −15% | −15% | −15% | −14% | 🟢 |
| records-10k/load/paint | −16% | −17%..−15% | −16% | −17% | −16% | −17% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −23% | −27%..−18% | −23% | −19% | −22% | −24% | −24% | 🟢 |
| records-10k/records/sort-header@orders | −25% | −28%..−21% | −23% | −24% | −25% | −27% | −25% | 🟢 |
| records-plain/records/sort-header@orders30 | −11% | −18%..−7% | −13% | −8% | −13% | −16% | −13% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −10% | −14%..−8% | −11% | −9% | −10% | −12% | −12% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 336.62 → 341.26 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 325.57 → 339.4 (heap), blinkHeapGrowth -2.49 → -2.5 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 410.89 → 340.7 (heap), blinkHeapGrowth -2.22 → -2.5 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 200.84 → 201.12 (heap), blinkHeapGrowth 45.94 → -4.45 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 199.69 → 200.47 (heap), blinkHeapGrowth 0.67 → 44.05 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 201.3 → 200.55 (heap), blinkHeapGrowth -8.28 → 45.16 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 78.87 → 81.46 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 79.87 → 82 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 76.22 → 82.09 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 532.16 → 533.88 (heap), blinkHeapGrowth 24.06 → 71.08 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 528.09 → 533.63 (heap), blinkHeapGrowth 12.72 → 76.77 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 535.52 → 533.53 (heap), blinkHeapGrowth 30.72 → 17.59 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 166.29 → 166.86 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 161.95 → 167.38 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 181.43 → 167.2 (heap), blinkHeapGrowth 36.06 → 31.99 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 110.39 → 111.42 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 113.3 → 111.3 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 101.4 → 111.45 (heap), blinkHeapGrowth 13.96 → 11.96 (heap)

Δ = today / build − 1.
