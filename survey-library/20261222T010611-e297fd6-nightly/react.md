# survey-library · react · 22.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50941357007

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 487 | 0% | 0% | 🟢 **−12%** |
| complexLogic/answer/first | 236 | −2% | +2% | 🟢 **−39%** |
| complexLogic/answer/type | 283 | −3% | 0% | 🟢 **−30%** |
| complexLogic/load/paint | 2311 | 0% | +1% | 🟢 **−16%** |
| expressions/load/paint | 4541 | +2% | −1% | −6% |
| large/load/paint | 887 | 0% | +1% | −5% |
| manyPages/load/paint | 738 | 0% | +1% | +1% |
| manyPages/pages/locale | 55.7 | −4% | +1% | −1% |
| manyPages/pages/next10 | 273 | +4% | −1% | +1% |
| manyPages/pages/preview | 6150 | 0% | 0% | −2% |
| records-10k/load/paint | 1532 | −1% | −1% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 404 | +1% | −5% | 🟢 **−18%** |
| records-10k/records/edit-cell@orders | 277 | −3% | −7% | 🟢 **−20%** |
| records-10k/records/filter-set@orders | 522 | 0% | −7% | 🟢 **−13%** |
| records-10k/records/last@orders | 183 | 0% | −5% | 🟢 **−18%** |
| records-10k/records/next@orders | 182 | +1% | 🟢 **−9%** | 🟢 **−25%** |
| records-10k/records/sort-header@orders | 190 | 0% | −6% | 🟢 **−23%** |
| records-1k/load/paint | 664 | +1% | −5% | −8% |
| records-1k/records/next@ordersPanel | 73.8 | −2% | +2% | 0% |
| records-plain/records/next@panelsPaged | 70.6 | +1% | 0% | 0% |
| records-plain/records/sort-1@panels30 | 128 | −3% | 0% | 0% |
| records-plain/records/sort-1@panelsPaged | 81.5 | +4% | +1% | +3% |
| records-plain/records/sort-header@orders30 | 80.3 | −1% | 🟢 **−15%** | −16% |
| records-plain/records/sort-header@ordersPaged | 42.1 | −2% | −9% | −7% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 506.33 | 506.13 | 510.83 | 🔴 **306.07** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 472.59 | 472.03 | 472.62 | 🔴 **272.67** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/records/next@orders | −9% | −13%..−6% | −11% | −7% | −10% | −11% | −10% | 🟢 |
| records-plain/records/sort-header@orders30 | −15% | −19%..−12% | −17% | −15% | −15% | −14% | −18% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−11% | −12% | −12% | −13% | −13% | −12% | 🟢 |
| complexLogic/answer/first | −39% | −42%..−36% | −40% | −39% | −40% | −39% | −36% | 🟢 |
| complexLogic/answer/type | −30% | −35%..−25% | −33% | −31% | −31% | −30% | −26% | 🟢 |
| complexLogic/load/paint | −16% | −17%..−13% | −15% | −14% | −15% | −15% | −16% | 🟢 |
| records-10k/load/paint | −16% | −21%..−10% | −12% | −20% | −16% | −15% | −16% | 🟢 |
| records-10k/records/add-row@orders | −18% | −21%..−16% | −18% | −17% | −18% | −18% | −20% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −29%..−8% | −15% | −27% | −19% | −21% | −15% | 🟢 |
| records-10k/records/filter-set@orders | −13% | −14%..−11% | −12% | −13% | −13% | −13% | −12% | 🟢 |
| records-10k/records/last@orders | −18% | −19%..−16% | −18% | −18% | −17% | −18% | −17% | 🟢 |
| records-10k/records/next@orders | −25% | −30%..−21% | −24% | −24% | −26% | −27% | −28% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −28%..−17% | −19% | −22% | −22% | −24% | −26% | 🟢 |
| records-plain/records/sort-header@orders30 | −16% | −27%..−6% | −8% | −22% | −19% | −16% | −18% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 339.43 → 338.91 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 335.49 → 337.94 (heap), blinkHeapGrowth -2.16 → -2.35 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 405.99 → 339.93 (heap), blinkHeapGrowth -2.19 → -2.16 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 290.48 → 288.51 (heap), blinkHeapGrowth -15.9 → 0.88 (heap)
- complexLogic/answer/type (7D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 288.11 → 289.78 (heap), blinkHeapGrowth -16.18 → -16.62 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 309.15 → 293.61 (heap), blinkHeapGrowth -2.35 → -16.65 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 42.24 → 41.39 (heap), blinkHeapGrowth 2.32 → 2.17 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 41.54 → 41.41 (heap), blinkHeapGrowth 2.32 → 2.47 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 42 → 42.25 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 140.99 → 140.83 (heap), blinkHeapGrowth 0.83 → 2.04 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 140.19 → 138.91 (heap), blinkHeapGrowth 0.82 → 0.83 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 143.07 → 140.16 (heap), blinkHeapGrowth 1.99 → 0.82 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 579.88 → 578.73 (heap), blinkHeapGrowth 6.26 → 6.2 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 578.44 → 577.58 (heap), blinkHeapGrowth 6.07 → 6.14 (heap)
- manyPages/pages/preview (30D): jsHeapGrowth 583.48 → 579.1 (heap), blinkHeapGrowth 6.33 → 6.14 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 263.81 → 263.99 (heap), blinkHeapGrowth 3.95 → 4.19 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 258.85 → 260.87 (heap), blinkHeapGrowth 3.81 → 3.94 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 251.57 → 262.41 (heap), blinkHeapGrowth 3.58 → 3.94 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 92.72 → 91.96 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 88.28 → 90.47 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 89.4 → 91.81 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 258.77 → 258.7 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 269.67 → 259.05 (heap), blinkHeapGrowth -1.64 → -1.65 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 271.24 → 259.2 (heap), blinkHeapGrowth -1.64 → -1.65 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 39.91 → 35.76 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 176.71 → 175.35 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 176.83 → 174.23 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 169.49 → 175.14 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 26.21 → 25.52 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 26.35 → 26.38 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 30.42 → 24.88 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 117.66 → 117.79 (heap), blinkHeapGrowth 28.23 → 20.96 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 121.88 → 117.7 (heap), blinkHeapGrowth 28.92 → 20.83 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 115.64 → 117.61 (heap), blinkHeapGrowth 35.05 → 20.83 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 113.18 → 113.72 (heap), blinkHeapGrowth 12.68 → 12.7 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 114.53 → 113.98 (heap), blinkHeapGrowth 12.75 → 12.74 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 109.29 → 113.4 (heap), blinkHeapGrowth 12.75 → 12.68 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 157.13 → 156.62 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 157.13 → 157.37 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 151.65 → 156.65 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 118.18 → 118.92 (heap), blinkHeapGrowth 16.86 → 16.85 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 111.88 → 118.87 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 137.89 → 137.93 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 139.52 → 138.18 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 129.28 → 137.8 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 108.79 → 108.21 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.61 → 105.89 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 100.06 → 108.79 (heap)

Δ = today / build − 1.
