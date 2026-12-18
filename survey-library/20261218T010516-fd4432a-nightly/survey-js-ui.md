# survey-library · survey-js-ui · 18.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50198085837

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 347 | 0% | +1% | 🟢 **−12%** |
| complexLogic/answer/first | 139 | 🟢 **−50%** | 🟢 **−13%** | 🟢 **−41%** |
| complexLogic/answer/type | 287 | −2% | 🟢 **−14%** | 🟢 **−28%** |
| complexLogic/load/paint | 1241 | +1% | 🟢 **−12%** | 🟢 **−17%** |
| expressions/load/paint | 5811 | 0% | 0% | −4% |
| large/load/paint | 739 | −1% | +1% | −4% |
| manyPages/load/paint | 457 | −2% | 0% | +6% |
| manyPages/pages/locale | 88.6 | 0% | 0% | 0% |
| manyPages/pages/next10 | 272 | −3% | +2% | −5% |
| records-10k/load/paint | 1135 | 0% | 0% | 🟢 **−37%** |
| records-10k/records/add-row@orders | 438 | +1% | +1% | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 344 | 0% | +1% | 🟢 **−16%** |
| records-10k/records/filter-set@orders | 464 | −1% | +2% | −8% |
| records-10k/records/last@orders | 199 | −1% | +1% | 🟢 **−14%** |
| records-10k/records/next@orders | 195 | −1% | +1% | 🟢 **−17%** |
| records-10k/records/sort-header@orders | 208 | −1% | +2% | 🟢 **−16%** |
| records-1k/load/paint | 683 | 0% | 0% | 🟢 **−11%** |
| records-1k/records/next@ordersPanel | 77.9 | −2% | 0% | 0% |
| records-plain/records/next@panelsPaged | 63.4 | +2% | −2% | +5% |
| records-plain/records/sort-1@panels30 | 189 | +2% | +2% | 0% |
| records-plain/records/sort-1@panelsPaged | 59.3 | 0% | +1% | +1% |
| records-plain/records/sort-header@orders30 | 91.6 | −1% | +3% | −4% |
| records-plain/records/sort-header@ordersPaged | 45.3 | 0% | 0% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -2.31 | = | -2.29 | 🔴 **-20.98** |
| records-10k/records/last@orders | jsHeapGrowth | 485.26 | 486.24 | 487.65 | 🔴 **270.29** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **341** |
|  | nodeGrowth | 0 | = | = | 🟢 **489** |
|  | jsHeapGrowth | 459.92 | 459.57 | 462.93 | 🟢 **2472.77** |
|  | blinkHeapGrowth | 26.51 | = | = | 🟢 **315.73** |
| records-1k/records/next@ordersPanel | blinkHeapGrowth | 21.21 | 21.21 | = | 🟢 **45.8** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −50% | −52%..−48% | −49% | −50% | −51% | −49% | −50% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −13% | −18%..−9% | −12% | −14% | −13% | −11% | −16% | 🟢 |
| complexLogic/answer/type | −14% | −16%..−12% | −13% | −15% | −13% | −14% | −15% | 🟢 |
| complexLogic/load/paint | −12% | −14%..−10% | −11% | −13% | −13% | −11% | −12% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−8% | −13% | −12% | −11% | −9% | −12% | 🟢 |
| complexLogic/answer/first | −41% | −45%..−36% | −43% | −42% | −38% | −42% | −39% | 🟢 |
| complexLogic/answer/type | −28% | −30%..−26% | −27% | −28% | −27% | −27% | −30% | 🟢 |
| complexLogic/load/paint | −17% | −17%..−16% | −16% | −16% | −17% | −17% | −17% | 🟢 |
| records-10k/load/paint | −37% | −38%..−36% | −38% | −37% | −37% | −37% | −37% | 🟢 |
| records-10k/records/add-row@orders | −16% | −18%..−11% | −14% | −16% | −13% | −15% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −16% | −18%..−13% | −17% | −13% | −16% | −16% | −16% | 🟢 |
| records-10k/records/last@orders | −14% | −20%..−10% | −18% | −13% | −17% | −15% | −12% | 🟢 |
| records-10k/records/next@orders | −17% | −20%..−13% | −15% | −16% | −15% | −17% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −16% | −22%..−12% | −20% | −16% | −15% | −19% | −15% | 🟢 |
| records-1k/load/paint | −11% | −12%..−9% | −10% | −10% | −10% | −10% | −11% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 318.26 → 317.49 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 300.67 → 315.83 (heap), blinkHeapGrowth -2.29 → -2.31 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 355.1 → 317.71 (heap), blinkHeapGrowth -2.29 → -2.31 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 317.58 → 314.79 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 292.99 → 312.26 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 305.52 → 319.38 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (7D): jsHeapGrowth 38.14 → 39.29 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 38.3 → 38.93 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 125.65 → 126.07 (heap), blinkHeapGrowth -0.47 → 0.65 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 127.89 → 124.73 (heap), blinkHeapGrowth 1.77 → 1.81 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 137.59 → 127.2 (heap), blinkHeapGrowth 1.78 → 1.77 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 246.07 → 245.68 (heap), blinkHeapGrowth 2 → 1.38 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 245.49 → 247.22 (heap), blinkHeapGrowth 2 → 1.38 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 260.98 → 244.24 (heap), blinkHeapGrowth 6.32 → 1.51 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 73.74 → 74.65 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 75.88 → 72.74 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), jsHeapGrowth 82.81 → 74.77 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 255.09 → 256.64 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 256.68 → 257.37 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 259.79 → 255.48 (heap), blinkHeapGrowth -3.01 → 1.2 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.42 → 38.34 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 157.03 → 155.48 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 158.98 → 157.46 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 148.84 → 156.62 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 111.74 → 111.94 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 113.99 → 111.56 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 110.36 → 111.29 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 107.78 → 111.73 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 111.69 → 111.34 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 101.13 → 111.29 (heap), blinkHeapGrowth 12.99 → 13.05 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 139.28 → 141.06 (heap), blinkHeapGrowth 38.77 → 38.83 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 142.37 → 141.1 (heap), blinkHeapGrowth 38.92 → 38.85 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 140.55 → 141.71 (heap), blinkHeapGrowth 34.19 → 39 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 112.32 → 112.39 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 111.26 → 112.87 (heap), blinkHeapGrowth 16.59 → 16.58 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 103.32 → 109.82 (heap), blinkHeapGrowth 16.51 → 16.58 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 125.1 → 124.62 (heap), blinkHeapGrowth 27.19 → 22.5 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 121.32 → 124.62 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 109.65 → 124.39 (heap), blinkHeapGrowth 22.5 → 27.19 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 101 → 101.33 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 100.67 → 101.36 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 90.34 → 100.03 (heap)

Δ = today / build − 1.
