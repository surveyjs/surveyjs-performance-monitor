# survey-library · survey-js-ui · 13.12.2026 01:13 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49049899555

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 352 | = today | −1% | 🟢 **−12%** |
| complexLogic/answer/first | 127 | = today | −8% | 🟢 **−38%** |
| complexLogic/answer/type | 445 | = today | 🟢 **−12%** | 🟢 **−23%** |
| complexLogic/load/paint | 2395 | = today | 🟢 **−10%** | 🟢 **−15%** |
| expressions/load/paint | 3798 | = today | +1% | −3% |
| large/load/paint | 555 | = today | 0% | 🟢 **−9%** |
| manyPages/load/paint | 478 | = today | +2% | −2% |
| manyPages/pages/locale | 90.6 | = today | 0% | −1% |
| manyPages/pages/next10 | 228 | = today | −1% | −4% |
| records-10k/load/paint | 1130 | = today | 🟢 **−9%** | 🟢 **−34%** |
| records-10k/records/add-row@orders | 240 | = today | 🟢 **−16%** | 🟢 **−19%** |
| records-10k/records/edit-cell@orders | 254 | = today | 🟢 **−15%** | 🟢 **−17%** |
| records-10k/records/filter-set@orders | 601 | = today | −7% | −8% |
| records-10k/records/last@orders | 301 | = today | 🟢 **−17%** | 🟢 **−13%** |
| records-10k/records/next@orders | 197 | = today | 🟢 **−19%** | 🟢 **−16%** |
| records-10k/records/sort-header@orders | 285 | = today | 🟢 **−19%** | 🟢 **−18%** |
| records-1k/load/paint | 701 | = today | −2% | −8% |
| records-1k/records/next@ordersPanel | 91.5 | = today | +2% | +6% |
| records-plain/records/next@panelsPaged | 88 | = today | −1% | +6% |
| records-plain/records/sort-1@panels30 | 117 | = today | 0% | +1% |
| records-plain/records/sort-1@panelsPaged | 84.3 | = today | +2% | +4% |
| records-plain/records/sort-header@orders30 | 130 | = today | 0% | −1% |
| records-plain/records/sort-header@ordersPaged | 53.3 | = today | −4% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/last@orders | jsHeapGrowth | 489.23 | — | 491.51 | 🔴 **265.4** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | — | = | 🟢 **341** |
|  | nodeGrowth | 0 | — | = | 🟢 **489** |
|  | jsHeapGrowth | 462.275 | — | 464.96 | 🟢 **2437.85** |
|  | blinkHeapGrowth | 26.51 | — | 26.46 | 🟢 **311.7** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −12% | −17%..−8% | −15% | −10% | −11% | −14% | −12% | 🟢 |
| complexLogic/load/paint | −10% | −11%..−7% | −9% | −9% | −11% | −9% | −8% | 🟢 |
| records-10k/load/paint | −9% | −10%..−9% | −9% | −9% | −9% | −9% | −10% | 🟢 |
| records-10k/records/add-row@orders | −16% | −20%..−12% | −16% | −13% | −17% | −16% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −15% | −24%..−6% | −11% | −22% | −12% | −16% | −16% | 🟢 |
| records-10k/records/last@orders | −17% | −21%..−12% | −13% | −18% | −17% | −18% | −17% | 🟢 |
| records-10k/records/next@orders | −19% | −28%..−11% | −20% | −18% | −26% | −16% | −20% | 🟢 |
| records-10k/records/sort-header@orders | −19% | −23%..−16% | −19% | −20% | −20% | −21% | −16% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−10% | −12% | −14% | −12% | −11% | −11% | 🟢 |
| complexLogic/answer/first | −38% | −41%..−35% | −37% | −39% | −36% | −38% | −39% | 🟢 |
| complexLogic/answer/type | −23% | −28%..−19% | −23% | −21% | −27% | −25% | −23% | 🟢 |
| complexLogic/load/paint | −15% | −17%..−13% | −15% | −15% | −16% | −14% | −14% | 🟢 |
| large/load/paint | −9% | −12%..−8% | −8% | −11% | −10% | −10% | −10% | 🟢 |
| records-10k/load/paint | −34% | −35%..−34% | −34% | −34% | −35% | −34% | −34% | 🟢 |
| records-10k/records/add-row@orders | −19% | −22%..−16% | −21% | −19% | −18% | −17% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −21%..−14% | −19% | −15% | −17% | −19% | −17% | 🟢 |
| records-10k/records/last@orders | −13% | −18%..−9% | −15% | −11% | −14% | −12% | −16% | 🟢 |
| records-10k/records/next@orders | −16% | −18%..−13% | −14% | −15% | −17% | −17% | −15% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −21%..−16% | −17% | −18% | −19% | −19% | −21% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (7D): jsHeapGrowth 305.48 → 318.92 (heap), blinkHeapGrowth -2.29 → -2.31 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 338.9 → 317.97 (heap), blinkHeapGrowth -2.15 → -2.31 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 294.67 → 316.03 (heap), blinkHeapGrowth -2.29 → 2.44 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 305.44 → 316.65 (heap), blinkHeapGrowth -2.15 → 2.01 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 15 → 5 (render)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 38.77 → 38.36 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 118.04 → 116.14 (heap), blinkHeapGrowth 0.67 → 0.66 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 119.55 → 116.36 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 238.4 → 246.95 (heap), blinkHeapGrowth 1.76 → 1.74 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 259.49 → 248.35 (heap), blinkHeapGrowth 1.9 → 1.74 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 69.82 → 69.93 (heap), blinkHeapGrowth 0.66 → 0.74 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), jsHeapGrowth 85.2 → 71.66 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 258.72 → 256.8 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 254.25 → 256.99 (heap), blinkHeapGrowth -2.86 → -3.01 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 42.46 → 38.3 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.46 → 38.3 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 163.22 → 158.06 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 145.5 → 158.03 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 126.8 → 125.67 (heap), blinkHeapGrowth 61.59 → 60.23 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 112.84 → 125.87 (heap), blinkHeapGrowth 46.95 → 61.33 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 126.25 → 130.43 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 113.95 → 131.12 (heap), blinkHeapGrowth 15.4 → 15.39 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 120.74 → 122.52 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 118.67 → 120.76 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 110.68 → 113.87 (heap), blinkHeapGrowth 16.81 → 16.82 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 103.78 → 112.23 (heap), blinkHeapGrowth 16.82 → 16.81 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 141.57 → 144.35 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 123.98 → 143.73 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 97.26 → 101.88 (heap), blinkHeapGrowth -19.2 → -12.23 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 91.74 → 100.7 (heap), blinkHeapGrowth -18.23 → -18.9 (heap)

Δ = today / build − 1.
