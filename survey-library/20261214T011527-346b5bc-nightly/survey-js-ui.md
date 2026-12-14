# survey-library · survey-js-ui · 14.12.2026 01:15 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49190443274

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 671 | = today | +1% | 🟢 **−13%** |
| complexLogic/answer/first | 137 | = today | −11% | 🟢 **−41%** |
| complexLogic/answer/type | 438 | = today | 🟢 **−13%** | 🟢 **−25%** |
| complexLogic/load/paint | 1850 | = today | −8% | 🟢 **−16%** |
| expressions/load/paint | 3726 | = today | −1% | −3% |
| large/load/paint | 530 | = today | +2% | 🟢 **−10%** |
| manyPages/load/paint | 458 | = today | 0% | 0% |
| manyPages/pages/locale | 53.1 | = today | +1% | −1% |
| manyPages/pages/next10 | 288 | = today | 0% | 0% |
| records-10k/load/paint | 1114 | = today | −9% | 🟢 **−38%** |
| records-10k/records/add-row@orders | 356 | = today | 🟢 **−14%** | 🟢 **−18%** |
| records-10k/records/edit-cell@orders | 281 | = today | 🟢 **−12%** | 🟢 **−16%** |
| records-10k/records/filter-set@orders | 568 | = today | −7% | −8% |
| records-10k/records/last@orders | 205 | = today | 🟢 **−18%** | 🟢 **−16%** |
| records-10k/records/next@orders | 359 | = today | 🟢 **−20%** | 🟢 **−16%** |
| records-10k/records/sort-header@orders | 285 | = today | 🟢 **−18%** | 🟢 **−18%** |
| records-1k/load/paint | 933 | = today | −2% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 90.3 | = today | 0% | +6% |
| records-plain/records/next@panelsPaged | 59.6 | = today | +4% | +11% |
| records-plain/records/sort-1@panels30 | 108 | = today | −1% | 0% |
| records-plain/records/sort-1@panelsPaged | 52.1 | = today | +2% | +4% |
| records-plain/records/sort-header@orders30 | 166 | = today | 0% | 0% |
| records-plain/records/sort-header@ordersPaged | 43.7 | = today | −1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 488.07 | — | 494.23 | 🔴 **268.93** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | — | = | 🟢 **341** |
|  | nodeGrowth | 0 | — | = | 🟢 **489** |
|  | jsHeapGrowth | 462.56 | — | 464 | 🟢 **2468.12** |
|  | blinkHeapGrowth | 26.51 | — | 26.46 | 🟢 **311.7** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −11% | −16%..−4% | −6% | −8% | −13% | −12% | −10% | 🔴 |
| complexLogic/answer/type | −13% | −19%..−4% | −13% | −16% | −13% | −12% | −6% | 🟢 |
| records-10k/records/add-row@orders | −14% | −19%..−11% | −17% | −12% | −16% | −14% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −12% | −18%..−8% | −12% | −12% | −15% | −10% | −16% | 🟢 |
| records-10k/records/last@orders | −18% | −20%..−16% | −19% | −17% | −19% | −19% | −17% | 🟢 |
| records-10k/records/next@orders | −20% | −26%..−14% | −24% | −19% | −20% | −23% | −16% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −21%..−15% | −20% | −16% | −19% | −18% | −18% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −14%..−11% | −13% | −13% | −14% | −12% | −11% | 🟢 |
| complexLogic/answer/first | −41% | −42%..−36% | −40% | −39% | −37% | −40% | −41% | 🟢 |
| complexLogic/answer/type | −25% | −31%..−19% | −27% | −27% | −21% | −24% | −27% | 🟢 |
| complexLogic/load/paint | −16% | −20%..−11% | −14% | −19% | −13% | −16% | −16% | 🟢 |
| large/load/paint | −10% | −12%..−8% | −11% | −11% | −8% | −10% | −9% | 🟢 |
| records-10k/load/paint | −38% | −38%..−37% | −38% | −37% | −37% | −37% | −37% | 🟢 |
| records-10k/records/add-row@orders | −18% | −22%..−11% | −14% | −15% | −21% | −18% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −16% | −18%..−12% | −15% | −16% | −13% | −17% | −14% | 🟢 |
| records-10k/records/last@orders | −16% | −20%..−10% | −17% | −15% | −10% | −16% | −16% | 🟢 |
| records-10k/records/next@orders | −16% | −19%..−14% | −17% | −16% | −17% | −18% | −16% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −21%..−16% | −19% | −18% | −20% | −17% | −19% | 🟢 |
| records-1k/load/paint | −10% | −11%..−8% | −10% | −10% | −9% | −10% | −10% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (7D): jsHeapGrowth 302.8 → 316.45 (heap), blinkHeapGrowth -2.29 → -2.31 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 339.75 → 317.54 (heap), blinkHeapGrowth -2.15 → -2.31 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 300.23 → 314.13 (heap), blinkHeapGrowth -2.29 → 2.46 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 306.65 → 314.09 (heap), blinkHeapGrowth -2.15 → 2.01 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (7D): jsHeapGrowth 38.32 → 38.01 (heap), blinkHeapGrowth 2.02 → 2.27 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 38.2 → 37.98 (heap), blinkHeapGrowth 2.16 → 2.02 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 128.18 → 130.22 (heap), blinkHeapGrowth -42.54 → -35.74 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 139.28 → 129.09 (heap), blinkHeapGrowth 1.77 → -43.1 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 245.76 → 248.15 (heap), blinkHeapGrowth 2 → 2.36 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 261.3 → 244.43 (heap), blinkHeapGrowth 2.14 → 2.36 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 72.52 → 75.26 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), jsHeapGrowth 84.15 → 72.91 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 258.74 → 256.77 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 258.18 → 257.46 (heap), blinkHeapGrowth -2.87 → -3.01 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 42.46 → 38.34 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.46 → 38.34 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 163.54 → 155.9 (heap), blinkHeapGrowth 27.19 → 31.39 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 144.42 → 155.29 (heap), blinkHeapGrowth 27.32 → 31.39 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 127.8 → 125.63 (heap), blinkHeapGrowth 59.35 → 60.45 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 112.52 → 125.58 (heap), blinkHeapGrowth 48.38 → 60.44 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 111.68 → 110.96 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 101.84 → 111.46 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 120.13 → 120.83 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 116.49 → 121.03 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 110.12 → 112.16 (heap), blinkHeapGrowth 16.59 → 16.47 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 103.14 → 112.02 (heap), blinkHeapGrowth 16.48 → 16.51 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 162.61 → 159.18 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 145 → 164.02 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 97.37 → 98.92 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 90.16 → 100.62 (heap)

Δ = today / build − 1.
