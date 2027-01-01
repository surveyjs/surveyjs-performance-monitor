# survey-library · angular · 01.01.2027 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53066578010

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 605 | = today | 0% | 0% |
| complexLogic/answer/type | 301 | = today | +6% | 🟢 **−11%** |
| complexLogic/load/paint | 1374 | = today | 0% | 🟢 **−11%** |
| expressions/load/paint | 3819 | = today | +1% | −1% |
| large/load/paint | 1120 | = today | 0% | +4% |
| manyPages/load/paint | 530 | = today | −1% | +2% |
| manyPages/pages/next10 | 402 | = today | 0% | +8% |
| records-10k/load/paint | 1251 | = today | +2% | 🟢 **−14%** |
| records-10k/records/edit-cell@orders | 337 | = today | −1% | 🟢 **−18%** |
| records-10k/records/sort-header@orders | 346 | = today | −1% | 🟢 **−26%** |
| records-1k/load/paint | 835 | = today | +1% | −5% |
| records-plain/records/sort-header@orders30 | 112 | = today | −1% | −10% |
| records-plain/records/sort-header@ordersPaged | 80.8 | = today | −1% | −6% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | blinkHeapGrowth | 0.66 | — | = | 🔴 **-32.87** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −11% | −18%..−5% | −10% | −12% | −8% | −12% | −17% | 🟢 |
| complexLogic/load/paint | −11% | −16%..−5% | −11% | −13% | −7% | −10% | −12% | 🟢 |
| records-10k/load/paint | −14% | −16%..−12% | −12% | −14% | −14% | −14% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −18% | −26%..−10% | −24% | −20% | −18% | −19% | −13% | 🟢 |
| records-10k/records/sort-header@orders | −26% | −27%..−23% | −24% | −25% | −25% | −27% | −25% | 🟢 |
| records-plain/records/sort-header@orders30 | −10% | −15%..−6% | −9% | −12% | −13% | −7% | −11% | 🔴 |

## Counters (information)
- complexLogic/answer/type (7D): jsHeapGrowth 339.22 → 338.7 (heap), blinkHeapGrowth -32.96 → -38.77 (heap)
- complexLogic/answer/type (30D): jsHeapGrowth 311.13 → 341.97 (heap), blinkHeapGrowth -2.22 → -19.98 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 199.25 → 201.75 (heap), blinkHeapGrowth 2.2 → 47.09 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 201.13 → 200.91 (heap), blinkHeapGrowth 54.01 → 2.27 (heap)
- records-10k/load/paint (30D): expressionRuns 80912 → 60722 (work)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 79.64 → 82.24 (heap)
- records-10k/records/edit-cell@orders (30D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 72.77 → 83.42 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 528.19 → 533.52 (heap), blinkHeapGrowth -20.38 → -31.89 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 533.34 → 533.73 (heap), blinkHeapGrowth 26.91 → -31.3 (heap)
- records-1k/load/paint (30D): expressionRuns 8912 → 6722 (work)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 163.97 → 167.72 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 160.95 → 167.24 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 108.19 → 107.17 (heap), blinkHeapGrowth 44.58 → 42.82 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 100.02 → 107.56 (heap), blinkHeapGrowth 36.88 → 44.58 (heap)

Δ = today / build − 1.
