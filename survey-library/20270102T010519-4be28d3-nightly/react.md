# survey-library · react · 02.01.2027 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53227023369

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 345 | −2% | +1% | +1% |
| complexLogic/answer/first | 239 | −2% | +1% | 🟢 **−10%** |
| complexLogic/answer/type | 386 | +1% | +3% | 🟢 **−14%** |
| complexLogic/load/paint | 2233 | 0% | −1% | 🟢 **−12%** |
| expressions/load/paint | 3384 | 0% | +1% | 0% |
| large/load/paint | 1049 | 0% | 0% | +2% |
| manyPages/load/paint | 479 | +1% | −1% | +3% |
| manyPages/pages/locale | 89.6 | +2% | 0% | −2% |
| manyPages/pages/next10 | 312 | −2% | 0% | +5% |
| manyPages/pages/preview | 5305 | −2% | +4% | −1% |
| records-10k/load/paint | 1726 | 0% | +1% | 🟢 **−17%** |
| records-10k/records/add-row@orders | 311 | −1% | 0% | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 234 | −1% | −1% | 🟢 **−19%** |
| records-10k/records/filter-set@orders | 540 | −1% | 0% | 🟢 **−15%** |
| records-10k/records/last@orders | 200 | −1% | −1% | 🟢 **−24%** |
| records-10k/records/next@orders | 296 | 0% | +1% | 🟢 **−28%** |
| records-10k/records/sort-header@orders | 188 | −1% | 0% | 🟢 **−25%** |
| records-1k/load/paint | 1059 | +1% | +1% | −7% |
| records-1k/records/next@ordersPanel | 48.3 | −4% | −2% | +11% |
| records-plain/records/next@panelsPaged | 75.8 | +2% | −1% | −1% |
| records-plain/records/sort-1@panels30 | 96.9 | −1% | +1% | 0% |
| records-plain/records/sort-1@panelsPaged | 51.9 | 0% | −1% | +2% |
| records-plain/records/sort-header@orders30 | 148 | −1% | 0% | 🟢 **−13%** |
| records-plain/records/sort-header@ordersPaged | 39.6 | +1% | +3% | −7% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −10% | −15%..−8% | −12% | −10% | −13% | −13% | −9% | 🟢 |
| complexLogic/answer/type | −14% | −24%..−4% | −19% | −7% | −11% | −18% | −16% | 🟢 |
| complexLogic/load/paint | −12% | −13%..−10% | −11% | −11% | −11% | −12% | −12% | 🟢 |
| records-10k/load/paint | −17% | −25%..−11% | −23% | −19% | −17% | −19% | −14% | 🟢 |
| records-10k/records/add-row@orders | −17% | −22%..−14% | −20% | −15% | −16% | −19% | −20% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −21%..−16% | −17% | −17% | −20% | −19% | −19% | 🟢 |
| records-10k/records/filter-set@orders | −15% | −18%..−11% | −14% | −12% | −16% | −16% | −13% | 🟢 |
| records-10k/records/last@orders | −24% | −29%..−18% | −21% | −25% | −25% | −21% | −26% | 🟢 |
| records-10k/records/next@orders | −28% | −29%..−27% | −27% | −28% | −28% | −28% | −28% | 🟢 |
| records-10k/records/sort-header@orders | −25% | −30%..−20% | −22% | −24% | −25% | −28% | −26% | 🟢 |
| records-plain/records/sort-header@orders30 | −13% | −16%..−9% | −13% | −11% | −15% | −12% | −11% | 🟢 |

