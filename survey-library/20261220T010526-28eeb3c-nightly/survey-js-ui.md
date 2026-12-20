# survey-library · survey-js-ui · 20.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50562896656

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 343 | 0% | +1% | 🟢 **−14%** |
| complexLogic/answer/first | 197 | −1% | −1% | 🟢 **−41%** |
| complexLogic/answer/type | 427 | −1% | −2% | 🟢 **−28%** |
| complexLogic/load/paint | 1814 | +1% | 0% | 🟢 **−15%** |
| expressions/load/paint | 4561 | 0% | −1% | −5% |
| large/load/paint | 544 | 0% | 0% | −4% |
| manyPages/load/paint | 463 | 0% | 0% | 0% |
| manyPages/pages/locale | 90.4 | +2% | −1% | 0% |
| manyPages/pages/next10 | 219 | +2% | +1% | −1% |
| records-10k/load/paint | 1072 | 0% | −3% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 268 | +2% | −5% | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 225 | −1% | −6% | 🟢 **−21%** |
| records-10k/records/filter-set@orders | 689 | −1% | −5% | 🟢 **−12%** |
| records-10k/records/last@orders | 300 | +1% | −5% | 🟢 **−19%** |
| records-10k/records/next@orders | 238 | −1% | −5% | 🟢 **−21%** |
| records-10k/records/sort-header@orders | 325 | +1% | −4% | 🟢 **−21%** |
| records-1k/load/paint | 654 | 0% | −5% | −9% |
| records-1k/records/next@ordersPanel | 47.9 | −4% | −1% | −3% |
| records-plain/records/next@panelsPaged | 84.3 | −1% | 0% | +7% |
| records-plain/records/sort-1@panels30 | 190 | 0% | +1% | −1% |
| records-plain/records/sort-1@panelsPaged | 51.7 | 0% | +1% | +2% |
| records-plain/records/sort-header@orders30 | 77.5 | −2% | 🟢 **−13%** | 🟢 **−14%** |
| records-plain/records/sort-header@ordersPaged | 43.1 | −1% | −8% | −8% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 482.3 | 482.75 | 489.54 | 🔴 **281.37** |
| records-10k/records/next@orders | blinkHeapGrowth | 14.38 | = | 11.04 | 🟢 **59.83** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 463.67 | 464.53 | 461.91 | 🔴 **263.08** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −13% | −15%..−10% | −15% | −13% | −12% | −12% | −12% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −15%..−13% | −14% | −15% | −14% | −14% | −15% | 🟢 |
| complexLogic/answer/first | −41% | −43%..−39% | −43% | −41% | −41% | −41% | −42% | 🟢 |
| complexLogic/answer/type | −28% | −30%..−28% | −29% | −29% | −28% | −28% | −29% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−15% | −16% | −15% | −16% | −15% | −16% | 🟢 |
| records-10k/load/paint | −16% | −19%..−15% | −15% | −16% | −18% | −16% | −18% | 🟢 |
| records-10k/records/add-row@orders | −17% | −20%..−12% | −17% | −15% | −14% | −17% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −25%..−17% | −24% | −22% | −20% | −19% | −22% | 🟢 |
| records-10k/records/filter-set@orders | −12% | −16%..−10% | −13% | −11% | −13% | −15% | −12% | 🟢 |
| records-10k/records/last@orders | −19% | −21%..−17% | −19% | −17% | −19% | −20% | −19% | 🟢 |
| records-10k/records/next@orders | −21% | −23%..−17% | −21% | −21% | −18% | −22% | −20% | 🟢 |
| records-10k/records/sort-header@orders | −21% | −25%..−15% | −17% | −21% | −21% | −18% | −23% | 🟢 |
| records-plain/records/sort-header@orders30 | −14% | −17%..−11% | −13% | −12% | −15% | −16% | −14% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 320.56 → 318.21 (heap), blinkHeapGrowth 10.87 → 9.73 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 316.52 → 320 (heap), blinkHeapGrowth 9.69 → 11.58 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 330.3 → 319.84 (heap), blinkHeapGrowth -2.32 → 11.06 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 314.15 → 314.1 (heap), blinkHeapGrowth 1.97 → 2.34 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 310.73 → 315.21 (heap), blinkHeapGrowth 2.34 → 2.01 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 296.44 → 314.03 (heap), blinkHeapGrowth -2.29 → -19.95 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 39.47 → 39.53 (heap), blinkHeapGrowth 2.42 → 2.43 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 38.76 → 39.61 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 39.57 → 39.41 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 114.51 → 117.66 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 116.57 → 116.45 (heap), blinkHeapGrowth 0.66 → -0.25 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 119.28 → 117.08 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 247.04 → 246.32 (heap), blinkHeapGrowth 58.05 → 58.98 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 249.01 → 246.77 (heap), blinkHeapGrowth 60.44 → 59.35 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 236.08 → 246.22 (heap), blinkHeapGrowth 2.38 → 58.92 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 73.26 → 73.49 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 66.23 → 75.4 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 70.25 → 72.91 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 245.94 → 245.86 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 256.61 → 246.68 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 258.91 → 246.55 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.46 → 38.3 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 155.2 → 157.68 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 157.22 → 156.46 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 150.24 → 156.02 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 26.06 → 22.3 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 100.99 → 101 (heap), blinkHeapGrowth 17.66 → 17.5 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 105.92 → 101.08 (heap), blinkHeapGrowth 17.57 → 17.52 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 96.71 → 101.19 (heap), blinkHeapGrowth 17.33 → 17.55 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 109.82 → 110.13 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 123.81 → 109.93 (heap), blinkHeapGrowth 15.39 → 13.05 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 114.68 → 110.11 (heap), blinkHeapGrowth 15.4 → 13.05 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 141.42 → 141.1 (heap), blinkHeapGrowth 38.82 → 38.86 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 140.24 → 138.23 (heap), blinkHeapGrowth 38.96 → 38.82 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 138.28 → 143.51 (heap), blinkHeapGrowth 34.15 → 38.9 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 112.83 → 111.69 (heap), blinkHeapGrowth 16.52 → 16.47 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 112.44 → 112.98 (heap), blinkHeapGrowth 16.51 → 16.47 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 105.04 → 111.75 (heap), blinkHeapGrowth 16.58 → 16.51 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 119.62 → 119.8 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 124.2 → 119.74 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 113.6 → 120.52 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 105.07 → 105.62 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 102.27 → 104.9 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 93.76 → 104.51 (heap)

Δ = today / build − 1.
