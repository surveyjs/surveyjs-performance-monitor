# survey-library · react · 02.12.2026 01:18 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46786070855

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 351 | +1% | 🟢 **−12%** | 🟢 **−13%** |
| complexLogic/answer/first | 185 | 🟢 **−26%** | 🟢 **−28%** | 🟢 **−25%** |
| complexLogic/answer/type | 372 | 🟢 **−11%** | 🟢 **−16%** | 🟢 **−13%** |
| complexLogic/load/paint | 2566 | −4% | −4% | −2% |
| expressions/load/paint | 4444 | +1% | −3% | −3% |
| large/load/paint | 597 | +1% | −4% | −5% |
| manyPages/load/paint | 858 | +2% | 0% | 0% |
| manyPages/pages/locale | 94.2 | −3% | +1% | −7% |
| manyPages/pages/next10 | 298 | −1% | 0% | +5% |
| manyPages/pages/preview | 4625 | 0% | 0% | 🟢 **−28%** |
| records-10k/load/paint | 1895 | +1% | +3% | 🟢 **−19%** |
| records-10k/records/add-row@orders | 286 | −6% | −3% | −5% |
| records-10k/records/edit-cell@orders | 285 | −6% | −4% | 🟢 **−12%** |
| records-10k/records/filter-set@orders | 499 | 0% | +2% | −6% |
| records-10k/records/last@orders | 260 | −1% | +1% | 🟢 **−48%** |
| records-10k/records/next@orders | 246 | −1% | +2% | 🟢 **−55%** |
| records-10k/records/sort-header@orders | 354 | −1% | +2% | 🟢 **−48%** |
| records-1k/load/paint | 729 | 0% | −1% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 50.3 | +1% | 0% | 🟢 **−76%** |
| records-plain/records/next@panelsPaged | 42.8 | −2% | +3% | 🟢 **−71%** |
| records-plain/records/sort-1@panels30 | 113 | +1% | +1% | 🟢 **−76%** |
| records-plain/records/sort-1@panelsPaged | 87.1 | −1% | −1% | 🟢 **−67%** |
| records-plain/records/sort-header@orders30 | 96.7 | 0% | −1% | 🟢 **−73%** |
| records-plain/records/sort-header@ordersPaged | 45.2 | −3% | 0% | 🟢 **−68%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 278.2 | 🟢 **377.02** | 311.22 | 244.94 |
|  | blinkHeapGrowth | -23.91 | -2.35 | 🟢 **-2.35** | -15.97 |
| records-10k/records/add-row@orders | listenerGrowth | 0 | = | = | 🟢 **1704** |
|  | nodeGrowth | 0 | = | = | 🟢 **10417** |
|  | jsHeapGrowth | 255.14 | 252.07 | 252.9 | 🟢 **23368.14** |
|  | blinkHeapGrowth | 3.03 | 2.29 | 2.66 | 🟢 **5445** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 89.69 | 93.95 | 86.86 | 🟢 **138.04** |
| records-10k/records/filter-set@orders | listenerGrowth | 0 | = | = | 🟢 **1200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 271.63 | 277.07 | 275.56 | 🟢 **15568.69** |
|  | blinkHeapGrowth | -1.66 | = | = | 🟢 **3676.78** |
| records-10k/records/last@orders | listenerGrowth | 0 | = | = | 🟢 **1140** |
|  | nodeGrowth | 0 | = | = | 🟢 **6934** |
|  | jsHeapGrowth | 506.77 | 505.07 | 🔴 **305.65** | 🟢 **15518.69** |
|  | blinkHeapGrowth | 9.52 | 9.53 | 39.91 | 🟢 **3583.23** |
| records-10k/records/next@orders | listenerGrowth | 0 | = | = | 🟢 **1200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 175.15 | 176.19 | 167.76 | 🟢 **15647.63** |
|  | blinkHeapGrowth | 31.51 | = | = | 🟢 **3662.47** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **1704** |
|  | nodeGrowth | 0 | = | = | 🟢 **10392** |
|  | jsHeapGrowth | 472.97 | 476.17 | 🔴 **274.01** | 🟢 **23059.68** |
|  | blinkHeapGrowth | 26.58 | 26.75 | 26.49 | 🟢 **5371.37** |
| records-1k/records/next@ordersPanel | listenerGrowth | 0 | = | = | 🟢 **940** |
|  | nodeGrowth | 0 | = | = | 🟢 **4878** |
|  | jsHeapGrowth | 106.71 | 104.12 | 103.5 | 🟢 **8927.93** |
|  | blinkHeapGrowth | 18.44 | = | = | 🟢 **2272.79** |
| records-plain/records/next@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **1020** |
|  | nodeGrowth | 0 | = | = | 🟢 **5010** |
|  | jsHeapGrowth | 111.36 | 111.85 | 108.67 | 🟢 **5412.95** |
|  | blinkHeapGrowth | 3.19 | 3.18 | = | 🟢 **2152.78** |
| records-plain/records/sort-1@panels30 | listenerGrowth | 0 | = | = | 🟢 **3060** |
|  | nodeGrowth | 0 | = | = | 🟢 **15044** |
|  | jsHeapGrowth | 123.9 | 127.1 | 131.55 | 🟢 **15686.59** |
|  | blinkHeapGrowth | 43.36 | = | = | 🟢 **6443.85** |
| records-plain/records/sort-1@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **1020** |
|  | nodeGrowth | 0 | = | = | 🟢 **5012** |
|  | jsHeapGrowth | 130.35 | 131.23 | 125.92 | 🟢 **5397.11** |
|  | blinkHeapGrowth | 19.89 | 19.88 | 19.89 | 🟢 **2155.96** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **1740** |
|  | nodeGrowth | 0 | = | = | 🟢 **9984** |
|  | jsHeapGrowth | 134.63 | 135.85 | 131.33 | 🟢 **10947.72** |
|  | blinkHeapGrowth | 1.05 | 0.95 | 1.02 | 🟢 **4748.48** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **580** |
|  | nodeGrowth | 0 | = | = | 🟢 **3330** |
|  | jsHeapGrowth | 101.79 | 102.23 | 102.58 | 🟢 **3751.9** |
|  | blinkHeapGrowth | 9.39 | = | = | 🟢 **1582.43** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −26% | −28%..−24% | −25% | −26% | −27% | −25% | −25% | 🟢 |
| complexLogic/answer/type | −11% | −14%..−7% | −9% | −13% | −10% | −10% | −12% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−11% | −13% | −12% | −12% | −13% | −12% | 🟢 |
| complexLogic/answer/first | −28% | −31%..−25% | −28% | −27% | −28% | −30% | −29% | 🟢 |
| complexLogic/answer/type | −16% | −18%..−14% | −18% | −17% | −15% | −16% | −17% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −14%..−12% | −13% | −13% | −13% | −12% | −13% | 🟢 |
| complexLogic/answer/first | −25% | −29%..−22% | −26% | −27% | −24% | −27% | −24% | 🟢 |
| complexLogic/answer/type | −13% | −14%..−12% | −13% | −13% | −13% | −12% | −12% | 🟢 |
| manyPages/pages/preview | −28% | −29%..−27% | −29% | −28% | −28% | −29% | −28% | 🟢 |
| records-10k/load/paint | −19% | −21%..−18% | −19% | −20% | −20% | −19% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −12% | −14%..−8% | −13% | −9% | −10% | −12% | −11% | 🟢 |
| records-10k/records/last@orders | −48% | −52%..−44% | −47% | −45% | −48% | −51% | −50% | 🟢 |
| records-10k/records/next@orders | −55% | −57%..−55% | −56% | −55% | −56% | −55% | −56% | 🟢 |
| records-10k/records/sort-header@orders | −48% | −49%..−46% | −48% | −47% | −48% | −48% | −46% | 🟢 |
| records-1k/load/paint | −10% | −12%..−9% | −10% | −10% | −12% | −11% | −10% | 🟢 |
| records-1k/records/next@ordersPanel | −76% | −79%..−73% | −74% | −78% | −75% | −77% | −76% | 🟢 |
| records-plain/records/next@panelsPaged | −71% | −73%..−68% | −71% | −69% | −70% | −72% | −72% | 🟢 |
| records-plain/records/sort-1@panels30 | −76% | −76%..−74% | −76% | −76% | −75% | −76% | −75% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −67% | −68%..−65% | −67% | −66% | −67% | −68% | −66% | 🟢 |
| records-plain/records/sort-header@orders30 | −73% | −74%..−72% | −73% | −74% | −73% | −74% | −73% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −68% | −70%..−66% | −68% | −68% | −68% | −69% | −67% | 🟢 |

