# survey-library · survey-js-ui · 24.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51479083311

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 353 | −1% | −1% | 🟢 **−12%** |
| complexLogic/answer/first | 209 | 0% | 🟢 **−47%** | 🟢 **−41%** |
| complexLogic/answer/type | 415 | +1% | −2% | 🟢 **−29%** |
| complexLogic/load/paint | 1815 | 0% | 0% | 🟢 **−16%** |
| expressions/load/paint | 4406 | −1% | −2% | −6% |
| large/load/paint | 627 | −3% | +3% | −5% |
| manyPages/load/paint | 467 | 0% | 0% | +1% |
| manyPages/pages/locale | 63.7 | +1% | +1% | +3% |
| manyPages/pages/next10 | 287 | −1% | 0% | +2% |
| records-10k/load/paint | 1217 | −1% | +1% | 🟢 **−15%** |
| records-10k/records/add-row@orders | 424 | −1% | −7% | 🟢 **−19%** |
| records-10k/records/edit-cell@orders | 233 | +1% | −7% | 🟢 **−19%** |
| records-10k/records/filter-set@orders | 431 | 0% | −7% | 🟢 **−11%** |
| records-10k/records/last@orders | 347 | −2% | −5% | 🟢 **−18%** |
| records-10k/records/next@orders | 177 | +1% | −7% | 🟢 **−24%** |
| records-10k/records/sort-header@orders | 359 | −1% | −5% | 🟢 **−23%** |
| records-1k/load/paint | 1184 | 0% | −4% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 66 | −2% | −5% | −3% |
| records-plain/records/next@panelsPaged | 68.9 | −2% | +2% | +4% |
| records-plain/records/sort-1@panels30 | 137 | 0% | −2% | −1% |
| records-plain/records/sort-1@panelsPaged | 67.2 | 0% | 0% | +4% |
| records-plain/records/sort-header@orders30 | 136 | −1% | 🟢 **−12%** | 🟢 **−13%** |
| records-plain/records/sort-header@ordersPaged | 78.1 | 0% | −8% | −7% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 483.21 | 481.43 | 483.11 | 🔴 **280.16** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 463.55 | 464.63 | 459.18 | 🔴 **264.67** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −47% | −49%..−44% | −45% | −47% | −47% | −48% | −47% | 🟢 |
| records-plain/records/sort-header@orders30 | −12% | −14%..−11% | −11% | −13% | −13% | −12% | −12% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−12% | −12% | −12% | −12% | −12% | −12% | 🟢 |
| complexLogic/answer/first | −41% | −42%..−40% | −42% | −42% | −41% | −40% | −41% | 🟢 |
| complexLogic/answer/type | −29% | −29%..−27% | −28% | −29% | −29% | −28% | −28% | 🟢 |
| complexLogic/load/paint | −16% | −16%..−15% | −16% | −15% | −16% | −16% | −16% | 🟢 |
| records-10k/load/paint | −15% | −18%..−14% | −15% | −16% | −14% | −16% | −17% | 🟢 |
| records-10k/records/add-row@orders | −19% | −24%..−16% | −22% | −23% | −20% | −18% | −18% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −24%..−16% | −22% | −18% | −21% | −18% | −22% | 🟢 |
| records-10k/records/filter-set@orders | −11% | −13%..−9% | −13% | −11% | −10% | −10% | −11% | 🟢 |
| records-10k/records/last@orders | −18% | −23%..−14% | −15% | −20% | −17% | −18% | −21% | 🟢 |
| records-10k/records/next@orders | −24% | −30%..−19% | −21% | −25% | −28% | −23% | −25% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −25%..−19% | −23% | −24% | −21% | −20% | −23% | 🟢 |
| records-1k/load/paint | −10% | −11%..−8% | −9% | −10% | −10% | −10% | −9% | 🟢 |
| records-plain/records/sort-header@orders30 | −13% | −17%..−10% | −15% | −12% | −12% | −14% | −16% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 322.05 → 324.24 (heap), blinkHeapGrowth 12.19 → 12.13 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 313.65 → 320.47 (heap), blinkHeapGrowth -2.32 → 13.04 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 324.92 → 322.7 (heap), blinkHeapGrowth -2.32 → 13.82 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 322.51 → 320.11 (heap), blinkHeapGrowth -16.69 → 2.17 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 311.54 → 320.43 (heap), blinkHeapGrowth 1.93 → -16.77 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 300.14 → 323.99 (heap), blinkHeapGrowth -2.29 → -16.88 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 40.88 → 40.85 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 39.24 → 40.83 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 40.14 → 40.88 (heap), blinkHeapGrowth 2.46 → 2.32 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 128.19 → 129.15 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 125.42 → 128.85 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 126.99 → 129.02 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 248.08 → 249.1 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 243.23 → 249.13 (heap), blinkHeapGrowth 1.38 → 1.11 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 236.24 → 250.65 (heap), blinkHeapGrowth 2.11 → 1.11 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 73.6 → 76.6 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 68.53 → 73.29 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 71.52 → 75.83 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 245.75 → 244.41 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 254.89 → 247.03 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 264.3 → 245.43 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 38.22 → 38.3 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 157.25 → 155.58 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 155.47 → 155.77 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 152.59 → 156.02 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 21.91 → 22.04 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 26.46 → 22.04 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 101.91 → 101.4 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 110.35 → 102.45 (heap), blinkHeapGrowth 21.22 → 17.9 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 98.14 → 101.34 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 110.68 → 110.09 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 111.87 → 110.38 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 101.05 → 110.63 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 139 → 143.89 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 142.33 → 139.45 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 142.9 → 143.11 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 113.34 → 113.51 (heap), blinkHeapGrowth 16.81 → 16.82 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 112.35 → 109.89 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 102.56 → 112.53 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 139.82 → 135.45 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 143.85 → 140.4 (heap), blinkHeapGrowth 32.04 → 31.99 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 134.24 → 140.55 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 106.45 → 102.44 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 102.16 → 102.84 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 95.53 → 103.22 (heap)

Δ = today / build − 1.
