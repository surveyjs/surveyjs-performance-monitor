# survey-library · survey-js-ui · 21.12.2026 01:09 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50705517437

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 504 | 0% | +1% | 🟢 **−12%** |
| complexLogic/answer/first | 202 | −1% | −1% | 🟢 **−41%** |
| complexLogic/answer/type | 267 | 0% | +3% | 🟢 **−30%** |
| complexLogic/load/paint | 1864 | 0% | 0% | 🟢 **−16%** |
| expressions/load/paint | 3664 | +1% | 0% | −6% |
| large/load/paint | 531 | 0% | 0% | −4% |
| manyPages/load/paint | 444 | −1% | +1% | +2% |
| manyPages/pages/locale | 85.1 | 0% | 0% | −3% |
| manyPages/pages/next10 | 371 | 0% | 0% | +3% |
| records-10k/load/paint | 1547 | −1% | −3% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 253 | +1% | −4% | 🟢 **−20%** |
| records-10k/records/edit-cell@orders | 264 | +1% | −5% | 🟢 **−20%** |
| records-10k/records/filter-set@orders | 662 | 0% | −7% | 🟢 **−12%** |
| records-10k/records/last@orders | 208 | −1% | −4% | 🟢 **−17%** |
| records-10k/records/next@orders | 342 | +1% | −3% | 🟢 **−21%** |
| records-10k/records/sort-header@orders | 201 | +2% | −4% | 🟢 **−22%** |
| records-1k/load/paint | 672 | 0% | −5% | −8% |
| records-1k/records/next@ordersPanel | 81.2 | +2% | −3% | −6% |
| records-plain/records/next@panelsPaged | 88.1 | −1% | +1% | +4% |
| records-plain/records/sort-1@panels30 | 104 | +2% | 0% | −2% |
| records-plain/records/sort-1@panelsPaged | 50.4 | −3% | +4% | +1% |
| records-plain/records/sort-header@orders30 | 81.9 | 0% | −11% | 🟢 **−12%** |
| records-plain/records/sort-header@ordersPaged | 58.6 | 0% | −7% | −4% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -2.31 | = | = | 🔴 **-25.44** |
| records-10k/records/last@orders | jsHeapGrowth | 482.83 | 482.01 | 487.7 | 🔴 **282.4** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 464.34 | 463.81 | 463.61 | 🔴 **264.02** |
| records-1k/records/next@ordersPanel | blinkHeapGrowth | 21.2 | 21.2 | 🟢 **60.38** | 🟢 **45.32** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −11% | −18%..−7% | −14% | −14% | −10% | −15% | −9% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −16%..−9% | −10% | −12% | −12% | −14% | −14% | 🟢 |
| complexLogic/answer/first | −41% | −42%..−40% | −41% | −41% | −41% | −40% | −41% | 🟢 |
| complexLogic/answer/type | −30% | −36%..−27% | −35% | −32% | −30% | −30% | −30% | 🟢 |
| complexLogic/load/paint | −16% | −16%..−15% | −16% | −15% | −15% | −16% | −16% | 🟢 |
| records-10k/load/paint | −16% | −18%..−13% | −17% | −15% | −14% | −16% | −14% | 🟢 |
| records-10k/records/add-row@orders | −20% | −24%..−14% | −22% | −20% | −17% | −20% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −31%..−8% | −17% | −19% | −19% | −30% | −18% | 🟢 |
| records-10k/records/filter-set@orders | −12% | −13%..−10% | −12% | −11% | −12% | −12% | −11% | 🟢 |
| records-10k/records/last@orders | −17% | −24%..−6% | −17% | −12% | −18% | −20% | −10% | 🟢 |
| records-10k/records/next@orders | −21% | −25%..−15% | −20% | −23% | −19% | −21% | −17% | 🟢 |
| records-10k/records/sort-header@orders | −22% | −27%..−16% | −17% | −24% | −23% | −23% | −22% | 🟢 |
| records-plain/records/sort-header@orders30 | −12% | −14%..−9% | −13% | −11% | −12% | −10% | −12% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 320.23 → 319.96 (heap), blinkHeapGrowth 11.76 → 11.82 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 315.94 → 320.25 (heap), blinkHeapGrowth 10.92 → 10.9 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 328.18 → 319.6 (heap), blinkHeapGrowth -2.32 → 11.95 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 317.34 → 316.21 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 315.08 → 317.34 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 296.93 → 314.79 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 38.9 → 38.99 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 38.02 → 38.88 (heap), blinkHeapGrowth 2.46 → 2.43 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 39.55 → 38.89 (heap), blinkHeapGrowth 2.46 → 2.43 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 124.89 → 127 (heap), blinkHeapGrowth -9.03 → -24.23 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 129.79 → 125.17 (heap), blinkHeapGrowth 27.02 → 20.24 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 131.59 → 124.25 (heap), blinkHeapGrowth 29.43 → -14.07 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 248.52 → 248.02 (heap), blinkHeapGrowth 1.74 → 1.75 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 244.82 → 247.62 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 236.4 → 245 (heap), blinkHeapGrowth 2.26 → 2 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 78.39 → 74.31 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 73.51 → 75.46 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 72.77 → 77.34 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 247.38 → 245.73 (heap), blinkHeapGrowth -3.01 → -3 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 256.21 → 245.38 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 262.18 → 245.75 (heap)
- records-10k/records/last@orders (1D): blinkHeapGrowth -15.4 → 38.34 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth -4.72 → 38.27 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.42 → 38.34 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 154.57 → 154.09 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 156.76 → 155.39 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 149.38 → 154.45 (heap), blinkHeapGrowth 27.18 → 31.39 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 26.51 → 26.87 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 30.63 → 26.51 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 110.43 → 110.8 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 125.77 → 110.76 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 119.47 → 110.8 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 126 → 122.62 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 128.47 → 126.45 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 119.99 → 126.22 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 120.5 → 120.62 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 122.35 → 120.01 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 116.26 → 120.38 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 113.44 → 110.38 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 111.69 → 112.4 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 102.69 → 109.8 (heap), blinkHeapGrowth 16.58 → 16.47 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 120.01 → 119.93 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 124.28 → 120.55 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 108.56 → 120.13 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 106.06 → 105.94 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 101.94 → 107.25 (heap), blinkHeapGrowth 10.09 → 9.98 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 96.12 → 105.75 (heap), blinkHeapGrowth 10.09 → 9.98 (heap)

Δ = today / build − 1.
