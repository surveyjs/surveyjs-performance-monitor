# survey-library · react · 01.12.2026 01:20 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46552525451

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 368 | 🟢 **−12%** | 🟢 **−14%** | 🟢 **−14%** |
| complexLogic/answer/first | 388 | 0% | −3% | −2% |
| complexLogic/answer/type | 408 | −4% | −7% | −1% |
| complexLogic/load/paint | 1560 | 0% | −1% | +2% |
| expressions/load/paint | 5311 | 0% | −5% | −5% |
| large/load/paint | 531 | +1% | −4% | −8% |
| manyPages/load/paint | 458 | +1% | −2% | −1% |
| manyPages/pages/locale | 57.6 | +1% | 0% | −7% |
| manyPages/pages/next10 | 285 | −1% | −2% | +3% |
| manyPages/pages/preview | 4293 | +1% | −4% | 🟢 **−30%** |
| records-10k/load/paint | 1318 | 0% | +2% | 🟢 **−20%** |
| records-10k/records/add-row@orders | 306 | 0% | +3% | +1% |
| records-10k/records/edit-cell@orders | 549 | 0% | +2% | −4% |
| records-10k/records/filter-set@orders | 499 | 0% | +1% | −6% |
| records-10k/records/last@orders | 441 | +1% | +3% | 🟢 **−49%** |
| records-10k/records/next@orders | 333 | +1% | +3% | 🟢 **−51%** |
| records-10k/records/sort-header@orders | 264 | 0% | +2% | 🟢 **−50%** |
| records-1k/load/paint | 704 | 0% | 0% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 73.7 | −2% | +4% | 🟢 **−74%** |
| records-plain/records/next@panelsPaged | 47 | 0% | +1% | 🟢 **−74%** |
| records-plain/records/sort-1@panels30 | 103 | +1% | −2% | 🟢 **−77%** |
| records-plain/records/sort-1@panelsPaged | 67.6 | −2% | +1% | 🟢 **−67%** |
| records-plain/records/sort-header@orders30 | 104 | −1% | 0% | 🟢 **−72%** |
| records-plain/records/sort-header@ordersPaged | 47.4 | 0% | 0% | 🟢 **−68%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/first | jsHeapGrowth | 302.85 | 294.04 | 🟢 **406.39** | 328.7 |
| complexLogic/answer/type | jsHeapGrowth | 380.16 | 373.08 | 311.71 | 🔴 **241.8** |
| records-10k/records/add-row@orders | listenerGrowth | 0 | = | = | 🟢 **1704** |
|  | nodeGrowth | 0 | = | = | 🟢 **10417** |
|  | jsHeapGrowth | 252.98 | 256.26 | 249.4 | 🟢 **23371.18** |
|  | blinkHeapGrowth | 2.64 | 2.6 | 2.66 | 🟢 **5436.62** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 93.77 | 87.42 | 85.73 | 🟢 **142.35** |
| records-10k/records/filter-set@orders | listenerGrowth | 0 | = | = | 🟢 **1200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 277.29 | 274.42 | 272.62 | 🟢 **15565.68** |
|  | blinkHeapGrowth | -1.66 | = | -1.65 | 🟢 **3676.78** |
| records-10k/records/last@orders | listenerGrowth | 0 | = | = | 🟢 **1140** |
|  | nodeGrowth | 0 | = | = | 🟢 **6934** |
|  | jsHeapGrowth | 504.09 | 503.1 | 🔴 **303.94** | 🟢 **15513.89** |
|  | blinkHeapGrowth | 35.96 | = | = | 🟢 **3583.23** |
| records-10k/records/next@orders | listenerGrowth | 0 | = | = | 🟢 **1200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 176.29 | 177.18 | 168.64 | 🟢 **15641.68** |
|  | blinkHeapGrowth | 31.51 | = | = | 🟢 **3662.47** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **1704** |
|  | nodeGrowth | 0 | = | = | 🟢 **10392** |
|  | jsHeapGrowth | 476.29 | 473.08 | 🔴 **273.42** | 🟢 **23083.72** |
|  | blinkHeapGrowth | 31.3 | 30.81 | 30.9 | 🟢 **5370.63** |
| records-1k/records/next@ordersPanel | listenerGrowth | 0 | = | = | 🟢 **940** |
|  | nodeGrowth | 0 | = | = | 🟢 **4878** |
|  | jsHeapGrowth | 116.61 | 116.19 | 116.48 | 🟢 **8927.04** |
|  | blinkHeapGrowth | 20.82 | = | = | 🟢 **2272.8** |
| records-plain/records/next@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **1020** |
|  | nodeGrowth | 0 | = | = | 🟢 **5010** |
|  | jsHeapGrowth | 111.06 | 110.85 | 107.55 | 🟢 **5417.63** |
|  | blinkHeapGrowth | 13.87 | = | = | 🟢 **2153.37** |
| records-plain/records/sort-1@panels30 | listenerGrowth | 0 | = | = | 🟢 **3060** |
|  | nodeGrowth | 0 | = | = | 🟢 **15044** |
|  | jsHeapGrowth | 127.19 | 126.82 | 127.63 | 🟢 **15686.14** |
|  | blinkHeapGrowth | 43.36 | = | = | 🟢 **6443.85** |
| records-plain/records/sort-1@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **1020** |
|  | nodeGrowth | 0 | = | = | 🟢 **5012** |
|  | jsHeapGrowth | 115.07 | 114.6 | 108.5 | 🟢 **5397.86** |
|  | blinkHeapGrowth | 16.85 | = | = | 🟢 **2155.96** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **1740** |
|  | nodeGrowth | 0 | = | = | 🟢 **9984** |
|  | jsHeapGrowth | 135.65 | 135.07 | 132.26 | 🟢 **10943.32** |
|  | blinkHeapGrowth | 1.03 | 1.08 | 0.91 | 🟢 **4748.48** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **580** |
|  | nodeGrowth | 0 | = | = | 🟢 **3330** |
|  | jsHeapGrowth | 101.6 | 103.73 | 100.49 | 🟢 **3751.6** |
|  | blinkHeapGrowth | 9.39 | = | = | 🟢 **1582.48** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−11% | −13% | −13% | −12% | −14% | −12% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −17%..−11% | −15% | −13% | −13% | −12% | −15% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −20%..−8% | −12% | −11% | −16% | −12% | −18% | 🟢 |
| manyPages/pages/preview | −30% | −45%..−17% | −28% | −43% | −29% | −29% | −31% | 🟢 |
| records-10k/load/paint | −20% | −22%..−20% | −20% | −21% | −21% | −21% | −20% | 🟢 |
| records-10k/records/last@orders | −49% | −49%..−47% | −49% | −48% | −48% | −49% | −48% | 🟢 |
| records-10k/records/next@orders | −51% | −52%..−50% | −51% | −51% | −50% | −52% | −50% | 🟢 |
| records-10k/records/sort-header@orders | −50% | −52%..−48% | −50% | −48% | −51% | −50% | −51% | 🟢 |
| records-1k/load/paint | −10% | −11%..−8% | −10% | −9% | −10% | −10% | −9% | 🟢 |
| records-1k/records/next@ordersPanel | −74% | −77%..−71% | −76% | −75% | −75% | −74% | −72% | 🟢 |
| records-plain/records/next@panelsPaged | −74% | −75%..−72% | −73% | −74% | −74% | −74% | −73% | 🟢 |
| records-plain/records/sort-1@panels30 | −77% | −79%..−75% | −76% | −76% | −77% | −78% | −78% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −67% | −70%..−63% | −66% | −67% | −66% | −69% | −65% | 🟢 |
| records-plain/records/sort-header@orders30 | −72% | −73%..−71% | −73% | −72% | −72% | −72% | −73% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −68% | −69%..−66% | −68% | −67% | −68% | −68% | −67% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): layoutCount 19 → 5 (render), recalcStyleCount 20 → 6 (render)
- complexLogic/answer/first (1D): blinkHeapGrowth -2.13 → -2.19 (heap)
- complexLogic/answer/first (7D): blinkHeapGrowth -2.13 → -2.19 (heap)
- complexLogic/answer/first (30D): layoutCount 1 → 0 (render), recalcStyleCount 3 → 1 (render), blinkHeapGrowth -1.97 → -2.19 (heap)
- complexLogic/answer/type (1D): blinkHeapGrowth -2.35 → -22.07 (heap)
- complexLogic/answer/type (7D): layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render), blinkHeapGrowth -2.35 → -22.07 (heap)
- complexLogic/answer/type (30D): layoutCount 5 → 2 (render), recalcStyleCount 6 → 2 (render), blinkHeapGrowth -16.64 → -23.91 (heap)
- expressions/load/paint (30D): layoutCount 14 → 4 (render), recalcStyleCount 15 → 5 (render)
- large/load/paint (30D): recalcStyleCount 4 → 3 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 41.55 → 41.15 (heap), blinkHeapGrowth 2.32 → 2.47 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 42.69 → 40.9 (heap), blinkHeapGrowth 2.32 → 2.47 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 52.84 → 40.9 (heap), blinkHeapGrowth 2.67 → 2.32 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 141.29 → 140.66 (heap), blinkHeapGrowth 2 → 1.99 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 142.78 → 140.72 (heap), blinkHeapGrowth -33.97 → 2.05 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 145.3 → 139.69 (heap), blinkHeapGrowth 1.96 → -20.13 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 573.69 → 574.72 (heap), blinkHeapGrowth 6.1 → 6.31 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 581.71 → 576.03 (heap), blinkHeapGrowth 5.77 → 5.78 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 544.67 → 576.98 (heap), blinkHeapGrowth 7.82 → 6.22 (heap)
- records-10k/load/paint (30D): conditionRuns 40125 → 40080 (work), expressionRuns 81030 → 80940 (work)
- records-10k/records/add-row@orders (30D): layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render)
- records-10k/records/edit-cell@orders (7D): blinkHeapGrowth -30.94 → -32.57 (heap)
- records-10k/records/edit-cell@orders (30D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), blinkHeapGrowth 4.02 → 0.67 (heap)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 4080 (work), expressionRuns 9030 → 8940 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 90 → 1 (render), recalcStyleCount 90 → 1 (render)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 91 → 1 (render), recalcStyleCount 91 → 1 (render)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 154 → 2 (render), recalcStyleCount 154 → 2 (render)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 53 → 2 (render), recalcStyleCount 53 → 2 (render)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
