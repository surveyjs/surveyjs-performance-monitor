# survey-library · angular · 22.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50941357007

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 594 | 0% | 0% | 🟢 **−10%** |
| complexLogic/answer/type | 336 | −1% | −4% | 🟢 **−29%** |
| complexLogic/load/paint | 1311 | 0% | 0% | 🟢 **−17%** |
| expressions/load/paint | 6018 | −1% | 0% | −5% |
| large/load/paint | 560 | 0% | 0% | −4% |
| manyPages/load/paint | 521 | 0% | −1% | +1% |
| manyPages/pages/next10 | 465 | 0% | −1% | −3% |
| records-10k/load/paint | 2317 | 0% | −1% | 🟢 **−15%** |
| records-10k/records/edit-cell@orders | 404 | +1% | −4% | 🟢 **−20%** |
| records-10k/records/sort-header@orders | 280 | 0% | −5% | 🟢 **−23%** |
| records-1k/load/paint | 1413 | 0% | −4% | −9% |
| records-plain/records/sort-header@orders30 | 115 | −1% | 🟢 **−13%** | −11% |
| records-plain/records/sort-header@ordersPaged | 48.8 | 0% | −7% | −8% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 527.99 | 528.23 | 530.74 | 🔴 **331.55** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −13% | −14%..−9% | −11% | −11% | −13% | −12% | −10% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −11%..−9% | −10% | −11% | −10% | −11% | −10% | 🟢 |
| complexLogic/answer/type | −29% | −34%..−24% | −30% | −27% | −30% | −32% | −26% | 🟢 |
| complexLogic/load/paint | −17% | −18%..−16% | −17% | −18% | −17% | −16% | −17% | 🟢 |
| records-10k/load/paint | −15% | −15%..−14% | −15% | −15% | −15% | −15% | −14% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −24%..−14% | −20% | −19% | −18% | −16% | −23% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −26%..−18% | −21% | −20% | −24% | −23% | −20% | 🟢 |
| records-plain/records/sort-header@orders30 | −11% | −17%..−6% | −10% | −14% | −10% | −8% | −15% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 313.29 → 313.99 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 309.7 → 314.02 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 345.86 → 314.09 (heap), blinkHeapGrowth -2.22 → -2.23 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 196.31 → 199.27 (heap), blinkHeapGrowth 1.07 → 1.21 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 200.27 → 198.81 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 199.7 → 199.8 (heap), blinkHeapGrowth 1.23 → 1.12 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 77.12 → 74.86 (heap), blinkHeapGrowth -33.33 → -33.38 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 73.15 → 77.34 (heap), blinkHeapGrowth -22.83 → -33.38 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 70.38 → 74.86 (heap), blinkHeapGrowth -33.1 → -33.38 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 22.76 → 26.99 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 27.28 → 26.99 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 161.68 → 162.2 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 165.65 → 162.2 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 151.2 → 161.84 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 111.46 → 111.79 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 104.56 → 111.31 (heap), blinkHeapGrowth 9.76 → 9.79 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 97.59 → 111.42 (heap)

Δ = today / build − 1.
