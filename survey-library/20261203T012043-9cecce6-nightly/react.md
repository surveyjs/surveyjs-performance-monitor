# survey-library · react · 03.12.2026 01:20 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47010723395

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 661 | 0% | 🟢 **−13%** | 🟢 **−14%** |
| complexLogic/answer/first | 183 | −1% | 🟢 **−30%** | 🟢 **−28%** |
| complexLogic/answer/type | 503 | 0% | 🟢 **−17%** | 🟢 **−14%** |
| complexLogic/load/paint | 1446 | 0% | −5% | −4% |
| expressions/load/paint | 3722 | −1% | −5% | −4% |
| large/load/paint | 547 | +1% | −4% | −9% |
| manyPages/load/paint | 642 | 0% | −1% | 0% |
| manyPages/pages/locale | 57.3 | +1% | +1% | −7% |
| manyPages/pages/next10 | 193 | +2% | 0% | −1% |
| manyPages/pages/preview | 4247 | 0% | 0% | 🟢 **−27%** |
| records-10k/load/paint | 1335 | 0% | +2% | 🟢 **−27%** |
| records-10k/records/add-row@orders | 280 | 0% | −4% | −6% |
| records-10k/records/edit-cell@orders | 507 | 0% | −3% | 🟢 **−9%** |
| records-10k/records/filter-set@orders | 615 | −1% | +3% | −5% |
| records-10k/records/last@orders | 446 | 0% | +2% | 🟢 **−49%** |
| records-10k/records/next@orders | 255 | −1% | +4% | 🟢 **−52%** |
| records-10k/records/sort-header@orders | 260 | −1% | +1% | 🟢 **−52%** |
| records-1k/load/paint | 730 | 0% | −1% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 77.9 | −3% | +4% | 🟢 **−74%** |
| records-plain/records/next@panelsPaged | 77.9 | 0% | 0% | 🟢 **−70%** |
| records-plain/records/sort-1@panels30 | 109 | −1% | −2% | 🟢 **−77%** |
| records-plain/records/sort-1@panelsPaged | 82.9 | −1% | 0% | 🟢 **−69%** |
| records-plain/records/sort-header@orders30 | 89.4 | −1% | −3% | 🟢 **−71%** |
| records-plain/records/sort-header@ordersPaged | 58.2 | +1% | 0% | 🟢 **−65%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/add-row@orders | listenerGrowth | 0 | = | = | 🟢 **1704** |
|  | nodeGrowth | 0 | = | = | 🟢 **10417** |
|  | jsHeapGrowth | 254.85 | 255.28 | 251.16 | 🟢 **23578.89** |
|  | blinkHeapGrowth | 2.41 | 2.41 | 2.54 | 🟢 **5433.7** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 89.4 | 91.39 | 89.2 | 🟢 **139.76** |
| records-10k/records/filter-set@orders | listenerGrowth | 0 | = | = | 🟢 **1200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 270.32 | 269.97 | 272.71 | 🟢 **15705.48** |
|  | blinkHeapGrowth | -1.64 | = | = | 🟢 **3676.79** |
| records-10k/records/last@orders | listenerGrowth | 0 | = | = | 🟢 **1140** |
|  | nodeGrowth | 0 | = | = | 🟢 **6934** |
|  | jsHeapGrowth | 506.29 | 505.78 | 504.79 | 🟢 **15658.25** |
|  | blinkHeapGrowth | 35.96 | = | = | 🟢 **3583.24** |
| records-10k/records/next@orders | listenerGrowth | 0 | = | = | 🟢 **1200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 176.02 | 174.35 | 175.21 | 🟢 **15788.82** |
|  | blinkHeapGrowth | 4.09 | = | -3.75 | 🟢 **3662.48** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **1704** |
|  | nodeGrowth | 0 | = | = | 🟢 **10392** |
|  | jsHeapGrowth | 474.37 | 472.51 | 472.96 | 🟢 **23269.09** |
|  | blinkHeapGrowth | 30.81 | 30.9 | 30.81 | 🟢 **5371.01** |
| records-1k/records/next@ordersPanel | listenerGrowth | 0 | = | = | 🟢 **940** |
|  | nodeGrowth | 0 | = | = | 🟢 **4878** |
|  | jsHeapGrowth | 120.65 | 121.03 | 115.75 | 🟢 **8985.49** |
|  | blinkHeapGrowth | 20.82 | = | 20.83 | 🟢 **2272.98** |
| records-plain/records/next@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **1020** |
|  | nodeGrowth | 0 | = | = | 🟢 **5010** |
|  | jsHeapGrowth | 111.88 | 112.77 | 106.19 | 🟢 **5480.85** |
|  | blinkHeapGrowth | 12.86 | = | = | 🟢 **2155.69** |
| records-plain/records/sort-1@panels30 | listenerGrowth | 0 | = | = | 🟢 **3060** |
|  | nodeGrowth | 0 | = | = | 🟢 **15044** |
|  | jsHeapGrowth | 123.13 | 123.49 | 132.25 | 🟢 **15860.49** |
|  | blinkHeapGrowth | 43.36 | = | = | 🟢 **6444.18** |
| records-plain/records/sort-1@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **1020** |
|  | nodeGrowth | 0 | = | = | 🟢 **5012** |
|  | jsHeapGrowth | 114.66 | 114.06 | 114.28 | 🟢 **5454.27** |
|  | blinkHeapGrowth | 16.85 | = | = | 🟢 **2156.13** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **1740** |
|  | nodeGrowth | 0 | = | = | 🟢 **9984** |
|  | jsHeapGrowth | 134.49 | 135.28 | 132.51 | 🟢 **11102.74** |
|  | blinkHeapGrowth | 26.81 | = | = | 🟢 **4746.78** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **580** |
|  | nodeGrowth | 0 | = | = | 🟢 **3330** |
|  | jsHeapGrowth | 101.43 | 101.53 | 103.31 | 🟢 **3835.06** |
|  | blinkHeapGrowth | -1.92 | = | -3.26 | 🟢 **1581.8** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −13%..−12% | −12% | −12% | −13% | −12% | −13% | 🟢 |
| complexLogic/answer/first | −30% | −32%..−27% | −30% | −28% | −31% | −31% | −29% | 🟢 |
| complexLogic/answer/type | −17% | −21%..−14% | −20% | −18% | −18% | −15% | −17% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −16%..−11% | −13% | −14% | −16% | −13% | −12% | 🟢 |
| complexLogic/answer/first | −28% | −29%..−26% | −28% | −27% | −28% | −27% | −29% | 🟢 |
| complexLogic/answer/type | −14% | −14%..−13% | −14% | −14% | −14% | −13% | −13% | 🟢 |
| manyPages/pages/preview | −27% | −30%..−25% | −27% | −30% | −27% | −27% | −27% | 🟢 |
| records-10k/load/paint | −27% | −28%..−26% | −27% | −28% | −27% | −27% | −27% | 🟢 |
| records-10k/records/edit-cell@orders | −9% | −11%..−8% | −10% | −10% | −9% | −10% | −9% | 🟢 |
| records-10k/records/last@orders | −49% | −51%..−46% | −50% | −49% | −50% | −48% | −47% | 🟢 |
| records-10k/records/next@orders | −52% | −56%..−48% | −55% | −52% | −50% | −52% | −51% | 🟢 |
| records-10k/records/sort-header@orders | −52% | −54%..−50% | −53% | −51% | −53% | −52% | −52% | 🟢 |
| records-1k/load/paint | −10% | −12%..−8% | −11% | −9% | −10% | −11% | −10% | 🟢 |
| records-1k/records/next@ordersPanel | −74% | −75%..−73% | −74% | −75% | −74% | −73% | −74% | 🟢 |
| records-plain/records/next@panelsPaged | −70% | −71%..−69% | −69% | −70% | −70% | −69% | −70% | 🟢 |
| records-plain/records/sort-1@panels30 | −77% | −78%..−76% | −77% | −77% | −77% | −77% | −76% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −69% | −72%..−64% | −71% | −69% | −67% | −67% | −67% | 🟢 |
| records-plain/records/sort-header@orders30 | −71% | −73%..−70% | −72% | −71% | −71% | −70% | −72% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −65% | −67%..−64% | −66% | −65% | −66% | −65% | −64% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 19 → 5 (render), recalcStyleCount 20 → 6 (render)
- complexLogic/answer/first (1D): layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 368.78 → 365.68 (heap), blinkHeapGrowth -32.64 → -33.15 (heap)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 395.97 → 367.03 (heap), blinkHeapGrowth -36.18 → -32.58 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 350.2 → 374.83 (heap), blinkHeapGrowth -30.91 → -31.58 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 278.86 → 278.79 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 316.83 → 280.77 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 6 → 2 (render), recalcStyleCount 7 → 2 (render), jsHeapGrowth 241.65 → 279.39 (heap), blinkHeapGrowth -2.15 → -2.29 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 14 → 4 (render), recalcStyleCount 15 → 5 (render)
- large/load/paint (30D): recalcStyleCount 4 → 3 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 40.77 → 40.9 (heap), blinkHeapGrowth 2.47 → 2.32 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 42.55 → 41.34 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 52.54 → 40.89 (heap), blinkHeapGrowth 2.67 → 2.47 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 113.52 → 114.87 (heap), blinkHeapGrowth 0.11 → 0.14 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 115.16 → 113.39 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 121.67 → 113.68 (heap), blinkHeapGrowth 0.11 → 0.12 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 574.64 → 577.19 (heap), blinkHeapGrowth 6.26 → 6.16 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 578.03 → 576.65 (heap), blinkHeapGrowth 6.11 → 5.84 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 542.53 → 576.1 (heap), blinkHeapGrowth 7.77 → 6.03 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 80912 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 80912 (work)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render)
- records-10k/records/edit-cell@orders (1D): blinkHeapGrowth -25.67 → -25.22 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work), blinkHeapGrowth -30.86 → -30.5 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work), layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), blinkHeapGrowth 4.02 → -30.56 (heap)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 8912 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 8912 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 95 → 1 (render), recalcStyleCount 95 → 1 (render)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 90 → 1 (render), recalcStyleCount 90 → 1 (render)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 154 → 2 (render), recalcStyleCount 154 → 2 (render)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 53 → 2 (render), recalcStyleCount 53 → 2 (render)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
