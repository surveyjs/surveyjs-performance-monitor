# survey-library · react · 05.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47459073022

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 672 | 0% | 🟢 **−13%** | 🟢 **−13%** |
| complexLogic/answer/first | 179 | −1% | 🟢 **−29%** | 🟢 **−26%** |
| complexLogic/answer/type | 528 | +1% | 🟢 **−13%** | 🟢 **−10%** |
| complexLogic/load/paint | 1770 | −1% | −6% | −7% |
| expressions/load/paint | 3673 | 0% | 0% | −5% |
| large/load/paint | 1035 | −1% | +2% | −9% |
| manyPages/load/paint | 473 | +1% | +1% | −1% |
| manyPages/pages/locale | 52.7 | +1% | 0% | −7% |
| manyPages/pages/next10 | 215 | +2% | +1% | −2% |
| manyPages/pages/preview | 6714 | 0% | 0% | 🟢 **−29%** |
| records-10k/load/paint | 1205 | 0% | −7% | 🟢 **−33%** |
| records-10k/records/add-row@orders | 503 | +1% | −6% | −2% |
| records-10k/records/edit-cell@orders | 307 | +2% | −4% | 🟢 **−10%** |
| records-10k/records/filter-set@orders | 796 | 0% | +1% | −5% |
| records-10k/records/last@orders | 241 | +1% | −1% | 🟢 **−53%** |
| records-10k/records/next@orders | 241 | +3% | −1% | 🟢 **−55%** |
| records-10k/records/sort-header@orders | 257 | −1% | −4% | 🟢 **−51%** |
| records-1k/load/paint | 764 | +1% | −2% | 🟢 **−13%** |
| records-1k/records/next@ordersPanel | 50.4 | −4% | +2% | 🟢 **−76%** |
| records-plain/records/next@panelsPaged | 79.6 | +2% | 0% | 🟢 **−70%** |
| records-plain/records/sort-1@panels30 | 114 | 0% | +3% | 🟢 **−75%** |
| records-plain/records/sort-1@panelsPaged | 47.9 | 0% | −1% | 🟢 **−70%** |
| records-plain/records/sort-header@orders30 | 97.2 | +1% | −1% | 🟢 **−73%** |
| records-plain/records/sort-header@ordersPaged | 48.1 | −4% | −4% | 🟢 **−66%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 256.67 | 256.53 | 🟢 **379.11** | 245.33 |
| manyPages/pages/preview | blinkHeapGrowth | 6.26 | 6.32 | 6.26 | 🟢 **79.89** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 89.4 | 90.13 | 91.14 | 🟢 **142.42** |
| records-10k/records/last@orders | jsHeapGrowth | 516 | 515.13 | 508.31 | 🔴 **266.68** |
|  | blinkHeapGrowth | 39.91 | = | = | 🔴 **-1.57** |
| records-10k/records/next@orders | jsHeapGrowth | 181.15 | 181.83 | 174.56 | 🟢 **261.04** |
|  | blinkHeapGrowth | 31.51 | = | = | 🔴 **-2.17** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 471.89 | 472.68 | 473.73 | 🔴 **213.25** |
|  | blinkHeapGrowth | 31.21 | 30.9 | 30.85 | 🔴 **-0.6** |
| records-1k/records/next@ordersPanel | jsHeapGrowth | 110.11 | 109.36 | 102.99 | 🟢 **226.3** |
| records-plain/records/next@panelsPaged | jsHeapGrowth | 125.45 | 115.74 | 113.27 | 🟢 **216.88** |
| records-plain/records/sort-1@panels30 | jsHeapGrowth | 127.28 | 128.34 | 127.31 | 🟢 **225.29** |
|  | blinkHeapGrowth | 43.36 | = | = | 🔴 **-4.51** |
| records-plain/records/sort-1@panelsPaged | jsHeapGrowth | 116.1 | 116.9 | 116.32 | 🟢 **229.05** |
| records-plain/records/sort-header@orders30 | jsHeapGrowth | 138.71 | 134.24 | 134.89 | 🟢 **269.61** |
| records-plain/records/sort-header@ordersPaged | jsHeapGrowth | 103.67 | 103.19 | 103.14 | 🟢 **195.26** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −14%..−11% | −12% | −13% | −13% | −14% | −12% | 🟢 |
| complexLogic/answer/first | −29% | −32%..−26% | −27% | −30% | −29% | −31% | −29% | 🟢 |
| complexLogic/answer/type | −13% | −18%..−6% | −10% | −8% | −13% | −14% | −16% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −14%..−12% | −12% | −13% | −13% | −12% | −13% | 🟢 |
| complexLogic/answer/first | −26% | −32%..−21% | −29% | −27% | −28% | −27% | −22% | 🟢 |
| complexLogic/answer/type | −10% | −19%..−6% | −17% | −8% | −13% | −13% | −11% | 🟢 |
| manyPages/pages/preview | −29% | −29%..−28% | −29% | −29% | −29% | −28% | −28% | 🟢 |
| records-10k/load/paint | −33% | −34%..−31% | −33% | −33% | −33% | −32% | −33% | 🟢 |
| records-10k/records/edit-cell@orders | −10% | −15%..−7% | −13% | −9% | −10% | −13% | −12% | 🟢 |
| records-10k/records/last@orders | −53% | −54%..−51% | −52% | −53% | −53% | −53% | −53% | 🟢 |
| records-10k/records/next@orders | −55% | −56%..−53% | −56% | −54% | −54% | −55% | −55% | 🟢 |
| records-10k/records/sort-header@orders | −51% | −52%..−50% | −50% | −51% | −51% | −51% | −52% | 🟢 |
| records-1k/load/paint | −13% | −18%..−9% | −13% | −11% | −16% | −12% | −15% | 🟢 |
| records-1k/records/next@ordersPanel | −76% | −77%..−74% | −76% | −76% | −75% | −74% | −75% | 🟢 |
| records-plain/records/next@panelsPaged | −70% | −72%..−67% | −70% | −69% | −71% | −69% | −69% | 🟢 |
| records-plain/records/sort-1@panels30 | −75% | −76%..−75% | −75% | −75% | −75% | −76% | −76% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −70% | −71%..−70% | −71% | −70% | −70% | −70% | −71% | 🟢 |
| records-plain/records/sort-header@orders30 | −73% | −75%..−71% | −74% | −73% | −72% | −73% | −72% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −66% | −68%..−65% | −66% | −66% | −68% | −66% | −66% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 19 → 5 (render), recalcStyleCount 20 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 313.57 → 313.56 (heap), blinkHeapGrowth -32.25 → -31.55 (heap)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 289.3 → 314.03 (heap), blinkHeapGrowth -36.15 → -32.64 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 3 → 2 (render), jsHeapGrowth 347.39 → 313.72 (heap), blinkHeapGrowth -30.08 → -31.59 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 6 → 2 (render), recalcStyleCount 7 → 2 (render), blinkHeapGrowth -2.21 → -2.29 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 14 → 4 (render), recalcStyleCount 15 → 5 (render)
- large/load/paint (30D): recalcStyleCount 4 → 3 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 40.98 → 40.88 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 41.04 → 40.96 (heap), blinkHeapGrowth 2.46 → 2.31 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 53.94 → 40.84 (heap), blinkHeapGrowth 2.62 → 2.42 (heap)
- manyPages/pages/next10 (1D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 127.56 → 126.54 (heap), blinkHeapGrowth -0.02 → -0.06 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 128.74 → 126.36 (heap), blinkHeapGrowth -0.05 → -0.06 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 132.43 → 127.51 (heap), blinkHeapGrowth 0.11 → -0.06 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 577.6 → 578.27 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 570.16 → 578.83 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 567.15 → 576.93 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 259.99 → 257.88 (heap), blinkHeapGrowth 3.58 → 3.82 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 257.07 → 261.27 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 242.02 → 259.94 (heap), blinkHeapGrowth 6.91 → 3.82 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), blinkHeapGrowth 8.09 → 0.67 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 271.37 → 271.26 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 274.46 → 270.82 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 256.78 → 271.64 (heap), blinkHeapGrowth -1.51 → -1.65 (heap)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 86 → 1 (render), recalcStyleCount 86 → 1 (render), blinkHeapGrowth 2.69 → 18.44 (heap)
- records-plain/records/next@panelsPaged (1D): blinkHeapGrowth 12.85 → 15.24 (heap)
- records-plain/records/next@panelsPaged (7D): blinkHeapGrowth 12.86 → 12.85 (heap)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 99 → 1 (render), recalcStyleCount 99 → 1 (render), blinkHeapGrowth 4.76 → 15.25 (heap)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 154 → 2 (render), recalcStyleCount 154 → 2 (render)
- records-plain/records/sort-1@panelsPaged (1D): blinkHeapGrowth 17.36 → 17.58 (heap)
- records-plain/records/sort-1@panelsPaged (7D): blinkHeapGrowth 8.94 → 6.85 (heap)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 54 → 2 (render), recalcStyleCount 54 → 2 (render), blinkHeapGrowth 4.46 → 8.97 (heap)
- records-plain/records/sort-header@orders30 (1D): blinkHeapGrowth 26.81 → 1.05 (heap)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work), blinkHeapGrowth 1.45 → 1.05 (heap)
- records-plain/records/sort-header@ordersPaged (7D): blinkHeapGrowth -1.92 → 9.39 (heap)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work), blinkHeapGrowth 0.82 → 9.39 (heap)

Δ = today / build − 1.
