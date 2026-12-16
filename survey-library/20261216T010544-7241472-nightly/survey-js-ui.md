# survey-library · survey-js-ui · 16.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49689527381

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 355 | 0% | +1% | 🟢 **−13%** |
| complexLogic/answer/first | 224 | +1% | 🟢 **−11%** | 🟢 **−40%** |
| complexLogic/answer/type | 252 | +2% | 🟢 **−17%** | 🟢 **−24%** |
| complexLogic/load/paint | 1511 | +3% | −11% | 🟢 **−14%** |
| expressions/load/paint | 3634 | −1% | −1% | −7% |
| large/load/paint | 593 | 0% | +1% | 🟢 **−11%** |
| manyPages/load/paint | 481 | −1% | −1% | −1% |
| manyPages/pages/locale | 53.4 | 0% | +1% | −3% |
| manyPages/pages/next10 | 362 | −1% | 0% | +1% |
| records-10k/load/paint | 1519 | 0% | +1% | 🟢 **−34%** |
| records-10k/records/add-row@orders | 440 | +2% | +1% | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 251 | +1% | +1% | 🟢 **−18%** |
| records-10k/records/filter-set@orders | 459 | 0% | 0% | −9% |
| records-10k/records/last@orders | 205 | 0% | +4% | 🟢 **−14%** |
| records-10k/records/next@orders | 195 | +2% | +3% | 🟢 **−17%** |
| records-10k/records/sort-header@orders | 216 | +2% | +3% | 🟢 **−17%** |
| records-1k/load/paint | 699 | 0% | 0% | 🟢 **−9%** |
| records-1k/records/next@ordersPanel | 49.2 | −4% | +1% | +4% |
| records-plain/records/next@panelsPaged | 48.4 | +1% | +3% | +5% |
| records-plain/records/sort-1@panels30 | 146 | 0% | 0% | +3% |
| records-plain/records/sort-1@panelsPaged | 52.9 | +1% | +1% | +9% |
| records-plain/records/sort-header@orders30 | 97.7 | +1% | +1% | +1% |
| records-plain/records/sort-header@ordersPaged | 46.3 | +1% | 0% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 487.44 | 486.67 | 490.22 | 🔴 **269.91** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **341** |
|  | nodeGrowth | 0 | = | = | 🟢 **489** |
|  | jsHeapGrowth | 463.89 | 463.38 | 464.11 | 🟢 **2468.46** |
|  | blinkHeapGrowth | 26.51 | = | = | 🟢 **315.73** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −11% | −17%..−6% | −12% | −7% | −15% | −12% | −10% | 🟢 |
| complexLogic/answer/type | −17% | −17%..−13% | −14% | −14% | −16% | −16% | −14% | 🟢 |
| complexLogic/load/paint | −11% | −18%..−1% | −10% | −14% | −3% | −10% | −10% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −16%..−8% | −9% | −13% | −14% | −11% | −13% | 🟢 |
| complexLogic/answer/first | −40% | −42%..−38% | −40% | −41% | −40% | −40% | −39% | 🟢 |
| complexLogic/answer/type | −24% | −29%..−24% | −26% | −25% | −28% | −26% | −27% | 🟢 |
| complexLogic/load/paint | −14% | −16%..−12% | −13% | −14% | −13% | −14% | −15% | 🟢 |
| large/load/paint | −11% | −14%..−6% | −11% | −9% | −11% | −7% | −13% | 🟢 |
| records-10k/load/paint | −34% | −35%..−34% | −34% | −35% | −34% | −34% | −35% | 🟢 |
| records-10k/records/add-row@orders | −16% | −21%..−11% | −16% | −20% | −14% | −16% | −14% | 🟢 |
| records-10k/records/edit-cell@orders | −18% | −22%..−13% | −19% | −21% | −17% | −15% | −17% | 🟢 |
| records-10k/records/last@orders | −14% | −17%..−11% | −12% | −13% | −16% | −13% | −14% | 🟢 |
| records-10k/records/next@orders | −17% | −19%..−13% | −18% | −15% | −17% | −15% | −17% | 🟢 |
| records-10k/records/sort-header@orders | −17% | −21%..−12% | −17% | −19% | −17% | −13% | −15% | 🟢 |
| records-1k/load/paint | −9% | −12%..−7% | −7% | −10% | −10% | −10% | −9% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 319.05 → 317.96 (heap), blinkHeapGrowth 9.51 → 10.8 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 302.85 → 317.29 (heap), blinkHeapGrowth 32.31 → 10.8 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 345.82 → 319.34 (heap), blinkHeapGrowth -2.18 → 9.64 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 315.53 → 319.25 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 293.3 → 316.57 (heap), blinkHeapGrowth -2.29 → -2.31 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 305.56 → 315.68 (heap), blinkHeapGrowth -2.15 → -2.31 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (1D): blinkHeapGrowth 2.32 → 2.46 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 38.49 → 38.83 (heap), blinkHeapGrowth 2.32 → 2.31 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 38.63 → 38.76 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 124.36 → 123.51 (heap), blinkHeapGrowth -16.5 → -12.37 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 130.22 → 124.51 (heap), blinkHeapGrowth 21.53 → -20.18 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 138.12 → 123.93 (heap), blinkHeapGrowth 25.77 → -18.48 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 245.98 → 246.87 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 245 → 245.52 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 259.86 → 249.13 (heap), blinkHeapGrowth 6.32 → 1.38 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 68.16 → 71.49 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 72.64 → 74.5 (heap), blinkHeapGrowth 0.74 → 0.66 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), jsHeapGrowth 82.85 → 70.43 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 260.73 → 256.98 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 259.64 → 261.6 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 257.74 → 259.36 (heap), blinkHeapGrowth -2.87 → 1.2 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.42 → 38.34 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 160.49 → 161.66 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 157.76 → 157.65 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 142.51 → 161.33 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 104.44 → 103.77 (heap), blinkHeapGrowth 17.67 → 17.66 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 104.91 → 104.23 (heap), blinkHeapGrowth 17.57 → 17.55 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 97.01 → 103.44 (heap), blinkHeapGrowth 17.41 → 17.56 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 108.76 → 110.55 (heap), blinkHeapGrowth -12.78 → -12.71 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 111.06 → 110.36 (heap), blinkHeapGrowth -12.2 → 12.6 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 102.23 → 111.7 (heap), blinkHeapGrowth 12.72 → 12.61 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 138.19 → 142.88 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 140.43 → 140.68 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 139.52 → 141.15 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 113.92 → 111.96 (heap), blinkHeapGrowth 16.37 → 16.36 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 109.55 → 112.53 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 101.45 → 111.11 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 124.16 → 123.56 (heap), blinkHeapGrowth 12.29 → 11.82 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 123.03 → 123.43 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 107.06 → 124.67 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 101.04 → 101.18 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 100.99 → 100.42 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 90.12 → 102.08 (heap)

Δ = today / build − 1.
