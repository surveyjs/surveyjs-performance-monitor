# survey-library · react · 13.12.2026 01:13 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49049899555

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 675 | = today | 0% | 🟢 **−10%** |
| complexLogic/answer/first | 163 | = today | 🟢 **−13%** | 🟢 **−37%** |
| complexLogic/answer/type | 467 | = today | −13% | 🟢 **−23%** |
| complexLogic/load/paint | 2429 | = today | −9% | 🟢 **−15%** |
| expressions/load/paint | 3387 | = today | −2% | +2% |
| large/load/paint | 747 | = today | 0% | 🟢 **−11%** |
| manyPages/load/paint | 459 | = today | −2% | −1% |
| manyPages/pages/locale | 56.2 | = today | +1% | +1% |
| manyPages/pages/next10 | 255 | = today | −2% | −6% |
| manyPages/pages/preview | 4800 | = today | −1% | 🟢 **−22%** |
| records-10k/load/paint | 1100 | = today | 🟢 **−9%** | 🟢 **−37%** |
| records-10k/records/add-row@orders | 441 | = today | 🟢 **−12%** | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 286 | = today | 🟢 **−14%** | 🟢 **−16%** |
| records-10k/records/filter-set@orders | 671 | = today | −7% | −8% |
| records-10k/records/last@orders | 370 | = today | 🟢 **−17%** | 🟢 **−15%** |
| records-10k/records/next@orders | 196 | = today | 🟢 **−17%** | 🟢 **−16%** |
| records-10k/records/sort-header@orders | 233 | = today | 🟢 **−18%** | 🟢 **−18%** |
| records-1k/load/paint | 1214 | = today | −3% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 62.8 | = today | +2% | +2% |
| records-plain/records/next@panelsPaged | 41.5 | = today | +1% | 0% |
| records-plain/records/sort-1@panels30 | 182 | = today | 0% | +1% |
| records-plain/records/sort-1@panelsPaged | 86.4 | = today | +5% | +6% |
| records-plain/records/sort-header@orders30 | 103 | = today | −3% | −2% |
| records-plain/records/sort-header@ordersPaged | 71.9 | = today | 0% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 510.04499999999996 | — | 512.59 | 🔴 **287.31** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 470.61 | — | 471.3 | 🔴 **261.56** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −13% | −19%..−8% | −14% | −12% | −16% | −15% | −9% | 🟢 |
| complexLogic/answer/type | −13% | −20%..−2% | −12% | −14% | −3% | −13% | −13% | 🔴 |
| records-10k/load/paint | −9% | −13%..−6% | −7% | −9% | −12% | −10% | −9% | 🟢 |
| records-10k/records/add-row@orders | −12% | −18%..−8% | −11% | −17% | −14% | −12% | −11% | 🟢 |
| records-10k/records/edit-cell@orders | −14% | −17%..−8% | −9% | −12% | −13% | −15% | −14% | 🟢 |
| records-10k/records/last@orders | −17% | −20%..−14% | −17% | −16% | −19% | −18% | −16% | 🟢 |
| records-10k/records/next@orders | −17% | −23%..−11% | −17% | −17% | −14% | −16% | −22% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −26%..−8% | −11% | −18% | −22% | −17% | −21% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −11%..−10% | −11% | −11% | −10% | −10% | −10% | 🟢 |
| complexLogic/answer/first | −37% | −39%..−35% | −38% | −35% | −37% | −37% | −37% | 🟢 |
| complexLogic/answer/type | −23% | −27%..−21% | −26% | −22% | −25% | −25% | −24% | 🟢 |
| complexLogic/load/paint | −15% | −17%..−14% | −15% | −15% | −17% | −15% | −16% | 🟢 |
| large/load/paint | −11% | −14%..−7% | −11% | −8% | −13% | −11% | −10% | 🟢 |
| manyPages/pages/preview | −22% | −32%..−13% | −20% | −31% | −21% | −21% | −22% | 🟢 |
| records-10k/load/paint | −37% | −39%..−36% | −37% | −37% | −37% | −38% | −39% | 🟢 |
| records-10k/records/add-row@orders | −17% | −21%..−14% | −20% | −16% | −18% | −17% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −16% | −21%..−11% | −16% | −12% | −19% | −18% | −16% | 🟢 |
| records-10k/records/last@orders | −15% | −17%..−12% | −15% | −16% | −13% | −16% | −15% | 🟢 |
| records-10k/records/next@orders | −16% | −17%..−13% | −16% | −17% | −15% | −14% | −14% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −27%..−3% | −5% | −17% | −17% | −18% | −20% | 🟢 |
| records-1k/load/paint | −10% | −11%..−9% | −9% | −10% | −10% | −9% | −10% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (7D): layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 312.96 → 337.32 (heap), blinkHeapGrowth -31.55 → -9.41 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 3 → 2 (render), jsHeapGrowth 388.44 → 334.27 (heap), blinkHeapGrowth -23.72 → -22.98 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 257.33 → 282.09 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 5 → 2 (render), recalcStyleCount 6 → 2 (render), jsHeapGrowth 292.06 → 283.69 (heap), blinkHeapGrowth -2.15 → -2.29 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (7D): jsHeapGrowth 40.74 → 40.89 (heap), blinkHeapGrowth 2.32 → 2.47 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 37.7 → 40.95 (heap), blinkHeapGrowth 2.67 → 2.32 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 143.12 → 139.11 (heap), blinkHeapGrowth 0.88 → -0.3 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 142.92 → 127.83 (heap), blinkHeapGrowth 0.82 → 0.89 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 576.9 → 579.75 (heap), blinkHeapGrowth 6.32 → 6.26 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 549.91 → 574.88 (heap), blinkHeapGrowth 8.65 → 6.32 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 259.96 → 260.58 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 266.45 → 259.94 (heap), blinkHeapGrowth 3.96 → 3.82 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 91.05 → 89.08 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 93.4 → 89.97 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 272.03 → 270.02 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 259.95 → 269.15 (heap), blinkHeapGrowth -1.51 → -1.65 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 35.96 → 36.01 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 36.1 → 36.01 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 183.38 → 180.2 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 164.15 → 179.07 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 30.83 → 26.26 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 75.61 → 26.17 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 110.66 → 110.09 (heap), blinkHeapGrowth 17.51 → 17.5 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 104.2 → 110.13 (heap), blinkHeapGrowth 17.51 → 17.5 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 114.02 → 114.96 (heap), blinkHeapGrowth 3.74 → 3.7 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 106.88 → 115.12 (heap), blinkHeapGrowth -2.32 → -0.14 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 154.35 → 153.78 (heap), blinkHeapGrowth 42.28 → 42.17 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 159.75 → 156.74 (heap), blinkHeapGrowth 31.43 → 41.93 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 133.46 → 135.38 (heap), blinkHeapGrowth 19.89 → 19.85 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 125.73 → 135.86 (heap), blinkHeapGrowth 19.88 → 19.85 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 136.88 → 140.71 (heap), blinkHeapGrowth 1.05 → 1.14 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 122.37 → 140.73 (heap), blinkHeapGrowth -1.21 → 1.14 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 103.36 → 105.1 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 93.2 → 105.84 (heap), blinkHeapGrowth 7.51 → 8.54 (heap)

Δ = today / build − 1.
