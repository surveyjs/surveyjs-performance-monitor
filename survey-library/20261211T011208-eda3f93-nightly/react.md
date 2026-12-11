# survey-library · react · 11.12.2026 01:12 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48688133283

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 354 | 0% | +1% | 🟢 **−10%** |
| complexLogic/answer/first | 186 | +1% | +1% | 🟢 **−28%** |
| complexLogic/answer/type | 512 | +2% | +1% | 🟢 **−14%** |
| complexLogic/load/paint | 1480 | 0% | +1% | −5% |
| expressions/load/paint | 5655 | 0% | +2% | −2% |
| large/load/paint | 1008 | 0% | 0% | 🟢 **−11%** |
| manyPages/load/paint | 502 | +1% | −1% | −5% |
| manyPages/pages/locale | 64.9 | −3% | +2% | +1% |
| manyPages/pages/next10 | 299 | 0% | +3% | −2% |
| manyPages/pages/preview | 4509 | +1% | 0% | 🟢 **−24%** |
| records-10k/load/paint | 1506 | 0% | 🟢 **−10%** | 🟢 **−37%** |
| records-10k/records/add-row@orders | 337 | 0% | 🟢 **−17%** | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 248 | 0% | 🟢 **−15%** | 🟢 **−17%** |
| records-10k/records/filter-set@orders | 451 | +1% | −8% | −7% |
| records-10k/records/last@orders | 199 | −3% | 🟢 **−17%** | 🟢 **−17%** |
| records-10k/records/next@orders | 195 | 0% | 🟢 **−19%** | 🟢 **−16%** |
| records-10k/records/sort-header@orders | 356 | +1% | 🟢 **−17%** | 🟢 **−18%** |
| records-1k/load/paint | 1229 | 0% | −2% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 45.6 | +5% | 0% | 0% |
| records-plain/records/next@panelsPaged | 46.3 | 0% | 0% | +4% |
| records-plain/records/sort-1@panels30 | 175 | +2% | −1% | −2% |
| records-plain/records/sort-1@panelsPaged | 76 | +1% | +1% | +3% |
| records-plain/records/sort-header@orders30 | 132 | 0% | +1% | +2% |
| records-plain/records/sort-header@ordersPaged | 44.5 | 0% | −2% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/first | blinkHeapGrowth | -9.43 | -9.43 | 🔴 **-32.64** | -27.54 |
| records-10k/records/add-row@orders | blinkHeapGrowth | 37.59 | 41.56 | 🔴 **3.41** | 🔴 **3.48** |
| records-10k/records/last@orders | jsHeapGrowth | 512.77 | 512.89 | 515.35 | 🔴 **290** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 471.18 | 470.95 | 471.96 | 🔴 **261.42** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −10% | −11%..−10% | −10% | −10% | −11% | −10% | −11% | 🟢 |
| records-10k/records/add-row@orders | −17% | −22%..−9% | −17% | −15% | −14% | −12% | −21% | 🟢 |
| records-10k/records/edit-cell@orders | −15% | −17%..−13% | −16% | −13% | −15% | −16% | −15% | 🟢 |
| records-10k/records/last@orders | −17% | −20%..−13% | −14% | −18% | −17% | −15% | −18% | 🟢 |
| records-10k/records/next@orders | −19% | −23%..−14% | −19% | −21% | −16% | −20% | −17% | 🟢 |
| records-10k/records/sort-header@orders | −17% | −22%..−13% | −20% | −18% | −20% | −16% | −15% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −12%..−8% | −10% | −9% | −11% | −11% | −10% | 🟢 |
| complexLogic/answer/first | −28% | −30%..−26% | −29% | −27% | −28% | −30% | −28% | 🟢 |
| complexLogic/answer/type | −14% | −16%..−11% | −15% | −12% | −14% | −14% | −13% | 🟢 |
| large/load/paint | −11% | −12%..−9% | −11% | −10% | −11% | −10% | −11% | 🟢 |
| manyPages/pages/preview | −24% | −27%..−20% | −24% | −24% | −21% | −26% | −23% | 🟢 |
| records-10k/load/paint | −37% | −38%..−36% | −37% | −38% | −37% | −37% | −37% | 🟢 |
| records-10k/records/add-row@orders | −16% | −21%..−11% | −15% | −18% | −13% | −16% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −19%..−15% | −17% | −16% | −17% | −16% | −18% | 🟢 |
| records-10k/records/last@orders | −17% | −22%..−13% | −15% | −18% | −21% | −16% | −18% | 🟢 |
| records-10k/records/next@orders | −16% | −21%..−13% | −16% | −15% | −17% | −18% | −20% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −21%..−13% | −19% | −14% | −18% | −19% | −18% | 🟢 |
| records-1k/load/paint | −10% | −11%..−9% | −10% | −10% | −10% | −9% | −10% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (1D): layoutCount 0 → 1 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 323.61 → 324.91 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 313.3 → 322.85 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 3 → 2 (render), jsHeapGrowth 378.45 → 323.01 (heap)
- complexLogic/answer/type (1D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 264.51 → 266.57 (heap)
- complexLogic/answer/type (7D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 251.8 → 262.31 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 6 → 2 (render), recalcStyleCount 7 → 2 (render), jsHeapGrowth 290.63 → 267.32 (heap), blinkHeapGrowth -2.09 → -2.29 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 41.28 → 41.35 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 38.68 → 41.05 (heap), blinkHeapGrowth 2.67 → 2.47 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 138.84 → 139.79 (heap), blinkHeapGrowth -25.97 → -32.84 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 139.65 → 138.96 (heap), blinkHeapGrowth -27.63 → -28.06 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 145.48 → 138.86 (heap), blinkHeapGrowth 0.84 → -33.71 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 577.02 → 577.49 (heap), blinkHeapGrowth 5.16 → 5.55 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 575.12 → 578.86 (heap), blinkHeapGrowth 5.72 → 5.06 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 545.99 → 573.18 (heap), blinkHeapGrowth 6.22 → 5.43 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 260.39 → 260.72 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 260.28 → 260.56 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 259.98 → 261.72 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 83.61 → 80.85 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 90.85 → 79.81 (heap), blinkHeapGrowth 0.67 → 0.74 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 93.11 → 83.34 (heap), blinkHeapGrowth 0.67 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 271.57 → 265.83 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 274.29 → 269.15 (heap), blinkHeapGrowth 2.54 → 2.56 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 259.1 → 268.8 (heap), blinkHeapGrowth -1.51 → 2.56 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 40.28 → 35.76 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 39.91 → 35.76 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 176.89 → 176.85 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 183.91 → 176.81 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 163.04 → 176.05 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 23.39 → 24.44 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 27.55 → 23.2 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 27.86 → 23.2 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 109.92 → 110.31 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 104.09 → 110.52 (heap), blinkHeapGrowth 18.44 → 18.43 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 114.15 → 112.91 (heap), blinkHeapGrowth 13.88 → 3.74 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 112.66 → 114.39 (heap), blinkHeapGrowth 1.74 → 13.88 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 107.28 → 110.72 (heap), blinkHeapGrowth 3.82 → 0.2 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 154.38 → 154.03 (heap), blinkHeapGrowth 42.31 → 42.43 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 155.1 → 153.91 (heap), blinkHeapGrowth 42.08 → 42.43 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 160.29 → 153.44 (heap), blinkHeapGrowth 36.93 → 42.36 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 117.69 → 116.98 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 117.39 → 116.9 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 110.5 → 117.63 (heap), blinkHeapGrowth 16.89 → 16.85 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 139.85 → 135.93 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 136.19 → 136.81 (heap), blinkHeapGrowth 27.29 → 27.25 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 122.71 → 140.03 (heap), blinkHeapGrowth 27.44 → 27.56 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 104.8 → 104.68 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 103.98 → 104.54 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 94.38 → 105.38 (heap), blinkHeapGrowth 8.36 → 9.39 (heap)

Δ = today / build − 1.
