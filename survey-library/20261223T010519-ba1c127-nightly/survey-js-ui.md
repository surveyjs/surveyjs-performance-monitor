# survey-library · survey-js-ui · 23.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51214771919

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 405 | 0% | −1% | 🟢 **−11%** |
| complexLogic/answer/first | 177 | −8% | 0% | 🟢 **−34%** |
| complexLogic/answer/type | 460 | 0% | 0% | 🟢 **−27%** |
| complexLogic/load/paint | 1298 | −1% | 0% | 🟢 **−17%** |
| expressions/load/paint | 5500 | 0% | 0% | −6% |
| large/load/paint | 539 | 0% | 0% | −5% |
| manyPages/load/paint | 452 | +1% | +1% | +1% |
| manyPages/pages/locale | 55.7 | +4% | +1% | +2% |
| manyPages/pages/next10 | 357 | +2% | 0% | +1% |
| records-10k/load/paint | 1189 | +1% | −1% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 423 | +1% | −3% | 🟢 **−20%** |
| records-10k/records/edit-cell@orders | 334 | −2% | −5% | 🟢 **−19%** |
| records-10k/records/filter-set@orders | 464 | +2% | −4% | 🟢 **−10%** |
| records-10k/records/last@orders | 297 | 0% | −4% | 🟢 **−18%** |
| records-10k/records/next@orders | 338 | +1% | −4% | 🟢 **−22%** |
| records-10k/records/sort-header@orders | 191 | −1% | −5% | 🟢 **−22%** |
| records-1k/load/paint | 933 | 0% | −5% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 92.1 | +2% | 0% | 0% |
| records-plain/records/next@panelsPaged | 87.5 | +1% | 0% | +5% |
| records-plain/records/sort-1@panels30 | 137 | +2% | −1% | −3% |
| records-plain/records/sort-1@panelsPaged | 78 | +4% | +1% | +4% |
| records-plain/records/sort-header@orders30 | 130 | 0% | 🟢 **−12%** | 🟢 **−16%** |
| records-plain/records/sort-header@ordersPaged | 66.2 | −1% | −7% | −10% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 482.07 | 484.51 | 487.46 | 🔴 **281.25** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 465.01 | 464.52 | 462.89 | 🔴 **262.85** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −12% | −16%..−11% | −11% | −14% | −14% | −14% | −13% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −18%..−5% | −17% | −13% | −10% | −9% | −10% | 🟢 |
| complexLogic/answer/first | −34% | −55%..−20% | −46% | −46% | −24% | −41% | −42% | 🟢 |
| complexLogic/answer/type | −27% | −31%..−21% | −28% | −26% | −23% | −29% | −27% | 🟢 |
| complexLogic/load/paint | −17% | −18%..−15% | −16% | −17% | −17% | −17% | −18% | 🟢 |
| records-10k/load/paint | −16% | −17%..−13% | −16% | −15% | −15% | −16% | −13% | 🟢 |
| records-10k/records/add-row@orders | −20% | −22%..−18% | −20% | −20% | −20% | −18% | −21% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −22%..−15% | −17% | −20% | −21% | −19% | −17% | 🟢 |
| records-10k/records/filter-set@orders | −10% | −17%..−3% | −10% | −5% | −12% | −14% | −10% | 🟢 |
| records-10k/records/last@orders | −18% | −23%..−12% | −14% | −21% | −17% | −21% | −17% | 🟢 |
| records-10k/records/next@orders | −22% | −24%..−19% | −21% | −24% | −22% | −22% | −21% | 🟢 |
| records-10k/records/sort-header@orders | −22% | −25%..−18% | −19% | −24% | −21% | −21% | −23% | 🟢 |
| records-1k/load/paint | −10% | −15%..−5% | −9% | −9% | −8% | −12% | −14% | 🟢 |
| records-plain/records/sort-header@orders30 | −16% | −17%..−14% | −16% | −16% | −14% | −15% | −15% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 322.63 → 323.64 (heap), blinkHeapGrowth -4.56 → -26.89 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 318.94 → 323.36 (heap), blinkHeapGrowth -3.54 → -26.6 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 327.78 → 325.46 (heap), blinkHeapGrowth -1.96 → -2.57 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 317.98 → 322.06 (heap), blinkHeapGrowth -2.29 → 2.38 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 313.05 → 323.41 (heap), blinkHeapGrowth 2.01 → 2.2 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 296.88 → 323.24 (heap), blinkHeapGrowth -2.29 → 2.37 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 38.82 → 40.16 (heap), blinkHeapGrowth 2.16 → 2.31 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 38.81 → 40.86 (heap), blinkHeapGrowth 2.32 → 2.46 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 40.22 → 40.64 (heap), blinkHeapGrowth 2.01 → 2.16 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 124.97 → 129.55 (heap), blinkHeapGrowth -17 → -14.11 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 123.36 → 130.11 (heap), blinkHeapGrowth -15.32 → -7.02 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 131.74 → 130.31 (heap), blinkHeapGrowth -18.46 → -6.67 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 248.53 → 250.15 (heap), blinkHeapGrowth 1.98 → 1.12 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 248.46 → 248.13 (heap), blinkHeapGrowth 1.38 → 1.12 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 237.85 → 248.38 (heap), blinkHeapGrowth 1.75 → 1.12 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 76.67 → 77.63 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 75.13 → 76.46 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 70.93 → 77.19 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 246.56 → 246.25 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 258.76 → 246.46 (heap), blinkHeapGrowth -3.01 → 1.19 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 261.2 → 245.68 (heap), blinkHeapGrowth -3.01 → 1.19 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.42 → 38.3 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 153.59 → 155.93 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 158.02 → 155.49 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 149.9 → 153.94 (heap), blinkHeapGrowth 27.18 → 31.39 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 30.27 → 26.15 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 123.59 → 124.53 (heap), blinkHeapGrowth 60.12 → 45.41 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 126.43 → 124.44 (heap), blinkHeapGrowth 60.34 → 46.07 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 120.97 → 124.6 (heap), blinkHeapGrowth 45.71 → 47.71 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 110.26 → 107.9 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 126.39 → 111.13 (heap), blinkHeapGrowth 15.39 → 13.05 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 114.53 → 111.11 (heap), blinkHeapGrowth 15.39 → 13.05 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 143.89 → 144.06 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 140.61 → 143.52 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 138.18 → 142.21 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 110.11 → 109.62 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 112.49 → 111.46 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 105.14 → 112.51 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 140.21 → 140.25 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 142.16 → 140.04 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 130.5 → 135.35 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 105.94 → 104.91 (heap), blinkHeapGrowth 10.2 → 10.32 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 101.62 → 103.63 (heap), blinkHeapGrowth 10.39 → 10.24 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 97.27 → 105.33 (heap), blinkHeapGrowth 10.39 → 10.32 (heap)

Δ = today / build − 1.