## Counters (information)
- complexLogic/answer/first (1D): jsHeapGrowth 369.11 → 368.54 (heap), blinkHeapGrowth -2.61 → -2.66 (heap)
- complexLogic/answer/first (7D): layoutCount 0 → 1 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 359.75 → 368.02 (heap)
- complexLogic/answer/first (30D): jsHeapGrowth 368.5 → 369.8 (heap), blinkHeapGrowth -2.19 → -2.36 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 312.55 → 312.9 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 317.74 → 316.57 (heap)
- complexLogic/answer/type (30D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 279.21 → 313.24 (heap), blinkHeapGrowth -2.29 → -2.55 (heap)
- manyPages/pages/locale (1D): jsHeapGrowth 40.24 → 40.78 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 40.39 → 40.38 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 40.82 → 40.95 (heap), blinkHeapGrowth 2.54 → 2.46 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 146.6 → 147.9 (heap), blinkHeapGrowth -25.89 → -28.61 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 146.58 → 147.3 (heap), blinkHeapGrowth -30.51 → -31.09 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 140.98 → 147.08 (heap), blinkHeapGrowth -28.39 → -29.04 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 587.19 → 586.82 (heap), blinkHeapGrowth 6.32 → 6.05 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 579.79 → 586.89 (heap), blinkHeapGrowth 6.38 → 6.32 (heap)
- manyPages/pages/preview (30D): jsHeapGrowth 579.78 → 586.88 (heap), blinkHeapGrowth 6.32 → 6.16 (heap)
- records-10k/load/paint (30D): expressionRuns 80912 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 271.17 → 271.36 (heap), blinkHeapGrowth 2.43 → 2.54 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 265.08 → 271.44 (heap), blinkHeapGrowth 2.55 → 2.53 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 20053 → 20034 (work), expressionRuns 20529 → 20091 (work), jsHeapGrowth 258.46 → 271.38 (heap), blinkHeapGrowth 3.34 → 2.66 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 90.46 → 90.69 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 90.67 → 91.52 (heap)
- records-10k/records/edit-cell@orders (30D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 89.05 → 90.62 (heap), blinkHeapGrowth 0.67 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 254.8 → 255.02 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 257.19 → 254.94 (heap), blinkHeapGrowth -1.91 → -1.9 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 270.85 → 254.61 (heap), blinkHeapGrowth -1.65 → -1.9 (heap)
- records-10k/records/last@orders (1D): jsHeapGrowth 503.34 → 502.76 (heap), blinkHeapGrowth 36.18 → 36.12 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 504.29 → 501.81 (heap), blinkHeapGrowth 36.12 → 36.18 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 506.21 → 503.1 (heap), blinkHeapGrowth 39.55 → 35.76 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 173.34 → 173.1 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 174.57 → 174.66 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 175.48 → 174.53 (heap), blinkHeapGrowth 27.36 → 31.57 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 476.68 → 476.28 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 471.3 → 475.9 (heap), blinkHeapGrowth 26.38 → 26.3 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 473.33 → 476.26 (heap), blinkHeapGrowth 30.42 → 26.66 (heap)
- records-1k/load/paint (30D): expressionRuns 8912 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 106.91 → 106.66 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 106.12 → 106.61 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 107.6 → 106.38 (heap), blinkHeapGrowth 18.44 → 18.45 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 114.5 → 116.42 (heap), blinkHeapGrowth 12.74 → 12.75 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 113.94 → 114.2 (heap), blinkHeapGrowth 12.7 → 12.74 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 112.06 → 116.94 (heap), blinkHeapGrowth 12.75 → 12.74 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 114.08 → 113.61 (heap), blinkHeapGrowth 43.36 → 42.65 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 112.88 → 113.56 (heap), blinkHeapGrowth 36.45 → 42.62 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 108.48 → 113.98 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 117.86 → 120.25 (heap), blinkHeapGrowth 17.8 → 17.68 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 119.31 → 118.18 (heap), blinkHeapGrowth 17.67 → 17.69 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 114.13 → 120.06 (heap), blinkHeapGrowth 17.7 → 17.85 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 159.66 → 159.41 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 155.73 → 159.9 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 178.53 → 159.24 (heap), blinkHeapGrowth 36.61 → 32.53 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 106.41 → 104.71 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 108.16 → 103.17 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 102.02 → 102.69 (heap)

Δ = today / build − 1.
