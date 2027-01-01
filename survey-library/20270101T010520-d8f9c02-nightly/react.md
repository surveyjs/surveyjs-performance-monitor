# survey-library · react · 01.01.2027 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53066578010

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 675 | = today | +1% | +2% |
| complexLogic/answer/first | 170 | = today | −4% | −12% |
| complexLogic/answer/type | 334 | = today | +1% | 🟢 **−11%** |
| complexLogic/load/paint | 1864 | = today | +1% | 🟢 **−11%** |
| expressions/load/paint | 5817 | = today | 0% | 0% |
| large/load/paint | 546 | = today | −1% | +3% |
| manyPages/load/paint | 477 | = today | −1% | +3% |
| manyPages/pages/locale | 91.8 | = today | −2% | −2% |
| manyPages/pages/next10 | 253 | = today | 0% | +6% |
| manyPages/pages/preview | 5592 | = today | +1% | +2% |
| records-10k/load/paint | 2043 | = today | +1% | 🟢 **−18%** |
| records-10k/records/add-row@orders | 320 | = today | 0% | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 274 | = today | +1% | 🟢 **−17%** |
| records-10k/records/filter-set@orders | 382 | = today | +2% | 🟢 **−14%** |
| records-10k/records/last@orders | 329 | = today | −4% | 🟢 **−26%** |
| records-10k/records/next@orders | 246 | = today | −2% | 🟢 **−27%** |
| records-10k/records/sort-header@orders | 193 | = today | +2% | 🟢 **−25%** |
| records-1k/load/paint | 685 | = today | +3% | −7% |
| records-1k/records/next@ordersPanel | 68.1 | = today | +5% | +2% |
| records-plain/records/next@panelsPaged | 45.5 | = today | +3% | +1% |
| records-plain/records/sort-1@panels30 | 122 | = today | +4% | +1% |
| records-plain/records/sort-1@panelsPaged | 50.4 | = today | +1% | +3% |
| records-plain/records/sort-header@orders30 | 146 | = today | 0% | 🟢 **−9%** |
| records-plain/records/sort-header@ordersPaged | 63.7 | = today | +1% | −9% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/filter-set@orders | blinkHeapGrowth | 74.99000000000001 | — | 72.05 | 🔴 **2.56** |
| records-10k/records/next@orders | blinkHeapGrowth | -0.44500000000000006 | — | 3.53 | 🟢 **31.51** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −12% | −20%..−3% | −12% | −14% | −5% | −16% | −12% | 🔴 |
| complexLogic/answer/type | −11% | −17%..−8% | −15% | −10% | −13% | −12% | −14% | 🟢 |
| complexLogic/load/paint | −11% | −14%..−8% | −11% | −10% | −9% | −13% | −11% | 🟢 |
| records-10k/load/paint | −18% | −19%..−16% | −18% | −18% | −17% | −17% | −18% | 🟢 |
| records-10k/records/add-row@orders | −17% | −19%..−14% | −17% | −17% | −16% | −17% | −14% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −28%..−7% | −17% | −15% | −17% | −15% | −27% | 🟢 |
| records-10k/records/filter-set@orders | −14% | −15%..−12% | −13% | −14% | −15% | −12% | −13% | 🟢 |
| records-10k/records/last@orders | −26% | −27%..−25% | −27% | −25% | −27% | −26% | −26% | 🟢 |
| records-10k/records/next@orders | −27% | −30%..−25% | −26% | −29% | −28% | −27% | −27% | 🟢 |
| records-10k/records/sort-header@orders | −25% | −30%..−16% | −21% | −27% | −27% | −23% | −20% | 🟢 |
| records-plain/records/sort-header@orders30 | −9% | −13%..−7% | −10% | −9% | −12% | −10% | −10% | 🟢 |

## Counters (information)
- complexLogic/answer/first (7D): jsHeapGrowth 364.31 → 371.18 (heap), blinkHeapGrowth -25.39 → -25.5 (heap)
- complexLogic/answer/first (30D): jsHeapGrowth 366.42 → 371.71 (heap), blinkHeapGrowth -2.28 → -25.62 (heap)
- complexLogic/answer/type (7D): layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 316.27 → 315 (heap), blinkHeapGrowth -13.56 → -12.39 (heap)
- complexLogic/answer/type (30D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 280.64 → 316.74 (heap), blinkHeapGrowth -2.35 → -12.56 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 40.83 → 40.47 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 41.63 → 40.8 (heap), blinkHeapGrowth 2.5 → 2.46 (heap)
- manyPages/pages/next10 (7D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 130.41 → 132.69 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 124.59 → 144.93 (heap), blinkHeapGrowth 0.84 → 1.11 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 580.64 → 587 (heap)
- manyPages/pages/preview (30D): jsHeapGrowth 577.5 → 587.41 (heap), blinkHeapGrowth 6.32 → 6.26 (heap)
- records-10k/load/paint (30D): expressionRuns 80912 → 60722 (work)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 265.39 → 271.03 (heap), blinkHeapGrowth 2.78 → 40.36 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 20053 → 20034 (work), expressionRuns 20529 → 20091 (work), jsHeapGrowth 257.6 → 271.32 (heap), blinkHeapGrowth 3.41 → 34.63 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 93.77 → 97.39 (heap)
- records-10k/records/edit-cell@orders (30D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 89.21 → 98.85 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 255.06 → 254.46 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 270.51 → 254.89 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 503.75 → 502.73 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 505.87 → 503.02 (heap), blinkHeapGrowth 35.96 → 36.01 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 171.79 → 174.97 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 174.74 → 176.79 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 472.38 → 476.43 (heap), blinkHeapGrowth 26.21 → 26.3 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 476.3 → 476.04 (heap), blinkHeapGrowth 30.81 → 24.8 (heap)
- records-1k/load/paint (30D): expressionRuns 8912 → 6722 (work)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 106.1 → 106.37 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 106.57 → 106.87 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 114.94 → 114.31 (heap), blinkHeapGrowth -0.01 → 13.87 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 111.48 → 114.86 (heap), blinkHeapGrowth 3.88 → 2.79 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 156.85 → 156.56 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 148.36 → 156.66 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 122.28 → 121.05 (heap), blinkHeapGrowth 17.81 → 17.74 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 114.75 → 120.23 (heap), blinkHeapGrowth 8.89 → 17.39 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 155.48 → 158.97 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 177.68 → 159.21 (heap), blinkHeapGrowth 36.61 → 32.53 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 106.43 → 101.3 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 102.01 → 103.45 (heap)

Δ = today / build − 1.
