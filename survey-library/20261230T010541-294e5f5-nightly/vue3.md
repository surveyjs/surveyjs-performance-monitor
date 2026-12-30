# survey-library · vue3 · 30.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52651487587

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 400 | 0% | −1% | 🟢 **−11%** |
| complexLogic/answer/type | 453 | +2% | +5% | 🟢 **−25%** |
| complexLogic/load/paint | 1388 | 0% | +2% | 🟢 **−14%** |
| expressions/load/paint | 3536 | 0% | +2% | 0% |
| large/load/paint | 1081 | −3% | +2% | +2% |
| manyPages/load/paint | 486 | −1% | +2% | +6% |
| manyPages/pages/next10 | 538 | +3% | +8% | +5% |
| records-10k/load/paint | 1223 | −1% | +1% | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 384 | +2% | −1% | 🟢 **−23%** |
| records-10k/records/sort-header@orders | 228 | +2% | −3% | 🟢 **−23%** |
| records-1k/load/paint | 751 | 0% | +1% | −7% |
| records-plain/records/sort-header@orders30 | 89.1 | −1% | +1% | −12% |
| records-plain/records/sort-header@ordersPaged | 48.4 | −1% | −2% | −10% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| manyPages/pages/next10 | blinkHeapGrowth | 1.86 | 1.92 | 🟢 **33.42** | 2.35 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −12%..−9% | −10% | −10% | −10% | −12% | −11% | 🟢 |
| complexLogic/answer/type | −25% | −30%..−21% | −25% | −26% | −24% | −29% | −25% | 🟢 |
| complexLogic/load/paint | −14% | −18%..−10% | −11% | −15% | −13% | −16% | −15% | 🟢 |
| records-10k/load/paint | −17% | −19%..−15% | −16% | −16% | −18% | −17% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −23% | −24%..−20% | −22% | −21% | −23% | −24% | −22% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −30%..−18% | −25% | −23% | −22% | −28% | −23% | 🟢 |
| records-plain/records/sort-header@orders30 | −12% | −17%..−8% | −10% | −14% | −15% | −11% | −13% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 334.79 → 335 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 329.46 → 335.09 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 350.8 → 334.55 (heap), blinkHeapGrowth -2.3 → -2.57 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 137.39 → 137.31 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 138.05 → 138.29 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 133.98 → 138.86 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 64.5 → 64.09 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 65.44 → 64.57 (heap), blinkHeapGrowth -25.9 → -25.5 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 63.15 → 64.9 (heap), blinkHeapGrowth -39.77 → -25.82 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 629.96 → 629.76 (heap), blinkHeapGrowth 25.51 → 25.15 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 628.58 → 630.46 (heap), blinkHeapGrowth 25.51 → -24.6 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 625.35 → 630.79 (heap), blinkHeapGrowth 30.06 → 25.51 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 124.51 → 124.94 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 121.54 → 124.39 (heap), blinkHeapGrowth 10.48 → 11.08 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 118.19 → 127.22 (heap), blinkHeapGrowth 26.92 → 11.08 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 91.69 → 91.59 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 95.13 → 92.64 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 92.63 → 93.85 (heap)

Δ = today / build − 1.
