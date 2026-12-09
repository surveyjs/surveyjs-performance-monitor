# survey-library · survey-js-ui · 09.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48201850389

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 339 | 0% | +1% | 🟢 **−14%** |
| complexLogic/answer/first | 161 | +1% | −2% | 🟢 **−32%** |
| complexLogic/answer/type | 426 | +1% | 0% | 🟢 **−16%** |
| complexLogic/load/paint | 1637 | 0% | −2% | −4% |
| expressions/load/paint | 5725 | 0% | −1% | −4% |
| large/load/paint | 546 | 0% | 0% | 🟢 **−12%** |
| manyPages/load/paint | 473 | −1% | −2% | −1% |
| manyPages/pages/locale | 57.1 | −1% | +5% | −6% |
| manyPages/pages/next10 | 206 | +3% | −1% | −4% |
| records-10k/load/paint | 1198 | +3% | 🟢 **−17%** | 🟢 **−34%** |
| records-10k/records/add-row@orders | 251 | −1% | 🟢 **−14%** | 🟢 **−19%** |
| records-10k/records/edit-cell@orders | 243 | −2% | 🟢 **−15%** | 🟢 **−19%** |
| records-10k/records/filter-set@orders | 577 | −1% | 🟢 **−9%** | 🟢 **−9%** |
| records-10k/records/last@orders | 198 | −1% | 🟢 **−19%** | 🟢 **−17%** |
| records-10k/records/next@orders | 187 | 0% | 🟢 **−21%** | 🟢 **−18%** |
| records-10k/records/sort-header@orders | 224 | −1% | 🟢 **−18%** | 🟢 **−17%** |
| records-1k/load/paint | 797 | −2% | −3% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 56.1 | +3% | +5% | 🟢 **−75%** |
| records-plain/records/next@panelsPaged | 72.2 | −3% | +2% | 🟢 **−69%** |
| records-plain/records/sort-1@panels30 | 142 | +3% | +2% | 🟢 **−75%** |
| records-plain/records/sort-1@panelsPaged | 46.8 | −3% | +1% | 🟢 **−72%** |
| records-plain/records/sort-header@orders30 | 90.4 | 0% | 0% | −2% |
| records-plain/records/sort-header@ordersPaged | 50.7 | +2% | −2% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 490.09 | 488.48 | 484.32 | 🔴 **269.73** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **341** |
|  | nodeGrowth | 0 | = | = | 🟢 **489** |
|  | jsHeapGrowth | 462.41 | 460.81 | 464.26 | 🟢 **2438.85** |
|  | blinkHeapGrowth | 26.51 | 30.67 | 30.7 | 🟢 **266.51** |
| records-1k/records/next@ordersPanel | jsHeapGrowth | 105.08 | 104.57 | 100.79 | 🟢 **237.47** |
| records-plain/records/next@panelsPaged | jsHeapGrowth | 111.89 | 112.14 | 106.93 | 🟢 **249.95** |
| records-plain/records/sort-1@panels30 | jsHeapGrowth | 140.33 | 140.12 | 134.2 | 🟢 **237.29** |
|  | blinkHeapGrowth | 53.65 | = | = | 🔴 **-8.75** |
| records-plain/records/sort-1@panelsPaged | jsHeapGrowth | 110.71 | 109.4 | 109.08 | 🟢 **243.69** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −17% | −20%..−14% | −18% | −17% | −19% | −15% | −17% | 🟢 |
| records-10k/records/add-row@orders | −14% | −16%..−10% | −15% | −13% | −11% | −13% | −13% | 🟢 |
| records-10k/records/edit-cell@orders | −15% | −20%..−11% | −18% | −16% | −13% | −15% | −17% | 🟢 |
| records-10k/records/filter-set@orders | −9% | −11%..−8% | −9% | −11% | −10% | −9% | −8% | 🟢 |
| records-10k/records/last@orders | −19% | −23%..−16% | −22% | −21% | −19% | −19% | −17% | 🟢 |
| records-10k/records/next@orders | −21% | −24%..−18% | −22% | −19% | −20% | −22% | −22% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −23%..−11% | −18% | −19% | −18% | −12% | −19% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −15%..−13% | −14% | −13% | −15% | −14% | −14% | 🟢 |
| complexLogic/answer/first | −32% | −35%..−27% | −29% | −30% | −30% | −32% | −34% | 🟢 |
| complexLogic/answer/type | −16% | −19%..−13% | −14% | −17% | −15% | −18% | −16% | 🟢 |
| large/load/paint | −12% | −14%..−10% | −11% | −11% | −12% | −12% | −13% | 🟢 |
| records-10k/load/paint | −34% | −40%..−28% | −38% | −30% | −36% | −34% | −35% | 🟢 |
| records-10k/records/add-row@orders | −19% | −22%..−15% | −16% | −21% | −19% | −18% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −20%..−18% | −19% | −19% | −19% | −18% | −19% | 🟢 |
| records-10k/records/filter-set@orders | −9% | −13%..−7% | −9% | −8% | −10% | −10% | −12% | 🟢 |
| records-10k/records/last@orders | −17% | −22%..−14% | −20% | −20% | −16% | −17% | −16% | 🟢 |
| records-10k/records/next@orders | −18% | −20%..−17% | −19% | −18% | −20% | −18% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −17% | −22%..−12% | −21% | −16% | −15% | −16% | −19% | 🟢 |
| records-1k/load/paint | −10% | −14%..−4% | −11% | −13% | −9% | −7% | −6% | 🟢 |
| records-1k/records/next@ordersPanel | −75% | −76%..−73% | −74% | −75% | −75% | −75% | −74% | 🟢 |
| records-plain/records/next@panelsPaged | −69% | −71%..−65% | −67% | −69% | −71% | −67% | −69% | 🟢 |
| records-plain/records/sort-1@panels30 | −75% | −76%..−74% | −75% | −74% | −75% | −74% | −75% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −72% | −73%..−69% | −72% | −71% | −71% | −72% | −70% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 303.15 → 302.31 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 327.06 → 301.19 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 341.18 → 302.44 (heap), blinkHeapGrowth -2.15 → -2.29 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 294.53 → 294.78 (heap), blinkHeapGrowth 3.74 → -2.29 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 290.61 → 294.89 (heap), blinkHeapGrowth 4.02 → 4.97 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 287.74 → 295.47 (heap), blinkHeapGrowth -2.15 → 3.66 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 38.39 → 38.15 (heap), blinkHeapGrowth 2.46 → 2.32 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 37.79 → 37.92 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 38.38 → 38.13 (heap), blinkHeapGrowth 2.32 → 2.46 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 115.44 → 114.1 (heap), blinkHeapGrowth -0.2 → -0.09 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 102.63 → 102.5 (heap), blinkHeapGrowth -0.09 → -0.07 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 118.83 → 103.01 (heap), blinkHeapGrowth -0.25 → -0.09 (heap)
- records-10k/load/paint (7D): expressionRuns 80912 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 244.07 → 244.18 (heap), blinkHeapGrowth 1.77 → 1.75 (heap)
- records-10k/records/add-row@orders (7D): expressionRuns 20529 → 20129 (work), jsHeapGrowth 243 → 244.4 (heap), blinkHeapGrowth 1.76 → 1.75 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 247.33 → 243.53 (heap), blinkHeapGrowth 1.82 → 1.75 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 70.72 → 69.44 (heap)
- records-10k/records/edit-cell@orders (7D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 72.32 → 69.93 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), jsHeapGrowth 78.66 → 68.72 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 256.76 → 257.19 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 257.95 → 257.8 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 253.21 → 257.29 (heap), blinkHeapGrowth -2.87 → -3.01 (heap)
- records-10k/records/last@orders (1D): blinkHeapGrowth 42.5 → 38.34 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 42.42 → 38.34 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.46 → 38.34 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 159.19 → 157.61 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 155.27 → 157.71 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 154.58 → 158.72 (heap)
- records-1k/load/paint (7D): expressionRuns 8912 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-1k/records/next@ordersPanel (1D): blinkHeapGrowth 17.67 → 17.61 (heap)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 74 → 1 (render), recalcStyleCount 74 → 1 (render), blinkHeapGrowth 3.79 → 17.67 (heap)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 97 → 1 (render), recalcStyleCount 97 → 1 (render), blinkHeapGrowth 4.48 → 13.05 (heap)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 181 → 1 (render), recalcStyleCount 181 → 1 (render)
- records-plain/records/sort-1@panelsPaged (1D): blinkHeapGrowth -9.77 → -3.66 (heap)
- records-plain/records/sort-1@panelsPaged (7D): blinkHeapGrowth -9.92 → -11.05 (heap)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 102 → 1 (render), recalcStyleCount 102 → 1 (render), blinkHeapGrowth 4.46 → -3.37 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 122.98 → 122.43 (heap), blinkHeapGrowth 27.23 → 27.19 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 119.47 → 123.03 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 115.98 → 122.85 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 100.68 → 100.81 (heap), blinkHeapGrowth -16.74 → -20.45 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 96.86 → 98.15 (heap), blinkHeapGrowth -20.96 → -15.82 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 95.79 → 99.2 (heap), blinkHeapGrowth -18.19 → -19.73 (heap)

Δ = today / build − 1.
