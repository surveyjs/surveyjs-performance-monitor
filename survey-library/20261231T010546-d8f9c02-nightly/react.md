# survey-library · react · 31.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52875773100

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 536 | +2% | +1% | 0% |
| complexLogic/answer/first | 212 | +3% | +2% | 🟢 **−36%** |
| complexLogic/answer/type | 315 | +3% | 0% | 🟢 **−24%** |
| complexLogic/load/paint | 1289 | 0% | 0% | 🟢 **−16%** |
| expressions/load/paint | 3786 | +1% | +2% | +1% |
| large/load/paint | 885 | 0% | +3% | +4% |
| manyPages/load/paint | 652 | 0% | +1% | +3% |
| manyPages/pages/locale | 58.2 | 0% | −2% | −1% |
| manyPages/pages/next10 | 301 | +1% | +3% | +3% |
| manyPages/pages/preview | 5158 | −1% | +3% | +1% |
| records-10k/load/paint | 1290 | +1% | +2% | 🟢 **−15%** |
| records-10k/records/add-row@orders | 381 | −2% | 0% | 🟢 **−21%** |
| records-10k/records/edit-cell@orders | 342 | 0% | 0% | 🟢 **−21%** |
| records-10k/records/filter-set@orders | 528 | 0% | 0% | 🟢 **−14%** |
| records-10k/records/last@orders | 247 | −1% | −3% | 🟢 **−26%** |
| records-10k/records/next@orders | 284 | +1% | 0% | 🟢 **−25%** |
| records-10k/records/sort-header@orders | 190 | +2% | 0% | 🟢 **−26%** |
| records-1k/load/paint | 656 | +1% | +2% | −8% |
| records-1k/records/next@ordersPanel | 51.6 | +2% | −1% | −2% |
| records-plain/records/next@panelsPaged | 44.9 | −2% | −1% | −1% |
| records-plain/records/sort-1@panels30 | 174 | +1% | +1% | −2% |
| records-plain/records/sort-1@panelsPaged | 75.1 | +1% | −3% | +5% |
| records-plain/records/sort-header@orders30 | 83.1 | 0% | +3% | −11% |
| records-plain/records/sort-header@ordersPaged | 44.1 | +6% | +1% | −11% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | blinkHeapGrowth | 3.91 | 4.45 | 3.46 | 🟢 **40.04** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −36% | −40%..−33% | −38% | −34% | −36% | −39% | −36% | 🟢 |
| complexLogic/answer/type | −24% | −29%..−21% | −24% | −24% | −25% | −29% | −25% | 🟢 |
| complexLogic/load/paint | −16% | −17%..−15% | −16% | −17% | −16% | −17% | −17% | 🟢 |
| records-10k/load/paint | −15% | −17%..−13% | −16% | −14% | −16% | −15% | −15% | 🟢 |
| records-10k/records/add-row@orders | −21% | −26%..−16% | −18% | −20% | −25% | −20% | −21% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −27%..−17% | −20% | −22% | −20% | −23% | −26% | 🟢 |
| records-10k/records/filter-set@orders | −14% | −16%..−12% | −13% | −15% | −15% | −15% | −14% | 🟢 |
| records-10k/records/last@orders | −26% | −28%..−23% | −25% | −28% | −25% | −26% | −26% | 🟢 |
| records-10k/records/next@orders | −25% | −28%..−23% | −26% | −25% | −25% | −24% | −27% | 🟢 |
| records-10k/records/sort-header@orders | −26% | −30%..−22% | −29% | −26% | −26% | −26% | −23% | 🟢 |
| records-plain/records/sort-header@orders30 | −11% | −20%..−5% | −12% | −7% | −11% | −17% | −15% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 359.69 → 367.66 (heap), blinkHeapGrowth -2.42 → -2.36 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 342.8 → 367.5 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), layoutCount 0 → 1 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 306.97 → 368.7 (heap), blinkHeapGrowth -2.25 → -2.36 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 308.89 → 313.75 (heap), blinkHeapGrowth -12.52 → -12.45 (heap)
- complexLogic/answer/type (7D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 297.19 → 313.87 (heap), blinkHeapGrowth -13.8 → -12.41 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 377.88 → 312.57 (heap), blinkHeapGrowth -2.35 → -12.45 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 40.28 → 40.69 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 41.7 → 40.31 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 40.88 → 40.4 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 146.51 → 147.61 (heap), blinkHeapGrowth -30.6 → -24.23 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 145.69 → 147.66 (heap), blinkHeapGrowth -27.82 → -35.17 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 139.34 → 148.69 (heap), blinkHeapGrowth -34.33 → -34.72 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 576.01 → 588.89 (heap), blinkHeapGrowth 6.5 → 6.57 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 583.08 → 586.23 (heap), blinkHeapGrowth 6.32 → 6.56 (heap)
- manyPages/pages/preview (30D): jsHeapGrowth 577.51 → 584.51 (heap), blinkHeapGrowth 6.39 → 6.5 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 270.19 → 271.5 (heap), blinkHeapGrowth 3.72 → 3.55 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 264.88 → 271.74 (heap), blinkHeapGrowth 36.84 → 3.49 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 255.37 → 272.5 (heap), blinkHeapGrowth 3.52 → 3.72 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 95.5 → 97.57 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 93.33 → 98.2 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 92.87 → 98.55 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 256.51 → 254.76 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 257.54 → 255.29 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 275.9 → 254.59 (heap), blinkHeapGrowth -1.64 → -1.91 (heap)
- records-10k/records/last@orders (1D): jsHeapGrowth 505.84 → 502.27 (heap)
- records-10k/records/last@orders (7D): jsHeapGrowth 505.2 → 502.94 (heap)
- records-10k/records/last@orders (30D): jsHeapGrowth 504.42 → 503.01 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 174.64 → 173.61 (heap), blinkHeapGrowth 56.79 → 55.33 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 175.06 → 173.92 (heap), blinkHeapGrowth 56.94 → 50.63 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 178.82 → 174.05 (heap), blinkHeapGrowth 31.51 → 57.07 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 474.53 → 476.46 (heap), blinkHeapGrowth 26.38 → 26.3 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 471.25 → 475.29 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 475.11 → 477.36 (heap), blinkHeapGrowth 30.51 → 26.38 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 106.32 → 106.34 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 106.17 → 106.16 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 104.6 → 106.17 (heap), blinkHeapGrowth 18.44 → 18.45 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 112.95 → 114.97 (heap), blinkHeapGrowth -1.31 → 13.88 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 115.13 → 114.67 (heap), blinkHeapGrowth -0.5 → 2.88 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 112.18 → 112.31 (heap), blinkHeapGrowth 4.65 → 2.35 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 150.82 → 154.96 (heap), blinkHeapGrowth 37.32 → 42.97 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 155.94 → 153.73 (heap), blinkHeapGrowth 42.37 → 42.87 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 153.45 → 154.39 (heap), blinkHeapGrowth 37.33 → 42.76 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 121.28 → 120.29 (heap), blinkHeapGrowth 16.86 → 16.85 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 117.91 → 119.98 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 114.13 → 120.14 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 137.61 → 140.21 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 133.21 → 139.61 (heap), blinkHeapGrowth 47.66 → 26.81 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 134.98 → 143.95 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 103.61 → 102.61 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 109.97 → 102.33 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 102.53 → 102.86 (heap)

Δ = today / build − 1.
