# survey-library · survey-js-ui · 15.12.2026 01:11 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49435951165

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 351 | +1% | −1% | −11% |
| complexLogic/answer/first | 142 | −1% | −7% | 🟢 **−39%** |
| complexLogic/answer/type | 267 | +1% | 🟢 **−13%** | 🟢 **−30%** |
| complexLogic/load/paint | 2432 | 0% | 🟢 **−10%** | 🟢 **−15%** |
| expressions/load/paint | 5799 | 0% | 0% | −3% |
| large/load/paint | 535 | 0% | 0% | 🟢 **−11%** |
| manyPages/load/paint | 482 | 0% | +2% | −3% |
| manyPages/pages/locale | 76.8 | +4% | −1% | 0% |
| manyPages/pages/next10 | 327 | +3% | 0% | −1% |
| records-10k/load/paint | 1100 | 0% | 0% | 🟢 **−38%** |
| records-10k/records/add-row@orders | 434 | +1% | +1% | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 248 | 0% | 0% | 🟢 **−17%** |
| records-10k/records/filter-set@orders | 465 | +1% | +1% | −8% |
| records-10k/records/last@orders | 204 | 0% | +1% | 🟢 **−16%** |
| records-10k/records/next@orders | 186 | +2% | +1% | 🟢 **−17%** |
| records-10k/records/sort-header@orders | 212 | +2% | +1% | 🟢 **−17%** |
| records-1k/load/paint | 701 | 0% | +1% | −9% |
| records-1k/records/next@ordersPanel | 52.4 | +8% | −3% | +6% |
| records-plain/records/next@panelsPaged | 88.7 | +1% | +2% | +7% |
| records-plain/records/sort-1@panels30 | 142 | −3% | −1% | +9% |
| records-plain/records/sort-1@panelsPaged | 48.8 | 0% | +1% | +1% |
| records-plain/records/sort-header@orders30 | 89.8 | 0% | +1% | +1% |
| records-plain/records/sort-header@ordersPaged | 44.5 | +2% | −1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 489.44 | 490.37 | 489.4 | 🔴 **267.37** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **341** |
|  | nodeGrowth | 0 | = | = | 🟢 **489** |
|  | jsHeapGrowth | 463.62 | 464.51 | 464.56 | 🟢 **2467.65** |
|  | blinkHeapGrowth | 26.51 | = | 31.03 | 🟢 **315.73** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −7% | −21%..+3% | −13% | −4% | −6% | −18% | −8% | 🔴 |
| complexLogic/answer/type | −13% | −16%..−7% | −11% | −12% | −12% | −9% | −15% | 🟢 |
| complexLogic/load/paint | −10% | −14%..−6% | −8% | −12% | −11% | −8% | −9% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −21%..+3% | −10% | +1% | −11% | −14% | −13% | 🔴 |
| complexLogic/answer/first | −39% | −46%..−31% | −35% | −39% | −43% | −36% | −42% | 🟢 |
| complexLogic/answer/type | −30% | −31%..−29% | −30% | −29% | −29% | −30% | −30% | 🟢 |
| complexLogic/load/paint | −15% | −17%..−12% | −14% | −15% | −13% | −16% | −16% | 🟢 |
| large/load/paint | −11% | −14%..−9% | −10% | −11% | −13% | −10% | −12% | 🟢 |
| records-10k/load/paint | −38% | −38%..−37% | −38% | −38% | −38% | −37% | −37% | 🟢 |
| records-10k/records/add-row@orders | −17% | −21%..−14% | −18% | −14% | −18% | −19% | −18% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −20%..−15% | −18% | −19% | −16% | −19% | −16% | 🟢 |
| records-10k/records/last@orders | −16% | −20%..−14% | −15% | −19% | −16% | −18% | −17% | 🟢 |
| records-10k/records/next@orders | −17% | −21%..−15% | −20% | −17% | −16% | −19% | −18% | 🟢 |
| records-10k/records/sort-header@orders | −17% | −21%..−14% | −19% | −15% | −18% | −17% | −18% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 318.09 → 314.31 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 303.1 → 315.36 (heap), blinkHeapGrowth -2.29 → -2.31 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 340.79 → 316.68 (heap), blinkHeapGrowth -28.76 → -2.31 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 312.88 → 318.08 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 291.97 → 314.03 (heap), blinkHeapGrowth -2.29 → -2.31 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 305.17 → 315.69 (heap), blinkHeapGrowth -23.02 → -2.31 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 38.08 → 38.82 (heap), blinkHeapGrowth 2.36 → 2.46 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 38.38 → 38.67 (heap), blinkHeapGrowth 2.46 → 2.32 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 39.15 → 38.93 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 133.91 → 123.94 (heap), blinkHeapGrowth -20.4 → -18.16 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 129.76 → 127.43 (heap), blinkHeapGrowth -14.87 → -15.52 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 139.44 → 122.75 (heap), blinkHeapGrowth 5.23 → -14.34 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 245.59 → 249.42 (heap)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 245.58 → 246.43 (heap), blinkHeapGrowth 1.4 → 1.88 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 261.04 → 244.98 (heap), blinkHeapGrowth 6.32 → 2 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 68.74 → 69.13 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 67.69 → 66.58 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), jsHeapGrowth 85 → 69.9 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 258.62 → 257.98 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 260.82 → 260.12 (heap), blinkHeapGrowth 1.45 → 1.2 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 259.04 → 259.73 (heap), blinkHeapGrowth -2.87 → 1.2 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 42.5 → 38.34 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.46 → 38.34 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 157.74 → 158.48 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 158.54 → 158.16 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 145.12 → 158.15 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 105.1 → 105.26 (heap), blinkHeapGrowth 17.66 → 17.67 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 105.19 → 105.34 (heap), blinkHeapGrowth 17.57 → 17.66 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 97.44 → 105.22 (heap), blinkHeapGrowth 17.43 → 17.66 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 128.48 → 128.93 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 130.24 → 126.28 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 117.09 → 128.45 (heap), blinkHeapGrowth 15.4 → 15.39 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 142.34 → 141.91 (heap), blinkHeapGrowth 53.65 → 38.88 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 140.28 → 142.61 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 140.65 → 142.06 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 113.81 → 112.59 (heap), blinkHeapGrowth -11.1 → 16.36 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 110.74 → 111.86 (heap), blinkHeapGrowth -2.08 → 16.47 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 103.05 → 112.01 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 124.74 → 124.1 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 122.78 → 124.14 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 105.6 → 123.93 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 100.48 → 101.32 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 98.76 → 101.18 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 90.05 → 101.72 (heap)

Δ = today / build − 1.