## Counters (information)
- calculations/load/paint (1D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 19 → 5 (render), recalcStyleCount 20 → 6 (render)
- complexLogic/answer/first (1D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 301.56 → 364.72 (heap), blinkHeapGrowth -36.15 → -32.84 (heap)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 408.47 → 366.63 (heap), blinkHeapGrowth -35.11 → -32.87 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 3 → 2 (render), jsHeapGrowth 329.68 → 368.56 (heap), blinkHeapGrowth -30.3 → -31.58 (heap)
- complexLogic/answer/type (1D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 5 → 2 (render), recalcStyleCount 6 → 2 (render)
- complexLogic/load/paint (1D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (1D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 14 → 4 (render), recalcStyleCount 15 → 5 (render)
- large/load/paint (30D): recalcStyleCount 4 → 3 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 41.61 → 41.54 (heap), blinkHeapGrowth 2.54 → 2.5 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 42.34 → 41.61 (heap), blinkHeapGrowth 2.46 → 2.5 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 52.64 → 41.63 (heap), blinkHeapGrowth 2.66 → 2.5 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 139.81 → 139.25 (heap), blinkHeapGrowth -26.79 → -27.9 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 143.64 → 139.68 (heap), blinkHeapGrowth -28.27 → -33.36 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 143.83 → 139.3 (heap), blinkHeapGrowth 1.95 → -31.94 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 572.7 → 575.91 (heap), blinkHeapGrowth 5.75 → 5.84 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 581.16 → 575.19 (heap), blinkHeapGrowth 5.66 → 5.47 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 543.19 → 571.97 (heap), blinkHeapGrowth 6.64 → 5.74 (heap)
- records-10k/load/paint (1D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 80912 (work)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 80912 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 80912 (work)
- records-10k/records/add-row@orders (1D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render)
- records-10k/records/edit-cell@orders (1D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work), layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), blinkHeapGrowth 8.09 → 0.67 (heap)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (1D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 8912 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 8912 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 8912 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 89 → 1 (render), recalcStyleCount 89 → 1 (render)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 91 → 1 (render), recalcStyleCount 91 → 1 (render)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 154 → 2 (render), recalcStyleCount 154 → 2 (render)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 53 → 2 (render), recalcStyleCount 53 → 2 (render)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
