# survey-library · react · 18.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50198085837

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 663 | 0% | 0% | 🟢 **−10%** |
| complexLogic/answer/first | 154 | 🟢 **−47%** | 🟢 **−14%** | 🟢 **−40%** |
| complexLogic/answer/type | 246 | 0% | 🟢 **−16%** | 🟢 **−30%** |
| complexLogic/load/paint | 1408 | +3% | 🟢 **−10%** | 🟢 **−16%** |
| expressions/load/paint | 5779 | 0% | 0% | −3% |
| large/load/paint | 753 | −1% | −1% | −2% |
| manyPages/load/paint | 690 | 0% | +3% | +5% |
| manyPages/pages/locale | 61.5 | +3% | −2% | +1% |
| manyPages/pages/next10 | 354 | −2% | −2% | −4% |
| manyPages/pages/preview | 5301 | 0% | −1% | 🟢 **−23%** |
| records-10k/load/paint | 1527 | −2% | +1% | 🟢 **−37%** |
| records-10k/records/add-row@orders | 349 | −4% | +1% | 🟢 **−14%** |
| records-10k/records/edit-cell@orders | 411 | −2% | +1% | 🟢 **−15%** |
| records-10k/records/filter-set@orders | 460 | +1% | 0% | −6% |
| records-10k/records/last@orders | 284 | +1% | +3% | 🟢 **−16%** |
| records-10k/records/next@orders | 352 | 0% | +1% | 🟢 **−17%** |
| records-10k/records/sort-header@orders | 364 | 0% | +1% | 🟢 **−20%** |
| records-1k/load/paint | 676 | 0% | 0% | −9% |
| records-1k/records/next@ordersPanel | 88.6 | −1% | −2% | +8% |
| records-plain/records/next@panelsPaged | 52.9 | −2% | 0% | +2% |
| records-plain/records/sort-1@panels30 | 132 | +1% | +2% | −2% |
| records-plain/records/sort-1@panelsPaged | 54.9 | +3% | +2% | +3% |
| records-plain/records/sort-header@orders30 | 168 | −2% | −3% | −5% |
| records-plain/records/sort-header@ordersPaged | 42.4 | 0% | −3% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/add-row@orders | blinkHeapGrowth | 34.91 | 45.75 | 3.41 | 🔴 **3.27** |
| records-10k/records/last@orders | jsHeapGrowth | 507.61 | 507.56 | 510.8 | 🔴 **295.31** |
|  | blinkHeapGrowth | 86.91 | 86.25 | 92.98 | 🔴 **39.97** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 468.99 | 469.48 | 470.52 | 🔴 **268.33** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −47% | −49%..−46% | −47% | −48% | −47% | −48% | −49% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −14% | −15%..−12% | −13% | −14% | −14% | −13% | −12% | 🟢 |
| complexLogic/answer/type | −16% | −19%..−12% | −14% | −15% | −18% | −14% | −18% | 🟢 |
| complexLogic/load/paint | −10% | −14%..−5% | −6% | −10% | −12% | −10% | −10% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −11%..−9% | −10% | −10% | −10% | −10% | −10% | 🟢 |
| complexLogic/answer/first | −40% | −42%..−37% | −39% | −42% | −39% | −40% | −39% | 🟢 |
| complexLogic/answer/type | −30% | −31%..−27% | −29% | −28% | −30% | −31% | −29% | 🟢 |
| complexLogic/load/paint | −16% | −17%..−14% | −16% | −15% | −16% | −16% | −14% | 🟢 |
| manyPages/pages/preview | −23% | −24%..−22% | −23% | −23% | −23% | −24% | −23% | 🟢 |
| records-10k/load/paint | −37% | −38%..−35% | −36% | −36% | −36% | −38% | −37% | 🟢 |
| records-10k/records/add-row@orders | −14% | −18%..−10% | −13% | −13% | −13% | −17% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −15% | −21%..−10% | −13% | −18% | −16% | −14% | −19% | 🟢 |
| records-10k/records/last@orders | −16% | −19%..−12% | −12% | −17% | −15% | −15% | −16% | 🟢 |
| records-10k/records/next@orders | −17% | −21%..−12% | −13% | −16% | −18% | −17% | −18% | 🟢 |
| records-10k/records/sort-header@orders | −20% | −22%..−17% | −18% | −21% | −20% | −19% | −21% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 326.1 → 334.94 (heap), blinkHeapGrowth -29.12 → -30.02 (heap)
- complexLogic/answer/first (7D): layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 324.1 → 337.48 (heap), blinkHeapGrowth -10.17 → -30.02 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), layoutCount 0 → 1 (render), jsHeapGrowth 405.64 → 334.98 (heap), blinkHeapGrowth -28.21 → -23.01 (heap)
- complexLogic/answer/type (1D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 282.43 → 278.21 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 266.26 → 280.8 (heap), blinkHeapGrowth -23.45 → -16.62 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 6 → 2 (render), recalcStyleCount 7 → 2 (render), jsHeapGrowth 292.04 → 281.97 (heap), blinkHeapGrowth -16.28 → -16.62 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 41.78 → 41.42 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 40.9 → 41.72 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 38.68 → 41.87 (heap), blinkHeapGrowth 2.67 → 2.47 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 142.38 → 140.93 (heap), blinkHeapGrowth -1.51 → 7.95 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 141.05 → 141.3 (heap), blinkHeapGrowth 35.19 → 11.6 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 142.66 → 140.58 (heap), blinkHeapGrowth 27.42 → 25.42 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 579.83 → 578.18 (heap), blinkHeapGrowth 5.97 → 6.04 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 580.79 → 578.75 (heap), blinkHeapGrowth 6.26 → 6.15 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 550.27 → 578.13 (heap), blinkHeapGrowth 12.72 → 5.94 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 256.24 → 258.39 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 260.36 → 257.88 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 266.8 → 255.59 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 88.1 → 89.36 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 90.23 → 88.56 (heap), blinkHeapGrowth -25.08 → -24.52 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 92.59 → 91.45 (heap), blinkHeapGrowth -30.35 → -18.69 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 266.3 → 266.87 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 268.55 → 266.07 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 264.49 → 266.87 (heap), blinkHeapGrowth -1.65 → 2.56 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 174.16 → 173.97 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 176.47 → 174.96 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 167.13 → 174.18 (heap), blinkHeapGrowth 27.36 → 31.63 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 23.39 → 23.2 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 23.39 → 24.37 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 27.04 → 24.51 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 132.03 → 132.61 (heap), blinkHeapGrowth 41.39 → 39.72 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 132.51 → 132.36 (heap), blinkHeapGrowth 43.46 → 41.54 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 121.72 → 131.86 (heap), blinkHeapGrowth 34.51 → 42.19 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 113.96 → 114.65 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 114.27 → 114.12 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 108.66 → 114.06 (heap), blinkHeapGrowth 13.87 → 12.68 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 156.77 → 158.32 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 154.84 → 156.15 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 157.7 → 156.72 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 118.19 → 117.5 (heap), blinkHeapGrowth 17.7 → 17.8 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 118.64 → 118.12 (heap), blinkHeapGrowth 17.79 → 17.7 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 109.01 → 118.05 (heap), blinkHeapGrowth 17.91 → 18.03 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 182.47 → 180.88 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 181.35 → 184.39 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 163.56 → 181.56 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 105.06 → 105.68 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 104.66 → 105.02 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 92.65 → 105.4 (heap), blinkHeapGrowth 8.36 → 9.39 (heap)

Δ = today / build − 1.
