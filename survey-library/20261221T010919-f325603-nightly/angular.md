# survey-library · angular · 21.12.2026 01:09 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50705517437

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 868 | +1% | 0% | −9% |
| complexLogic/answer/type | 379 | +2% | +1% | 🟢 **−29%** |
| complexLogic/load/paint | 1320 | 0% | 0% | 🟢 **−16%** |
| expressions/load/paint | 5844 | 0% | 0% | −4% |
| large/load/paint | 571 | +1% | 0% | −4% |
| manyPages/load/paint | 523 | +1% | 0% | 0% |
| manyPages/pages/next10 | 419 | +3% | +1% | +1% |
| records-10k/load/paint | 2240 | 0% | −1% | 🟢 **−15%** |
| records-10k/records/edit-cell@orders | 433 | +1% | −5% | 🟢 **−20%** |
| records-10k/records/sort-header@orders | 194 | +1% | −9% | 🟢 **−23%** |
| records-1k/load/paint | 816 | +1% | −4% | −7% |
| records-plain/records/sort-header@orders30 | 88.6 | +4% | −12% | −12% |
| records-plain/records/sort-header@ordersPaged | 75.4 | −4% | −6% | −7% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | blinkHeapGrowth | -33.38 | -33.38 | -32.73 | 🟢 **-3.54** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 528.71 | 528.69 | 532.3 | 🔴 **330.78** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −12% | −19%..−6% | −10% | −12% | −18% | −14% | −10% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −29% | −33%..−26% | −28% | −30% | −31% | −28% | −31% | 🟢 |
| complexLogic/load/paint | −16% | −19%..−15% | −17% | −15% | −17% | −17% | −18% | 🟢 |
| records-10k/load/paint | −15% | −17%..−13% | −17% | −14% | −15% | −15% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −23%..−16% | −21% | −18% | −22% | −19% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −26%..−21% | −24% | −24% | −25% | −23% | −22% | 🟢 |
| records-plain/records/sort-header@orders30 | −12% | −17%..−6% | −8% | −14% | −11% | −15% | −11% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 314.15 → 312.76 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 308.15 → 314.52 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 349.69 → 314.82 (heap), blinkHeapGrowth -2.22 → -2.23 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 200.64 → 199.5 (heap), blinkHeapGrowth 2.03 → 1.93 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 200.9 → 200.51 (heap), blinkHeapGrowth 1.93 → 2.09 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 200.34 → 198.23 (heap), blinkHeapGrowth 2.09 → 1.94 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 73.18 → 76.02 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 75.64 → 73.79 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 72.08 → 74.72 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 20.86 → 13.6 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 15.12 → 18.92 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 31.08 → 12.55 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 138.53 → 138.65 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 141.37 → 138.19 (heap), blinkHeapGrowth 26.88 → 10.32 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 129.48 → 138.46 (heap), blinkHeapGrowth 36.66 → 26.88 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 113.81 → 114.31 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 104.57 → 113.73 (heap), blinkHeapGrowth 39.11 → 11.96 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 97.13 → 114.03 (heap), blinkHeapGrowth 13.96 → 11.96 (heap)

Δ = today / build − 1.
