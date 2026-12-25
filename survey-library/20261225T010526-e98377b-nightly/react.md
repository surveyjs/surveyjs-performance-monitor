# survey-library · react · 25.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51698862174

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 575 | 0% | +1% | 🟢 **−13%** |
| complexLogic/answer/first | 191 | +2% | −1% | 🟢 **−41%** |
| complexLogic/answer/type | 286 | −2% | −1% | 🟢 **−31%** |
| complexLogic/load/paint | 1823 | +1% | 0% | 🟢 **−15%** |
| expressions/load/paint | 5436 | +1% | 0% | −5% |
| large/load/paint | 778 | +2% | +3% | −2% |
| manyPages/load/paint | 666 | +2% | +3% | +3% |
| manyPages/pages/locale | 74.6 | −3% | +1% | −1% |
| manyPages/pages/next10 | 288 | +4% | 0% | +4% |
| manyPages/pages/preview | 4629 | −1% | +1% | −1% |
| records-10k/load/paint | 1218 | 0% | −2% | 🟢 **−14%** |
| records-10k/records/add-row@orders | 417 | −2% | −6% | 🟢 **−20%** |
| records-10k/records/edit-cell@orders | 331 | 0% | −6% | 🟢 **−21%** |
| records-10k/records/filter-set@orders | 427 | 0% | −6% | 🟢 **−12%** |
| records-10k/records/last@orders | 192 | +2% | −9% | 🟢 **−21%** |
| records-10k/records/next@orders | 173 | 0% | −9% | 🟢 **−26%** |
| records-10k/records/sort-header@orders | 273 | 0% | −7% | 🟢 **−23%** |
| records-1k/load/paint | 890 | 0% | −4% | 🟢 **−9%** |
| records-1k/records/next@ordersPanel | 57.6 | −5% | −4% | +4% |
| records-plain/records/next@panelsPaged | 45.5 | −1% | −1% | 0% |
| records-plain/records/sort-1@panels30 | 120 | −1% | +1% | 0% |
| records-plain/records/sort-1@panelsPaged | 84 | −2% | −3% | +1% |
| records-plain/records/sort-header@orders30 | 146 | +1% | 🟢 **−13%** | 🟢 **−13%** |
| records-plain/records/sort-header@ordersPaged | 40 | 0% | −10% | −9% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 504.97 | 505.86 | 513.02 | 🔴 **305.53** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 472.17 | 470.25 | 468.44 | 🔴 **274.84** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −13% | −16%..−9% | −12% | −12% | −15% | −12% | −11% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −13%..−11% | −12% | −12% | −12% | −13% | −12% | 🟢 |
| complexLogic/answer/first | −41% | −44%..−37% | −41% | −42% | −38% | −41% | −42% | 🟢 |
| complexLogic/answer/type | −31% | −34%..−28% | −30% | −29% | −32% | −30% | −33% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−14% | −15% | −14% | −15% | −15% | −15% | 🟢 |
| records-10k/load/paint | −14% | −16%..−11% | −14% | −12% | −14% | −14% | −15% | 🟢 |
| records-10k/records/add-row@orders | −20% | −25%..−16% | −19% | −21% | −22% | −22% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −23%..−19% | −21% | −20% | −22% | −22% | −22% | 🟢 |
| records-10k/records/filter-set@orders | −12% | −14%..−10% | −14% | −12% | −11% | −13% | −12% | 🟢 |
| records-10k/records/last@orders | −21% | −25%..−17% | −23% | −21% | −22% | −18% | −23% | 🟢 |
| records-10k/records/next@orders | −26% | −33%..−20% | −22% | −29% | −25% | −28% | −30% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −26%..−19% | −24% | −21% | −23% | −22% | −25% | 🟢 |
| records-1k/load/paint | −9% | −10%..−8% | −9% | −9% | −10% | −10% | −10% | 🟢 |
| records-plain/records/sort-header@orders30 | −13% | −18%..−6% | −14% | −8% | −14% | −15% | −12% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): layoutCount 0 → 1 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 339.79 → 362.32 (heap), blinkHeapGrowth -8.69 → -8.46 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 334.24 → 362.24 (heap), blinkHeapGrowth -11.68 → -8.46 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 406.92 → 363.43 (heap), blinkHeapGrowth -2.31 → -8.73 (heap)
- complexLogic/answer/type (1D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 300.44 → 318.32 (heap), blinkHeapGrowth -13.27 → -12.94 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 283.78 → 316.57 (heap), blinkHeapGrowth -16.63 → -13.43 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 1 → 2 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 314.33 → 319.71 (heap), blinkHeapGrowth -23.94 → -13.44 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 41.98 → 40.26 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 42.13 → 41.02 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 42.43 → 40.77 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 145.48 → 143.64 (heap), blinkHeapGrowth 2.04 → 2.28 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 140.48 → 144.8 (heap), blinkHeapGrowth 1.99 → 2.23 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 142.78 → 145.22 (heap), blinkHeapGrowth 2.02 → 1.99 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 581.81 → 580.57 (heap), blinkHeapGrowth 5.67 → 5.58 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 574.38 → 579.62 (heap), blinkHeapGrowth 5.97 → 6.06 (heap)
- manyPages/pages/preview (30D): jsHeapGrowth 579.29 → 575.58 (heap), blinkHeapGrowth 5.93 → 5.75 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 264.72 → 264.27 (heap), blinkHeapGrowth 3.55 → 3.44 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 257.48 → 264.28 (heap), blinkHeapGrowth 3.59 → 3.43 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 256.17 → 265.11 (heap), blinkHeapGrowth 3.58 → 3.43 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 95.03 → 93.82 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 89.09 → 91.54 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 89.57 → 94.08 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 257.07 → 256.62 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 270 → 255.48 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 274.36 → 255.31 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 36.12 → 35.76 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 8.11 → 35.76 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 173.78 → 175.39 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 176.27 → 172.78 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 168.75 → 173.25 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 26.7 → 26.81 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 26.84 → 28.21 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 26.72 → 26.78 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 106.64 → 107.07 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 108.7 → 106.28 (heap), blinkHeapGrowth 17.5 → 17.51 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 103.93 → 106.59 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 114.93 → 115.01 (heap), blinkHeapGrowth 13.87 → 13.88 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 114.57 → 112.68 (heap), blinkHeapGrowth 13.88 → 13.87 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 108.62 → 115.17 (heap), blinkHeapGrowth 13.87 → 13.88 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 128.39 → 126.92 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 130.37 → 127.04 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 131.66 → 126.82 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 116.78 → 121.91 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 120.19 → 117.92 (heap), blinkHeapGrowth 16.86 → 16.85 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 111.5 → 120.78 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 152.61 → 155.97 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 185 → 160.78 (heap), blinkHeapGrowth 36.61 → 32.53 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 167.78 → 161.66 (heap), blinkHeapGrowth 36.61 → 32.53 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 109.14 → 105.36 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.05 → 105.49 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 102.41 → 109.34 (heap)

Δ = today / build − 1.
