# survey-library · vue3 · 01.01.2027 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53066578010

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 516 | = today | +2% | +5% |
| complexLogic/answer/type | 264 | = today | +4% | 🟢 **−9%** |
| complexLogic/load/paint | 1314 | = today | +1% | 🟢 **−11%** |
| expressions/load/paint | 4576 | = today | 0% | −1% |
| large/load/paint | 572 | = today | −2% | +5% |
| manyPages/load/paint | 510 | = today | 0% | +2% |
| manyPages/pages/next10 | 311 | = today | +2% | +4% |
| records-10k/load/paint | 1135 | = today | +2% | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 238 | = today | 0% | 🟢 **−21%** |
| records-10k/records/sort-header@orders | 227 | = today | −1% | 🟢 **−25%** |
| records-1k/load/paint | 760 | = today | +1% | −6% |
| records-plain/records/sort-header@orders30 | 92.9 | = today | 0% | −11% |
| records-plain/records/sort-header@ordersPaged | 64.1 | = today | +1% | −8% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −9% | −15%..−6% | −12% | −9% | −13% | −12% | −9% | 🟢 |
| complexLogic/load/paint | −11% | −13%..−11% | −13% | −11% | −13% | −12% | −12% | 🟢 |
| records-10k/load/paint | −16% | −17%..−15% | −17% | −16% | −16% | −15% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −24%..−18% | −20% | −19% | −22% | −21% | −22% | 🟢 |
| records-10k/records/sort-header@orders | −25% | −29%..−19% | −21% | −26% | −23% | −25% | −26% | 🟢 |
| records-plain/records/sort-header@orders30 | −11% | −20%..0% | −16% | −8% | −6% | −6% | −15% | 🔴 |

## Counters (information)
- complexLogic/answer/type (7D): jsHeapGrowth 343.09 → 343.79 (heap)
- complexLogic/answer/type (30D): jsHeapGrowth 321.62 → 341.31 (heap), blinkHeapGrowth -2.3 → -2.58 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 138.29 → 138.82 (heap), blinkHeapGrowth -59.47 → -20.72 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 134.25 → 138.81 (heap), blinkHeapGrowth -8.91 → -19.63 (heap)
- records-10k/load/paint (30D): expressionRuns 80912 → 60722 (work)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 65.19 → 66.62 (heap)
- records-10k/records/edit-cell@orders (30D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 61.72 → 66.25 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 628.31 → 635.63 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 625.03 → 635.24 (heap), blinkHeapGrowth -29.49 → -20.36 (heap)
- records-1k/load/paint (30D): expressionRuns 8912 → 6722 (work)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 123.68 → 125.77 (heap), blinkHeapGrowth 26.92 → 36.41 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 117.48 → 125.71 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 101.38 → 99.09 (heap), blinkHeapGrowth 11.03 → 10.98 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 90.39 → 101 (heap), blinkHeapGrowth 11.11 → 10.9 (heap)

Δ = today / build − 1.
