# survey-library · react · 15.12.2026 01:11 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49435951165

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 343 | 0% | 0% | 🟢 **−11%** |
| complexLogic/answer/first | 185 | 0% | 🟢 **−11%** | 🟢 **−41%** |
| complexLogic/answer/type | 363 | −1% | 🟢 **−13%** | 🟢 **−24%** |
| complexLogic/load/paint | 1292 | 0% | 🟢 **−12%** | 🟢 **−17%** |
| expressions/load/paint | 3622 | +1% | 0% | −3% |
| large/load/paint | 530 | 0% | 0% | 🟢 **−11%** |
| manyPages/load/paint | 579 | −1% | −1% | −1% |
| manyPages/pages/locale | 57.9 | +1% | +1% | +5% |
| manyPages/pages/next10 | 207 | +6% | −4% | −4% |
| manyPages/pages/preview | 4689 | +1% | −1% | 🟢 **−24%** |
| records-10k/load/paint | 1109 | 0% | 0% | 🟢 **−38%** |
| records-10k/records/add-row@orders | 251 | +2% | 0% | 🟢 **−15%** |
| records-10k/records/edit-cell@orders | 245 | 0% | 0% | 🟢 **−17%** |
| records-10k/records/filter-set@orders | 695 | +1% | +1% | −7% |
| records-10k/records/last@orders | 358 | −1% | +2% | 🟢 **−15%** |
| records-10k/records/next@orders | 193 | +1% | +2% | 🟢 **−15%** |
| records-10k/records/sort-header@orders | 288 | +1% | −1% | 🟢 **−17%** |
| records-1k/load/paint | 1129 | 0% | 0% | 🟢 **−9%** |
| records-1k/records/next@ordersPanel | 48.4 | −3% | +2% | +3% |
| records-plain/records/next@panelsPaged | 82 | 0% | +7% | +6% |
| records-plain/records/sort-1@panels30 | 101 | −2% | +3% | +1% |
| records-plain/records/sort-1@panelsPaged | 49.6 | 0% | +1% | +4% |
| records-plain/records/sort-header@orders30 | 121 | +1% | −1% | −2% |
| records-plain/records/sort-header@ordersPaged | 47 | +1% | −4% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 510.39 | 510.14 | 508.09 | 🔴 **290.81** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 471.33 | 470.59 | 470.54 | 🔴 **264.1** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −11% | −16%..−6% | −12% | −12% | −10% | −14% | −7% | 🟢 |
| complexLogic/answer/type | −13% | −18%..−9% | −13% | −14% | −16% | −11% | −13% | 🟢 |
| complexLogic/load/paint | −12% | −13%..−10% | −11% | −12% | −12% | −12% | −13% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −12%..−9% | −11% | −11% | −11% | −11% | −10% | 🟢 |
| complexLogic/answer/first | −41% | −42%..−39% | −40% | −41% | −40% | −41% | −41% | 🟢 |
| complexLogic/answer/type | −24% | −29%..−17% | −28% | −23% | −20% | −22% | −24% | 🟢 |
| complexLogic/load/paint | −17% | −19%..−14% | −16% | −18% | −15% | −17% | −16% | 🟢 |
| large/load/paint | −11% | −15%..−8% | −14% | −11% | −9% | −12% | −11% | 🟢 |
| manyPages/pages/preview | −24% | −26%..−22% | −24% | −26% | −24% | −23% | −24% | 🟢 |
| records-10k/load/paint | −38% | −39%..−36% | −37% | −37% | −38% | −39% | −37% | 🟢 |
| records-10k/records/add-row@orders | −15% | −17%..−13% | −15% | −16% | −15% | −15% | −14% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −18%..−15% | −17% | −16% | −17% | −15% | −16% | 🟢 |
| records-10k/records/last@orders | −15% | −19%..−12% | −16% | −18% | −13% | −15% | −15% | 🟢 |
| records-10k/records/next@orders | −15% | −21%..−11% | −14% | −19% | −15% | −18% | −14% | 🟢 |
| records-10k/records/sort-header@orders | −17% | −23%..−12% | −14% | −16% | −20% | −19% | −19% | 🟢 |
| records-1k/load/paint | −9% | −11%..−8% | −8% | −9% | −10% | −9% | −10% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 333.07 → 336.26 (heap), blinkHeapGrowth -10.51 → -11.68 (heap)
- complexLogic/answer/first (7D): layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 323.7 → 336.73 (heap), blinkHeapGrowth -2.28 → -8.5 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), layoutCount 0 → 1 (render), jsHeapGrowth 388.58 → 337.32 (heap), blinkHeapGrowth -2.15 → -8.33 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 283.01 → 281.93 (heap), blinkHeapGrowth -16.29 → -15.81 (heap)
- complexLogic/answer/type (7D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 268.1 → 281.84 (heap), blinkHeapGrowth -2.35 → -16.25 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 5 → 2 (render), recalcStyleCount 6 → 2 (render), jsHeapGrowth 291.9 → 283.01 (heap), blinkHeapGrowth -2.21 → -2.29 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 40.56 → 41.65 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 40.99 → 41.43 (heap), blinkHeapGrowth 2.32 → 2.47 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 38.71 → 41.84 (heap), blinkHeapGrowth 2.53 → 2.47 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 113.95 → 126.72 (heap), blinkHeapGrowth 0.11 → -0.05 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 125.29 → 125.38 (heap), blinkHeapGrowth -0.06 → -0.05 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 130.39 → 125.1 (heap), blinkHeapGrowth 0.85 → -0.05 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 576 → 576.89 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 577.88 → 573.75 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 549.83 → 576.21 (heap), blinkHeapGrowth 6.78 → 6.07 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 258.12 → 260.81 (heap), blinkHeapGrowth 6.48 → 2.52 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 259.81 → 258.28 (heap), blinkHeapGrowth 2.47 → 2.52 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 268.96 → 262.03 (heap), blinkHeapGrowth 2.93 → 2.27 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 81.59 → 82.84 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 81.21 → 83.37 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 95.12 → 80.86 (heap), blinkHeapGrowth 0.67 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 269.77 → 269.41 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 270.29 → 270.44 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 262.84 → 270.36 (heap), blinkHeapGrowth -1.51 → -1.65 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 40.16 → 36.01 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 36.1 → 36.01 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 177.56 → 179.35 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 177.56 → 180.81 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 162.18 → 178.7 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 26.54 → 26.73 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 30.88 → 26.82 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 28.16 → 26.82 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 110.13 → 110.37 (heap), blinkHeapGrowth 18.43 → 18.44 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 110.47 → 110.25 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 103.15 → 110.67 (heap), blinkHeapGrowth 18.44 → 18.43 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 131.7 → 117.2 (heap), blinkHeapGrowth 22.55 → 12.76 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 117.7 → 134.01 (heap), blinkHeapGrowth 12.74 → 15.11 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 108.12 → 129.98 (heap), blinkHeapGrowth 12.74 → 15.13 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 129.8 → 128.88 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 127.08 → 129.97 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 129.41 → 128.14 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 118.84 → 117.6 (heap), blinkHeapGrowth 17.58 → 17.7 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 117.01 → 118.24 (heap), blinkHeapGrowth 17.58 → 17.62 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 109.74 → 118.4 (heap), blinkHeapGrowth 17.56 → 17.7 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 138.08 → 138.07 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 135.82 → 139.62 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 122.59 → 139.93 (heap), blinkHeapGrowth 27.06 → 27.17 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 105.31 → 105.64 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.52 → 103.19 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 93.4 → 105.38 (heap), blinkHeapGrowth 8.36 → 9.39 (heap)

Δ = today / build − 1.
