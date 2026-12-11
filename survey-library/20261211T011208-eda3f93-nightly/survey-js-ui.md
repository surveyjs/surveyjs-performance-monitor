# survey-library · survey-js-ui · 11.12.2026 01:12 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48688133283

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 519 | 0% | −1% | 🟢 **−12%** |
| complexLogic/answer/first | 164 | 0% | −1% | 🟢 **−31%** |
| complexLogic/answer/type | 355 | +2% | 0% | 🟢 **−19%** |
| complexLogic/load/paint | 1450 | +1% | +1% | −6% |
| expressions/load/paint | 3682 | +1% | 0% | −2% |
| large/load/paint | 531 | 0% | 0% | 🟢 **−10%** |
| manyPages/load/paint | 470 | −1% | 0% | 0% |
| manyPages/pages/locale | 57.2 | +4% | +1% | −1% |
| manyPages/pages/next10 | 220 | +3% | −1% | −3% |
| records-10k/load/paint | 1313 | +1% | −8% | 🟢 **−31%** |
| records-10k/records/add-row@orders | 284 | −4% | 🟢 **−16%** | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 245 | +2% | 🟢 **−16%** | 🟢 **−18%** |
| records-10k/records/filter-set@orders | 571 | 0% | 🟢 **−9%** | −9% |
| records-10k/records/last@orders | 281 | 0% | 🟢 **−19%** | 🟢 **−16%** |
| records-10k/records/next@orders | 203 | +1% | 🟢 **−17%** | −12% |
| records-10k/records/sort-header@orders | 369 | 0% | 🟢 **−18%** | 🟢 **−18%** |
| records-1k/load/paint | 1237 | 0% | −3% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 98.7 | +1% | 0% | +4% |
| records-plain/records/next@panelsPaged | 50.4 | −2% | 0% | +4% |
| records-plain/records/sort-1@panels30 | 141 | +2% | +1% | 0% |
| records-plain/records/sort-1@panelsPaged | 91.6 | −1% | +2% | +3% |
| records-plain/records/sort-header@orders30 | 90.4 | 0% | +1% | 0% |
| records-plain/records/sort-header@ordersPaged | 80.8 | +1% | +2% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 486.99 | 487.92 | 490.45 | 🔴 **266.43** |
|  | blinkHeapGrowth | 79.8 | = | 🔴 **42.46** | 🔴 **42.46** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **341** |
|  | nodeGrowth | 0 | = | = | 🟢 **489** |
|  | jsHeapGrowth | 464.4 | 465.61 | 464.05 | 🟢 **2436.96** |
|  | blinkHeapGrowth | 22.3 | = | 26.46 | 🟢 **311.7** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/records/add-row@orders | −16% | −22%..−12% | −19% | −16% | −20% | −14% | −18% | 🟢 |
| records-10k/records/edit-cell@orders | −16% | −19%..−13% | −17% | −17% | −18% | −14% | −14% | 🟢 |
| records-10k/records/filter-set@orders | −9% | −14%..−5% | −13% | −10% | −9% | −9% | −8% | 🟢 |
| records-10k/records/last@orders | −19% | −22%..−17% | −20% | −20% | −17% | −20% | −19% | 🟢 |
| records-10k/records/next@orders | −17% | −28%..−10% | −25% | −18% | −21% | −13% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −22%..−14% | −17% | −18% | −20% | −17% | −21% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−10% | −12% | −13% | −13% | −11% | −12% | 🟢 |
| complexLogic/answer/first | −31% | −33%..−29% | −32% | −31% | −30% | −30% | −32% | 🟢 |
| complexLogic/answer/type | −19% | −23%..−14% | −18% | −21% | −16% | −19% | −19% | 🟢 |
| large/load/paint | −10% | −11%..−9% | −11% | −9% | −9% | −11% | −11% | 🟢 |
| records-10k/load/paint | −31% | −37%..−27% | −30% | −33% | −32% | −29% | −35% | 🟢 |
| records-10k/records/add-row@orders | −16% | −22%..−11% | −17% | −16% | −15% | −15% | −21% | 🟢 |
| records-10k/records/edit-cell@orders | −18% | −20%..−15% | −18% | −20% | −17% | −16% | −17% | 🟢 |
| records-10k/records/last@orders | −16% | −19%..−14% | −18% | −16% | −16% | −15% | −17% | 🟢 |
| records-10k/records/next@orders | −12% | −24%..−2% | −8% | −7% | −18% | −18% | −17% | 🔴 |
| records-10k/records/sort-header@orders | −18% | −20%..−16% | −19% | −19% | −16% | −18% | −17% | 🟢 |
| records-1k/load/paint | −10% | −11%..−9% | −10% | −11% | −10% | −10% | −9% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 301.56 → 301.79 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 301.92 → 300.79 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 336.32 → 301.07 (heap), blinkHeapGrowth -2.15 → -2.29 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 294.45 → 298.72 (heap), blinkHeapGrowth -29.68 → -30.51 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 292.86 → 295.05 (heap), blinkHeapGrowth -25.83 → -30.08 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 291.28 → 295.36 (heap), blinkHeapGrowth -26.85 → -28.22 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 38.19 → 37.92 (heap), blinkHeapGrowth 2.31 → 2.46 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 37.97 → 38.42 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 39.51 → 38.49 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 115.06 → 115.98 (heap), blinkHeapGrowth -0.25 → 0.65 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 114.59 → 114.6 (heap), blinkHeapGrowth -0.25 → -0.24 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 119.7 → 116.05 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 245.07 → 244.15 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 241.6 → 243.81 (heap), blinkHeapGrowth 2.37 → 2.36 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 254.78 → 244.96 (heap), blinkHeapGrowth 2.51 → 2.36 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 68.27 → 68.96 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 70.8 → 70 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), jsHeapGrowth 78.44 → 70.23 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 257.51 → 257.78 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 258.66 → 257 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 255.64 → 257.98 (heap), blinkHeapGrowth -2.87 → -3.01 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 158.56 → 156.45 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 162.97 → 157.14 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 146.41 → 157.33 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 125.68 → 125.34 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 128.18 → 125.98 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 110.56 → 126.05 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 111.51 → 111.09 (heap), blinkHeapGrowth 12.64 → 12.61 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 110.69 → 109.9 (heap), blinkHeapGrowth 12.71 → 12.61 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 102.05 → 111.29 (heap), blinkHeapGrowth 12.72 → 12.71 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 140.5 → 141.46 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 139.5 → 141.6 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 141.82 → 141.58 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 131.6 → 130.56 (heap), blinkHeapGrowth 19.83 → 19.82 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 128.23 → 131.52 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 119.28 → 128.9 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 121.63 → 122.73 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 121.85 → 121.99 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 105.56 → 122.84 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 98.64 → 98.21 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 99.35 → 98.43 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 89.78 → 97.74 (heap)

Δ = today / build − 1.
