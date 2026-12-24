# survey-library · react · 24.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51479083311

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 337 | −1% | 0% | 🟢 **−13%** |
| complexLogic/answer/first | 141 | −1% | 🟢 **−51%** | 🟢 **−41%** |
| complexLogic/answer/type | 428 | 0% | −1% | 🟢 **−29%** |
| complexLogic/load/paint | 1838 | 0% | +1% | 🟢 **−15%** |
| expressions/load/paint | 5701 | −1% | −1% | −6% |
| large/load/paint | 526 | +1% | 0% | −3% |
| manyPages/load/paint | 500 | +1% | 0% | +1% |
| manyPages/pages/locale | 79.9 | −1% | +3% | +2% |
| manyPages/pages/next10 | 325 | +3% | +2% | 0% |
| manyPages/pages/preview | 4583 | 0% | +1% | +1% |
| records-10k/load/paint | 1055 | 0% | −1% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 327 | +1% | −4% | 🟢 **−19%** |
| records-10k/records/edit-cell@orders | 256 | 0% | −4% | 🟢 **−21%** |
| records-10k/records/filter-set@orders | 522 | −1% | −9% | 🟢 **−13%** |
| records-10k/records/last@orders | 182 | +1% | −7% | 🟢 **−24%** |
| records-10k/records/next@orders | 331 | 0% | −7% | 🟢 **−24%** |
| records-10k/records/sort-header@orders | 190 | +1% | −6% | 🟢 **−23%** |
| records-1k/load/paint | 663 | 0% | −4% | −8% |
| records-1k/records/next@ordersPanel | 49.5 | −1% | −5% | −7% |
| records-plain/records/next@panelsPaged | 58.6 | −3% | −3% | +1% |
| records-plain/records/sort-1@panels30 | 106 | −1% | +2% | −2% |
| records-plain/records/sort-1@panelsPaged | 93.3 | −1% | +1% | +5% |
| records-plain/records/sort-header@orders30 | 83.1 | −1% | 🟢 **−14%** | 🟢 **−13%** |
| records-plain/records/sort-header@ordersPaged | 40.4 | −1% | −8% | −9% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/first | blinkHeapGrowth | -0.38 | -24.8 | -29.11 | 🔴 **-37.36** |
| records-10k/records/last@orders | jsHeapGrowth | 507.64 | 505.32 | 509.34 | 🔴 **305.53** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 472.33 | 472.92 | 470.4 | 🔴 **272.37** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −51% | −53%..−49% | −49% | −50% | −50% | −52% | −51% | 🟢 |
| records-plain/records/sort-header@orders30 | −14% | −19%..−10% | −13% | −15% | −18% | −13% | −16% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −13%..−11% | −12% | −13% | −11% | −12% | −13% | 🟢 |
| complexLogic/answer/first | −41% | −46%..−37% | −40% | −45% | −42% | −40% | −40% | 🟢 |
| complexLogic/answer/type | −29% | −31%..−28% | −29% | −29% | −29% | −30% | −30% | 🟢 |
| complexLogic/load/paint | −15% | −17%..−13% | −14% | −15% | −14% | −16% | −15% | 🟢 |
| records-10k/load/paint | −16% | −17%..−14% | −15% | −15% | −15% | −16% | −17% | 🟢 |
| records-10k/records/add-row@orders | −19% | −24%..−14% | −21% | −17% | −20% | −17% | −22% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −24%..−18% | −20% | −21% | −20% | −24% | −22% | 🟢 |
| records-10k/records/filter-set@orders | −13% | −17%..−10% | −13% | −15% | −12% | −15% | −13% | 🟢 |
| records-10k/records/last@orders | −24% | −27%..−21% | −24% | −24% | −22% | −25% | −25% | 🟢 |
| records-10k/records/next@orders | −24% | −26%..−22% | −22% | −24% | −25% | −24% | −24% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −27%..−21% | −24% | −25% | −21% | −24% | −26% | 🟢 |
| records-plain/records/sort-header@orders30 | −13% | −16%..−11% | −13% | −16% | −13% | −12% | −13% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): layoutCount 0 → 1 (render), recalcStyleCount 1 → 2 (render), jsHeapGrowth 345.43 → 346.39 (heap)
- complexLogic/answer/first (7D): layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 327.58 → 343.44 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), layoutCount 1 → 0 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 404.5 → 346.09 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 294.23 → 297.69 (heap), blinkHeapGrowth -2.49 → -2.55 (heap)
- complexLogic/answer/type (7D): layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 282.39 → 292.13 (heap), blinkHeapGrowth -2.29 → -2.55 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), jsHeapGrowth 313.21 → 294.54 (heap), blinkHeapGrowth -2.29 → -2.55 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 42.11 → 42.66 (heap), blinkHeapGrowth 2.46 → 2.47 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 42.32 → 42.18 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 42.3 → 41.4 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 143.85 → 146.03 (heap), blinkHeapGrowth 9.05 → 2.24 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 144.1 → 146.27 (heap), blinkHeapGrowth -5.87 → 4.18 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 143.77 → 144.79 (heap), blinkHeapGrowth 0.62 → 0.54 (heap)
- manyPages/pages/preview (1D): jsHeapGrowth 580.36 → 578.53 (heap), blinkHeapGrowth 5.42 → 5.37 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 575.9 → 580 (heap), blinkHeapGrowth 5.72 → 5.51 (heap)
- manyPages/pages/preview (30D): jsHeapGrowth 581.05 → 578.53 (heap), blinkHeapGrowth 5.53 → 5.41 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 260.51 → 264.66 (heap), blinkHeapGrowth 36.05 → 40.26 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 257.7 → 264.5 (heap), blinkHeapGrowth 33.52 → 35.5 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 253.11 → 264.85 (heap), blinkHeapGrowth 3.47 → 37.05 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 91.36 → 93.62 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 87.38 → 94.96 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 88.91 → 94.7 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 258.66 → 258.09 (heap), blinkHeapGrowth -1.91 → -1.9 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 265.82 → 256.88 (heap), blinkHeapGrowth -1.64 → -1.9 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 273.4 → 257.71 (heap), blinkHeapGrowth -1.64 → -1.91 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 39.91 → 35.76 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 175.17 → 172.74 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 174.11 → 176.86 (heap), blinkHeapGrowth 31.63 → 31.57 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 170.36 → 175.18 (heap), blinkHeapGrowth 27.36 → 31.57 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 27.11 → 1.71 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 26.71 → 26.62 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 30.42 → 26.3 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 107.23 → 106.81 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 108.27 → 107.69 (heap), blinkHeapGrowth 18.44 → 18.45 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 103.18 → 106.85 (heap), blinkHeapGrowth 17.51 → 17.52 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 114.56 → 114.28 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 114.59 → 114.22 (heap), blinkHeapGrowth 12.68 → 12.67 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 108.5 → 114.41 (heap), blinkHeapGrowth 12.68 → 12.67 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 127.78 → 127.96 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 129.25 → 128.91 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 126.97 → 129.14 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 138.24 → 138.18 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 136.2 → 139.05 (heap), blinkHeapGrowth 19.89 → 19.88 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 127.96 → 139.25 (heap), blinkHeapGrowth 19.89 → 19.88 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 136.83 → 138.58 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 139.79 → 138.79 (heap), blinkHeapGrowth 1.14 → 26.81 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 132.77 → 138.94 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 109.63 → 109.99 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.14 → 105.85 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 103.66 → 108.75 (heap)

Δ = today / build − 1.
