# survey-library · survey-js-ui · 25.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51698862174

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 350 | 0% | +1% | 🟢 **−11%** |
| complexLogic/answer/first | 139 | +1% | +1% | 🟢 **−40%** |
| complexLogic/answer/type | 281 | 0% | −1% | 🟢 **−30%** |
| complexLogic/load/paint | 1447 | +1% | +1% | 🟢 **−15%** |
| expressions/load/paint | 3365 | −1% | +1% | −4% |
| large/load/paint | 556 | +2% | +4% | 0% |
| manyPages/load/paint | 767 | +2% | +3% | +3% |
| manyPages/pages/locale | 79.6 | −4% | −3% | +4% |
| manyPages/pages/next10 | 354 | +2% | +6% | +5% |
| records-10k/load/paint | 1299 | +1% | 0% | 🟢 **−15%** |
| records-10k/records/add-row@orders | 422 | +1% | −5% | 🟢 **−21%** |
| records-10k/records/edit-cell@orders | 233 | 0% | −6% | 🟢 **−22%** |
| records-10k/records/filter-set@orders | 708 | +1% | −4% | 🟢 **−13%** |
| records-10k/records/last@orders | 181 | −1% | −8% | 🟢 **−23%** |
| records-10k/records/next@orders | 239 | −1% | −7% | 🟢 **−21%** |
| records-10k/records/sort-header@orders | 276 | 0% | −4% | 🟢 **−20%** |
| records-1k/load/paint | 734 | +1% | −2% | −9% |
| records-1k/records/next@ordersPanel | 52.1 | +5% | −2% | −2% |
| records-plain/records/next@panelsPaged | 82.1 | −1% | +3% | +6% |
| records-plain/records/sort-1@panels30 | 179 | −1% | −1% | −1% |
| records-plain/records/sort-1@panelsPaged | 83 | 0% | −3% | +1% |
| records-plain/records/sort-header@orders30 | 86 | +3% | 🟢 **−14%** | −14% |
| records-plain/records/sort-header@ordersPaged | 75 | 0% | −5% | −6% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -2.57 | = | -2.31 | 🔴 **-25.66** |
| records-10k/records/last@orders | jsHeapGrowth | 481.78 | 481.44 | 487.04 | 🔴 **282.26** |
| records-10k/records/next@orders | blinkHeapGrowth | 11.09 | 12.1 | 11.94 | 🟢 **54.35** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 463.91 | 464.96 | 459.71 | 🔴 **266.26** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −14% | −18%..−9% | −12% | −15% | −13% | −16% | −11% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −14%..−10% | −14% | −12% | −12% | −12% | −12% | 🟢 |
| complexLogic/answer/first | −40% | −44%..−36% | −41% | −36% | −41% | −41% | −41% | 🟢 |
| complexLogic/answer/type | −30% | −34%..−27% | −33% | −28% | −31% | −30% | −32% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−13% | −14% | −16% | −14% | −14% | −14% | 🟢 |
| records-10k/load/paint | −15% | −18%..−11% | −13% | −17% | −14% | −16% | −13% | 🟢 |
| records-10k/records/add-row@orders | −21% | −23%..−18% | −21% | −21% | −21% | −21% | −18% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −27%..−17% | −23% | −21% | −23% | −25% | −19% | 🟢 |
| records-10k/records/filter-set@orders | −13% | −13%..−12% | −13% | −13% | −13% | −12% | −12% | 🟢 |
| records-10k/records/last@orders | −23% | −25%..−21% | −24% | −24% | −23% | −22% | −22% | 🟢 |
| records-10k/records/next@orders | −21% | −26%..−16% | −20% | −20% | −18% | −24% | −23% | 🟢 |
| records-10k/records/sort-header@orders | −20% | −22%..−21% | −22% | −21% | −22% | −22% | −21% | 🟢 |
| records-plain/records/sort-header@orders30 | −14% | −18%..−8% | −17% | −13% | −12% | −12% | −11% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 323.04 → 324.5 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 321.02 → 326.76 (heap), blinkHeapGrowth -2.31 → -2.57 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 327.47 → 326.23 (heap), blinkHeapGrowth -2.29 → -2.57 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 326.92 → 320.86 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 316.72 → 320.97 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 295.7 → 321.15 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 40.75 → 40.17 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 39.33 → 39.94 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 39.6 → 40.2 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 132.57 → 133.7 (heap), blinkHeapGrowth -19.27 → -5.95 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 129.55 → 134.59 (heap), blinkHeapGrowth -18.44 → -0.44 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 132.36 → 133.58 (heap), blinkHeapGrowth -17.21 → -10.01 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 250.51 → 250.79 (heap), blinkHeapGrowth 1.11 → 1.06 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 243.66 → 250.11 (heap), blinkHeapGrowth 1.38 → 1 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 237.7 → 250.65 (heap), blinkHeapGrowth 2.11 → 0.98 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 73.8 → 74.34 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 68.24 → 77 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 69 → 72.25 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 246.17 → 245.37 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 253.63 → 245.72 (heap), blinkHeapGrowth -3 → -3.26 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 262.64 → 245.58 (heap), blinkHeapGrowth -3 → -3.26 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.46 → 38.34 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 156.19 → 158.23 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 157.77 → 155.04 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 147.8 → 154.68 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 26.15 → 35.15 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 26.51 → 26.54 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 26.46 → 72.94 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 101.54 → 100.08 (heap), blinkHeapGrowth 17.56 → 17.55 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 102.84 → 101.23 (heap), blinkHeapGrowth 17.66 → 17.56 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 97.1 → 101.22 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 110.82 → 111.89 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 111.41 → 111.84 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 105.08 → 112.13 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 138.59 → 140.01 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 141.74 → 135.55 (heap), blinkHeapGrowth 38.77 → 41.34 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 140.29 → 139.36 (heap), blinkHeapGrowth 38.79 → 41.35 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 115.94 → 115.18 (heap), blinkHeapGrowth 16.83 → 16.82 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 112.99 → 114.9 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 105.93 → 115.03 (heap), blinkHeapGrowth 16.8 → 16.81 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 120.24 → 123.07 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 124.18 → 123.11 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 115.3 → 122.18 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 102.41 → 102.33 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 101.42 → 100.23 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 95.13 → 101.21 (heap)

Δ = today / build − 1.
