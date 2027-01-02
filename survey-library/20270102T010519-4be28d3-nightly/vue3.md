# survey-library · vue3 · 02.01.2027 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53227023369

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 401 | −1% | 0% | +2% |
| complexLogic/answer/type | 287 | −1% | +1% | −13% |
| complexLogic/load/paint | 2232 | 0% | −1% | 🟢 **−11%** |
| expressions/load/paint | 6114 | −1% | 0% | −1% |
| large/load/paint | 830 | −1% | −1% | +5% |
| manyPages/load/paint | 502 | −2% | −2% | +4% |
| manyPages/pages/next10 | 416 | +2% | +1% | +8% |
| records-10k/load/paint | 1631 | 0% | +1% | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 240 | 0% | +3% | 🟢 **−22%** |
| records-10k/records/sort-header@orders | 218 | +1% | −1% | 🟢 **−24%** |
| records-1k/load/paint | 755 | +1% | +3% | −6% |
| records-plain/records/sort-header@orders30 | 94.5 | +4% | 0% | −11% |
| records-plain/records/sort-header@ordersPaged | 70.9 | 0% | +2% | −7% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −13% | −20%..−2% | −12% | −16% | −11% | −4% | −13% | 🔴 |
| complexLogic/load/paint | −11% | −12%..−10% | −11% | −12% | −10% | −11% | −11% | 🟢 |
| records-10k/load/paint | −17% | −18%..−16% | −17% | −17% | −17% | −17% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −27%..−17% | −22% | −23% | −24% | −25% | −18% | 🟢 |
| records-10k/records/sort-header@orders | −24% | −28%..−21% | −26% | −25% | −22% | −26% | −24% | 🟢 |
| records-plain/records/sort-header@orders30 | −11% | −19%..−2% | −13% | −4% | −14% | −12% | −12% | 🔴 |

## Counters (information)
- complexLogic/answer/type (1D): jsHeapGrowth 342.58 → 340.7 (heap), blinkHeapGrowth -17.62 → -16.16 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 345.85 → 342.67 (heap)
- complexLogic/answer/type (30D): jsHeapGrowth 326.91 → 345.16 (heap), blinkHeapGrowth -24.19 → -2.58 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 137.4 → 137.46 (heap), blinkHeapGrowth 2.08 → 2.03 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 139.22 → 139.37 (heap), blinkHeapGrowth 2.14 → 2.11 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 133.75 → 137.47 (heap), blinkHeapGrowth 2.38 → 2.19 (heap)
- records-10k/load/paint (30D): expressionRuns 80912 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 67.82 → 66.66 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 63.29 → 68.61 (heap)
- records-10k/records/edit-cell@orders (30D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 62.16 → 67.15 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 635.35 → 634.36 (heap), blinkHeapGrowth -21.7 → -29.55 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 629 → 634.95 (heap), blinkHeapGrowth -31.45 → -20.81 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 625.72 → 635.43 (heap), blinkHeapGrowth -25.01 → -20.37 (heap)
- records-1k/load/paint (30D): expressionRuns 8912 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 125.44 → 125.4 (heap), blinkHeapGrowth 35.84 → 26.92 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 123.98 → 125.36 (heap), blinkHeapGrowth 26.92 → 26.96 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 117.51 → 125.04 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 98.81 → 98.66 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 101.21 → 101.08 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 95.44 → 98.99 (heap)

Δ = today / build − 1.
