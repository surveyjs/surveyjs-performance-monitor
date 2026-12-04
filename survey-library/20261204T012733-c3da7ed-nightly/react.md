# survey-library · react · 04.12.2026 01:27 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47243594995

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 668 | −2% | 🟢 **−11%** | 🟢 **−12%** |
| complexLogic/answer/first | 272 | −4% | 🟢 **−28%** | 🟢 **−28%** |
| complexLogic/answer/type | 537 | −1% | 🟢 **−14%** | 🟢 **−11%** |
| complexLogic/load/paint | 1467 | −2% | −6% | −4% |
| expressions/load/paint | 3611 | −1% | −1% | −5% |
| large/load/paint | 741 | −1% | +1% | −8% |
| manyPages/load/paint | 549 | +1% | +1% | −1% |
| manyPages/pages/locale | 51.5 | −2% | 0% | −8% |
| manyPages/pages/next10 | 270 | 0% | +2% | 0% |
| manyPages/pages/preview | 5329 | 0% | −1% | 🟢 **−29%** |
| records-10k/load/paint | 2261 | −8% | −8% | 🟢 **−30%** |
| records-10k/records/add-row@orders | 292 | +3% | −3% | 0% |
| records-10k/records/edit-cell@orders | 286 | −1% | −5% | 🟢 **−11%** |
| records-10k/records/filter-set@orders | 487 | 0% | +1% | −4% |
| records-10k/records/last@orders | 332 | 0% | −2% | 🟢 **−50%** |
| records-10k/records/next@orders | 236 | +2% | −1% | 🟢 **−56%** |
| records-10k/records/sort-header@orders | 251 | −1% | 0% | 🟢 **−52%** |
| records-1k/load/paint | 697 | −2% | −2% | 🟢 **−12%** |
| records-1k/records/next@ordersPanel | 95 | 0% | +3% | 🟢 **−71%** |
| records-plain/records/next@panelsPaged | 78.2 | −1% | −3% | 🟢 **−71%** |
| records-plain/records/sort-1@panels30 | 181 | +2% | 0% | 🟢 **−73%** |
| records-plain/records/sort-1@panelsPaged | 73.4 | +1% | −1% | 🟢 **−69%** |
| records-plain/records/sort-header@orders30 | 109 | 0% | 0% | 🟢 **−71%** |
| records-plain/records/sort-header@ordersPaged | 76.4 | +1% | 0% | 🟢 **−65%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 256.17 | 280.6 | 🟢 **377.2** | 244.49 |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 89.74 | 89.53 | 89.63 | 🟢 **140.61** |
| records-10k/records/last@orders | jsHeapGrowth | 512.94 | 505 | 504.74 | 🔴 **264.54** |
|  | blinkHeapGrowth | 39.97 | = | 40.04 | 🔴 **-1.57** |
| records-10k/records/next@orders | jsHeapGrowth | 181.47 | 174.11 | 173.3 | 🟢 **260.45** |
|  | blinkHeapGrowth | 31.51 | = | = | 🔴 **-2.17** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 472.41 | 473.75 | 472.57 | 🔴 **209.15** |
|  | blinkHeapGrowth | 30.51 | = | 30.51 | 🔴 **-0.23** |
| records-1k/records/next@ordersPanel | jsHeapGrowth | 134.53 | 132.33 | 128.58 | 🟢 **228.57** |
|  | blinkHeapGrowth | 46.5 | 43.92 | = | 🟢 **68** |
| records-plain/records/next@panelsPaged | jsHeapGrowth | 129.8 | 126.32 | 112.9 | 🟢 **217.17** |
| records-plain/records/sort-1@panels30 | jsHeapGrowth | 154.92 | 149.67 | 154.14 | 🟢 **224.5** |
|  | blinkHeapGrowth | 42.14 | 42.16 | 35.15 | 🔴 **-1.19** |
| records-plain/records/sort-1@panelsPaged | jsHeapGrowth | 117.08 | 113.89 | 115.13 | 🟢 **225.98** |
| records-plain/records/sort-header@orders30 | jsHeapGrowth | 135.95 | 137.16 | 136.87 | 🟢 **268.56** |
| records-plain/records/sort-header@ordersPaged | jsHeapGrowth | 103.75 | 99.26 | 102.6 | 🟢 **222.93** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −15%..−7% | −11% | −11% | −8% | −13% | −13% | 🟢 |
| complexLogic/answer/first | −28% | −30%..−26% | −30% | −27% | −28% | −28% | −28% | 🟢 |
| complexLogic/answer/type | −14% | −19%..−10% | −12% | −14% | −14% | −18% | −16% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−10% | −12% | −13% | −11% | −12% | −13% | 🟢 |
| complexLogic/answer/first | −28% | −30%..−27% | −29% | −29% | −29% | −27% | −28% | 🟢 |
| complexLogic/answer/type | −11% | −14%..−10% | −13% | −12% | −11% | −13% | −13% | 🟢 |
| manyPages/pages/preview | −29% | −35%..−23% | −30% | −29% | −24% | −30% | −33% | 🟢 |
| records-10k/load/paint | −30% | −31%..−28% | −31% | −29% | −31% | −29% | −30% | 🟢 |
| records-10k/records/edit-cell@orders | −11% | −13%..−9% | −11% | −13% | −11% | −11% | −10% | 🟢 |
| records-10k/records/last@orders | −50% | −50%..−49% | −50% | −50% | −50% | −49% | −49% | 🟢 |
| records-10k/records/next@orders | −56% | −57%..−54% | −56% | −56% | −55% | −56% | −54% | 🟢 |
| records-10k/records/sort-header@orders | −52% | −55%..−49% | −52% | −52% | −49% | −53% | −54% | 🟢 |
| records-1k/load/paint | −12% | −13%..−11% | −13% | −11% | −13% | −13% | −12% | 🟢 |
| records-1k/records/next@ordersPanel | −71% | −73%..−68% | −72% | −70% | −70% | −71% | −69% | 🟢 |
| records-plain/records/next@panelsPaged | −71% | −72%..−69% | −71% | −71% | −70% | −71% | −70% | 🟢 |
| records-plain/records/sort-1@panels30 | −73% | −74%..−72% | −72% | −73% | −73% | −73% | −72% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −69% | −70%..−68% | −69% | −69% | −70% | −69% | −68% | 🟢 |
| records-plain/records/sort-header@orders30 | −71% | −77%..−63% | −72% | −66% | −76% | −71% | −70% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −65% | −66%..−63% | −65% | −64% | −64% | −64% | −66% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 19 → 5 (render), recalcStyleCount 20 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 369.6 → 314.54 (heap)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 295.09 → 311.75 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 346.35 → 310.55 (heap), blinkHeapGrowth -1.96 → -2.13 (heap)
- complexLogic/answer/type (1D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 6 → 2 (render), recalcStyleCount 7 → 2 (render), blinkHeapGrowth -2.14 → -2.29 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 14 → 4 (render), recalcStyleCount 15 → 5 (render)
- large/load/paint (30D): recalcStyleCount 4 → 3 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 41.39 → 40.92 (heap), blinkHeapGrowth 2.32 → 2.16 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 41.46 → 40.65 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 53.4 → 40.75 (heap), blinkHeapGrowth 2.51 → 2.31 (heap)
- manyPages/pages/next10 (1D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 139.45 → 140.98 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 139.65 → 139.9 (heap), blinkHeapGrowth 1.99 → 2.05 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 144.46 → 139.15 (heap), blinkHeapGrowth 0.99 → 2.05 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 576.61 → 580.49 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 578.66 → 578.45 (heap), blinkHeapGrowth 6.32 → 6.21 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 547.57 → 577.74 (heap), blinkHeapGrowth 20.96 → 6.26 (heap)
- records-10k/load/paint (1D): expressionRuns 80912 → 60922 (work)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/add-row@orders (1D): expressionRuns 20529 → 20129 (work), jsHeapGrowth 257.5 → 256.49 (heap), blinkHeapGrowth 2.41 → 2.54 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 256.46 → 256.02 (heap), blinkHeapGrowth 2.66 → 2.54 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 245.29 → 256.32 (heap), blinkHeapGrowth 2.59 → 2.54 (heap)
- records-10k/records/edit-cell@orders (1D): expressionRuns 20784 → 20184 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), blinkHeapGrowth 8.09 → 0.67 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 272.35 → 272.51 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 274.29 → 274.34 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 258.45 → 273.53 (heap), blinkHeapGrowth -1.51 → 2.56 (heap)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (1D): expressionRuns 8912 → 6922 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 77 → 1 (render), recalcStyleCount 77 → 1 (render)
- records-plain/records/next@panelsPaged (1D): blinkHeapGrowth 15.15 → 15.24 (heap)
- records-plain/records/next@panelsPaged (7D): blinkHeapGrowth 12.86 → 28.85 (heap)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 91 → 1 (render), recalcStyleCount 91 → 1 (render), blinkHeapGrowth 4.78 → 15.24 (heap)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 154 → 2 (render), recalcStyleCount 154 → 2 (render)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 53 → 2 (render), recalcStyleCount 53 → 2 (render), blinkHeapGrowth 4.95 → 16.85 (heap)
- records-plain/records/sort-header@orders30 (1D): blinkHeapGrowth 27.49 → 26.87 (heap)
- records-plain/records/sort-header@orders30 (7D): blinkHeapGrowth 0.91 → 1.05 (heap)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work), blinkHeapGrowth 1.9 → 27 (heap)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work), blinkHeapGrowth 0.89 → 8.54 (heap)

Δ = today / build − 1.
