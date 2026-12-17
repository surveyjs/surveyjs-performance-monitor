# survey-library · react · 17.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49947388445

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 475 | 0% | 0% | 🟢 **−12%** |
| complexLogic/answer/first | 444 | 🔴 **+85%** | 🔴 **+66%** | 🔴 **+12%** |
| complexLogic/answer/type | 292 | +3% | 🟢 **−12%** | 🟢 **−28%** |
| complexLogic/load/paint | 1825 | 0% | 🟢 **−11%** | 🟢 **−15%** |
| expressions/load/paint | 4640 | −3% | +1% | −2% |
| large/load/paint | 759 | 0% | 0% | 🟢 **−9%** |
| manyPages/load/paint | 475 | 0% | 0% | −2% |
| manyPages/pages/locale | 93.1 | −2% | +3% | +1% |
| manyPages/pages/next10 | 272 | −1% | +1% | 0% |
| manyPages/pages/preview | 6962 | −1% | 0% | 🟢 **−24%** |
| records-10k/load/paint | 1071 | −1% | +1% | 🟢 **−39%** |
| records-10k/records/add-row@orders | 251 | +1% | +1% | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 450 | 0% | +2% | 🟢 **−17%** |
| records-10k/records/filter-set@orders | 447 | 0% | 0% | −6% |
| records-10k/records/last@orders | 213 | +1% | 0% | 🟢 **−17%** |
| records-10k/records/next@orders | 355 | +1% | +1% | 🟢 **−16%** |
| records-10k/records/sort-header@orders | 335 | +3% | +1% | 🟢 **−18%** |
| records-1k/load/paint | 763 | 0% | +5% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 50.3 | −3% | +5% | +1% |
| records-plain/records/next@panelsPaged | 43.1 | +1% | −1% | +1% |
| records-plain/records/sort-1@panels30 | 194 | −1% | +1% | 0% |
| records-plain/records/sort-1@panelsPaged | 54.7 | −1% | +4% | +1% |
| records-plain/records/sort-header@orders30 | 152 | 0% | 0% | −1% |
| records-plain/records/sort-header@ordersPaged | 77.2 | −2% | +1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| manyPages/pages/preview | blinkHeapGrowth | 6.25 | 6.26 | 6.32 | 🟢 **79.97** |
| records-10k/records/last@orders | jsHeapGrowth | 510.17 | 512.45 | 510.69 | 🔴 **294.46** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 468.15 | 471.59 | 470.49 | 🔴 **263.17** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | +85% | +72%..+109% | +89% | +84% | +80% | +95% | +102% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | +66% | +49%..+82% | +65% | +63% | +53% | +68% | +75% | 🟢 |
| complexLogic/answer/type | −12% | −16%..−8% | −14% | −9% | −12% | −14% | −12% | 🟢 |
| complexLogic/load/paint | −11% | −12%..−10% | −10% | −11% | −11% | −11% | −11% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−10% | −11% | −13% | −12% | −12% | −13% | 🟢 |
| complexLogic/answer/first | +12% | +9%..+16% | +12% | +11% | +12% | +15% | +14% | 🟢 |
| complexLogic/answer/type | −28% | −31%..−23% | −26% | −29% | −25% | −25% | −30% | 🟢 |
| complexLogic/load/paint | −15% | −17%..−13% | −15% | −15% | −15% | −17% | −15% | 🟢 |
| large/load/paint | −9% | −10%..−9% | −10% | −10% | −9% | −9% | −9% | 🟢 |
| manyPages/pages/preview | −24% | −26%..−22% | −24% | −24% | −23% | −25% | −23% | 🟢 |
| records-10k/load/paint | −39% | −40%..−37% | −38% | −39% | −40% | −38% | −38% | 🟢 |
| records-10k/records/add-row@orders | −17% | −18%..−15% | −16% | −17% | −17% | −16% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −19%..−14% | −16% | −16% | −16% | −18% | −18% | 🟢 |
| records-10k/records/last@orders | −17% | −19%..−12% | −18% | −16% | −13% | −16% | −16% | 🟢 |
| records-10k/records/next@orders | −16% | −20%..−12% | −14% | −17% | −18% | −15% | −15% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −21%..−14% | −17% | −18% | −19% | −16% | −20% | 🟢 |
| records-1k/load/paint | −10% | −12%..−8% | −10% | −10% | −10% | −12% | −9% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 340.24 → 323.73 (heap), blinkHeapGrowth -2.16 → -2.19 (heap)
- complexLogic/answer/first (7D): layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 326.23 → 323.41 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 390.98 → 322.5 (heap), blinkHeapGrowth -1.97 → -2.19 (heap)
- complexLogic/answer/type (1D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 293.39 → 283.49 (heap), blinkHeapGrowth -16.23 → -16.62 (heap)
- complexLogic/answer/type (7D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 263.6 → 290.75 (heap), blinkHeapGrowth -20.49 → -16.33 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 5 → 2 (render), recalcStyleCount 6 → 2 (render), jsHeapGrowth 294.33 → 287.6 (heap), blinkHeapGrowth -16.89 → -16.57 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 41.58 → 41.9 (heap), blinkHeapGrowth 2.54 → 2.58 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 41.22 → 42.02 (heap), blinkHeapGrowth 2.54 → 2.58 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 39.02 → 41.87 (heap), blinkHeapGrowth 2.66 → 2.54 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 140.01 → 140.73 (heap), blinkHeapGrowth 2 → 2.05 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 139.18 → 140.8 (heap), blinkHeapGrowth 2.05 → 1.99 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 144.37 → 141.26 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 573.84 → 579 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 578.75 → 577.96 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 548.09 → 577.37 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 261.45 → 256.73 (heap), blinkHeapGrowth 2.39 → 2.52 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 259.98 → 257.28 (heap), blinkHeapGrowth 2.52 → 2.58 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 267.73 → 260.34 (heap), blinkHeapGrowth 2.68 → 2.52 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 87.96 → 88.5 (heap), blinkHeapGrowth -24.52 → -27.82 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 93.12 → 90.46 (heap), blinkHeapGrowth -27.52 → -29.02 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 94.66 → 90.04 (heap), blinkHeapGrowth -38.69 → -25.43 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 270.35 → 268.49 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 269.79 → 268.96 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 261.03 → 267.64 (heap), blinkHeapGrowth -1.51 → 2.56 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 36.12 → 35.76 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 39.55 → 35.82 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 179.59 → 174.94 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 177.43 → 174.07 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 163.27 → 174.47 (heap), blinkHeapGrowth 27.5 → 31.63 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 23.38 → 24.3 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 23.99 → 22.94 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 27.62 → 24.31 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 110.44 → 108.82 (heap), blinkHeapGrowth 18.43 → 18.44 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 110.19 → 108.21 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 103.14 → 108.15 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 113.27 → 113.81 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 114.04 → 113.19 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 106.46 → 113.95 (heap), blinkHeapGrowth 0.04 → 13.87 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 156.33 → 157.11 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 155.19 → 157.06 (heap), blinkHeapGrowth 42.42 → 42.3 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 159.37 → 154.94 (heap), blinkHeapGrowth 38.04 → 42.28 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 118.16 → 118.9 (heap), blinkHeapGrowth 17.82 → 17.92 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 117.18 → 117.65 (heap), blinkHeapGrowth 17.91 → 18.03 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 109.87 → 118.18 (heap), blinkHeapGrowth 17.7 → 17.92 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 159.39 → 160.18 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 157.06 → 160.2 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 139.71 → 160.05 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 105.3 → 102.65 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 102.58 → 105.49 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 93.02 → 104.61 (heap), blinkHeapGrowth 7.51 → 8.54 (heap)

Δ = today / build − 1.
