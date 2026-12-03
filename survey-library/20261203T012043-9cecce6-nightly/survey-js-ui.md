# survey-library · survey-js-ui · 03.12.2026 01:20 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47010723395

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 661 | 0% | 🟢 **−13%** | 🟢 **−14%** |
| complexLogic/answer/first | 261 | +2% | 🟢 **−31%** | 🟢 **−31%** |
| complexLogic/answer/type | 322 | 0% | 🟢 **−18%** | −15% |
| complexLogic/load/paint | 1533 | 0% | −5% | −2% |
| expressions/load/paint | 5956 | 0% | −4% | −4% |
| large/load/paint | 1025 | 0% | −4% | −8% |
| manyPages/load/paint | 486 | −1% | 0% | +1% |
| manyPages/pages/locale | 60.4 | +1% | +3% | −18% |
| manyPages/pages/next10 | 230 | +1% | +1% | 0% |
| records-10k/load/paint | 1297 | +1% | +2% | 🟢 **−27%** |
| records-10k/records/add-row@orders | 451 | +4% | −3% | −5% |
| records-10k/records/edit-cell@orders | 384 | 0% | −5% | 🟢 **−12%** |
| records-10k/records/filter-set@orders | 740 | 0% | +2% | −8% |
| records-10k/records/last@orders | 261 | 0% | +3% | 🟢 **−53%** |
| records-10k/records/next@orders | 242 | −1% | +4% | 🟢 **−56%** |
| records-10k/records/sort-header@orders | 258 | +1% | +2% | 🟢 **−54%** |
| records-1k/load/paint | 964 | 0% | −1% | 🟢 **−11%** |
| records-1k/records/next@ordersPanel | 68.4 | −2% | −2% | 🟢 **−75%** |
| records-plain/records/next@panelsPaged | 84.7 | −1% | +1% | 🟢 **−70%** |
| records-plain/records/sort-1@panels30 | 99.8 | −1% | −3% | 🟢 **−80%** |
| records-plain/records/sort-1@panelsPaged | 48.9 | 0% | 0% | 🟢 **−74%** |
| records-plain/records/sort-header@orders30 | 95.2 | −4% | −2% | 🟢 **−75%** |
| records-plain/records/sort-header@ordersPaged | 84.6 | 0% | −1% | 🟢 **−64%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -2.29 | = | 🔴 **-24.78** | -2.15 |
| records-10k/records/add-row@orders | listenerGrowth | 0 | = | = | 🟢 **5983** |
|  | nodeGrowth | 0 | = | = | 🟢 **10417** |
|  | jsHeapGrowth | 244.08 | 244.36 | 239.98 | 🟢 **26038.81** |
|  | blinkHeapGrowth | 1.39 | 1.75 | 1.52 | 🟢 **5977.95** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 72.58 | 73 | 72.17 | 🟢 **130.38** |
| records-10k/records/filter-set@orders | listenerGrowth | 0 | = | = | 🟢 **4200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 257.66 | 257.9 | 262.13 | 🟢 **17380.32** |
|  | blinkHeapGrowth | -3 | -3 | -2.75 | 🟢 **4099.5** |
| records-10k/records/last@orders | listenerGrowth | 0 | = | = | 🟢 **4000** |
|  | nodeGrowth | 0 | = | = | 🟢 **6934** |
|  | jsHeapGrowth | 483.27 | 482.7 | 482.65 | 🟢 **17280.39** |
|  | blinkHeapGrowth | 39.67 | 37.69 | 37.23 | 🟢 **3987.53** |
| records-10k/records/next@orders | listenerGrowth | 0 | = | = | 🟢 **4200** |
|  | nodeGrowth | 0 | = | = | 🟢 **7162** |
|  | jsHeapGrowth | 155.88 | 156.68 | 154.5 | 🟢 **17469.57** |
|  | blinkHeapGrowth | 31.39 | = | = | 🟢 **4085.84** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **5992** |
|  | nodeGrowth | 0 | = | = | 🟢 **10392** |
|  | jsHeapGrowth | 462.08 | 462.11 | 463.26 | 🟢 **25699.59** |
|  | blinkHeapGrowth | 30.3 | 30.63 | = | 🟢 **5977.5** |
| records-1k/records/next@ordersPanel | listenerGrowth | 0 | = | = | 🟢 **2440** |
|  | nodeGrowth | 0 | = | = | 🟢 **4878** |
|  | jsHeapGrowth | 110.65 | 111.67 | 106.57 | 🟢 **11218.75** |
|  | blinkHeapGrowth | 21.2 | 21.21 | 41.21 | 🟢 **2547.8** |
| records-plain/records/next@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **2460** |
|  | nodeGrowth | 0 | = | = | 🟢 **5010** |
|  | jsHeapGrowth | 122.01 | 121.25 | 118.93 | 🟢 **7392.08** |
|  | blinkHeapGrowth | 15.39 | = | = | 🟢 **2424.32** |
| records-plain/records/sort-1@panels30 | listenerGrowth | 0 | = | = | 🟢 **7380** |
|  | nodeGrowth | 0 | = | = | 🟢 **15044** |
|  | jsHeapGrowth | 111.73 | 112.31 | 117.33 | 🟢 **21577.43** |
|  | blinkHeapGrowth | 43.3 | = | = | 🟢 **7045.91** |
| records-plain/records/sort-1@panelsPaged | listenerGrowth | 0 | = | = | 🟢 **2460** |
|  | nodeGrowth | 0 | = | = | 🟢 **5012** |
|  | jsHeapGrowth | 109.72 | 108.65 | 105.9 | 🟢 **7325.31** |
|  | blinkHeapGrowth | 16.58 | 16.48 | = | 🟢 **2350.04** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **5640** |
|  | nodeGrowth | 0 | = | = | 🟢 **9984** |
|  | jsHeapGrowth | 118.64 | 120.41 | 115.26 | 🟢 **13115.97** |
|  | blinkHeapGrowth | 27.19 | = | = | 🟢 **5298.57** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **1880** |
|  | nodeGrowth | 0 | = | = | 🟢 **3330** |
|  | jsHeapGrowth | 95.26 | 97.25 | 95.86 | 🟢 **4508.04** |
|  | blinkHeapGrowth | 10.09 | = | = | 🟢 **1767.17** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −15%..−12% | −14% | −13% | −14% | −12% | −14% | 🟢 |
| complexLogic/answer/first | −31% | −39%..−25% | −36% | −31% | −28% | −31% | −34% | 🟢 |
| complexLogic/answer/type | −18% | −26%..−12% | −17% | −15% | −18% | −23% | −23% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −17%..−12% | −13% | −13% | −14% | −16% | −15% | 🟢 |
| complexLogic/answer/first | −31% | −36%..−26% | −35% | −32% | −32% | −28% | −30% | 🟢 |
| complexLogic/answer/type | −15% | −27%..−1% | −6% | −15% | −12% | −21% | −20% | 🔴 |
| manyPages/pages/locale | −18% | −25%..−9% | −23% | −12% | −17% | −17% | −19% | 🔴 |
| records-10k/load/paint | −27% | −29%..−25% | −26% | −26% | −26% | −28% | −27% | 🟢 |
| records-10k/records/edit-cell@orders | −12% | −17%..−6% | −7% | −10% | −13% | −13% | −14% | 🟢 |
| records-10k/records/last@orders | −53% | −55%..−52% | −52% | −53% | −54% | −53% | −54% | 🟢 |
| records-10k/records/next@orders | −56% | −58%..−56% | −57% | −56% | −56% | −57% | −57% | 🟢 |
| records-10k/records/sort-header@orders | −54% | −55%..−53% | −53% | −54% | −54% | −54% | −54% | 🟢 |
| records-1k/load/paint | −11% | −14%..−8% | −11% | −10% | −13% | −10% | −9% | 🟢 |
| records-1k/records/next@ordersPanel | −75% | −77%..−73% | −76% | −74% | −74% | −76% | −75% | 🟢 |
| records-plain/records/next@panelsPaged | −70% | −71%..−69% | −70% | −70% | −70% | −70% | −70% | 🟢 |
| records-plain/records/sort-1@panels30 | −80% | −81%..−79% | −81% | −80% | −80% | −80% | −80% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −74% | −75%..−72% | −74% | −75% | −74% | −74% | −73% | 🟢 |
| records-plain/records/sort-header@orders30 | −75% | −76%..−74% | −75% | −74% | −75% | −75% | −75% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −64% | −66%..−62% | −63% | −66% | −64% | −64% | −64% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 325.94 → 325.63 (heap), blinkHeapGrowth 32.12 → 32.44 (heap)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 316.82 → 327.91 (heap), blinkHeapGrowth -2.32 → -2.29 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 322.93 → 325.8 (heap), blinkHeapGrowth -2.18 → -2.29 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 293.12 → 294.42 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 290.24 → 294.32 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 259.05 → 293.25 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 16 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 37.91 → 38.68 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 39.51 → 38.3 (heap), blinkHeapGrowth 2.46 → 2.32 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 50.75 → 38.06 (heap), blinkHeapGrowth 2.46 → 2.32 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 115.54 → 115.16 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 116.03 → 115.91 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 126.23 → 116.12 (heap), blinkHeapGrowth 0.66 → 0.7 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 80912 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 80912 (work)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work), layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), blinkHeapGrowth 8.09 → 0.66 (heap)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 8912 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 8912 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 61 → 1 (render), recalcStyleCount 61 → 1 (render)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 61 → 1 (render), recalcStyleCount 61 → 1 (render)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 183 → 1 (render), recalcStyleCount 183 → 1 (render)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 63 → 1 (render), recalcStyleCount 63 → 1 (render)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
