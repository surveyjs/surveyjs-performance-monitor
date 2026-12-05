# survey-library · survey-js-ui · 05.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47459073022

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 675 | 0% | 🟢 **−12%** | 🟢 **−13%** |
| complexLogic/answer/first | 240 | +1% | 🟢 **−29%** | 🟢 **−31%** |
| complexLogic/answer/type | 327 | +2% | 🟢 **−17%** | 🟢 **−15%** |
| complexLogic/load/paint | 1477 | 0% | −6% | −4% |
| expressions/load/paint | 3704 | 0% | 0% | −4% |
| large/load/paint | 544 | 0% | 0% | 🟢 **−10%** |
| manyPages/load/paint | 471 | 0% | +1% | −2% |
| manyPages/pages/locale | 92.1 | +1% | +2% | 🟢 **−14%** |
| manyPages/pages/next10 | 224 | +3% | −1% | +2% |
| records-10k/load/paint | 1232 | 0% | −7% | 🟢 **−33%** |
| records-10k/records/add-row@orders | 289 | −1% | −4% | 0% |
| records-10k/records/edit-cell@orders | 287 | +1% | −3% | 🟢 **−12%** |
| records-10k/records/filter-set@orders | 819 | +2% | 0% | −8% |
| records-10k/records/last@orders | 425 | 0% | 0% | 🟢 **−50%** |
| records-10k/records/next@orders | 331 | −1% | −1% | 🟢 **−53%** |
| records-10k/records/sort-header@orders | 246 | 0% | −4% | 🟢 **−54%** |
| records-1k/load/paint | 984 | 0% | −2% | 🟢 **−12%** |
| records-1k/records/next@ordersPanel | 89.6 | 0% | +2% | 🟢 **−73%** |
| records-plain/records/next@panelsPaged | 56.2 | −1% | +3% | 🟢 **−71%** |
| records-plain/records/sort-1@panels30 | 101 | 0% | −1% | 🟢 **−79%** |
| records-plain/records/sort-1@panelsPaged | 89.7 | +1% | +1% | 🟢 **−66%** |
| records-plain/records/sort-header@orders30 | 96.7 | 0% | −1% | 🟢 **−74%** |
| records-plain/records/sort-header@ordersPaged | 44.3 | −2% | +3% | 🟢 **−68%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | jsHeapGrowth | 70.88 | 71.74 | 72.99 | 🟢 **130.74** |
| records-10k/records/last@orders | jsHeapGrowth | 490.35 | 488.11 | 481.9 | 🔴 **267.29** |
|  | blinkHeapGrowth | 38.25 | 38.25 | = | 🔴 **-2.26** |
| records-10k/records/next@orders | jsHeapGrowth | 161.32 | 161.55 | 155.77 | 🟢 **263.35** |
|  | blinkHeapGrowth | 31.39 | = | = | 🔴 **-2.36** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 464.41 | 463.52 | 462.43 | 🔴 **202.65** |
|  | blinkHeapGrowth | 30.27 | = | 30.63 | 🔴 **-1.96** |
| records-1k/records/next@ordersPanel | jsHeapGrowth | 127.83 | 127.88 | 119.88 | 🟢 **222.16** |
|  | blinkHeapGrowth | 61.65 | 60.12 | 61.85 | 🔴 **5.14** |
| records-plain/records/next@panelsPaged | jsHeapGrowth | 111.69 | 110.86 | 108.44 | 🟢 **220.63** |
| records-plain/records/sort-1@panels30 | jsHeapGrowth | 120.46 | 120.24 | 115.91 | 🟢 **201.37** |
|  | blinkHeapGrowth | 43.3 | = | = | 🔴 **-1.97** |
| records-plain/records/sort-1@panelsPaged | jsHeapGrowth | 127.72 | 127.65 | 126.44 | 🟢 **222.25** |
| records-plain/records/sort-header@orders30 | jsHeapGrowth | 122.73 | 122.35 | 120.58 | 🟢 **256.47** |
|  | blinkHeapGrowth | 27.19 | = | = | 🟢 **68.22** |
| records-plain/records/sort-header@ordersPaged | jsHeapGrowth | 98.36 | 98.92 | 97.78 | 🟢 **189.1** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−11% | −12% | −13% | −13% | −12% | −13% | 🟢 |
| complexLogic/answer/first | −29% | −32%..−27% | −31% | −29% | −29% | −28% | −30% | 🟢 |
| complexLogic/answer/type | −17% | −21%..−14% | −16% | −16% | −20% | −16% | −18% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −14%..−13% | −13% | −13% | −13% | −13% | −13% | 🟢 |
| complexLogic/answer/first | −31% | −34%..−28% | −31% | −32% | −31% | −29% | −30% | 🟢 |
| complexLogic/answer/type | −15% | −21%..−9% | −11% | −14% | −19% | −17% | −16% | 🟢 |
| large/load/paint | −10% | −11%..−9% | −11% | −10% | −10% | −10% | −11% | 🟢 |
| manyPages/pages/locale | −14% | −19%..−9% | −15% | −10% | −14% | −13% | −17% | 🟢 |
| records-10k/load/paint | −33% | −34%..−32% | −34% | −33% | −33% | −32% | −33% | 🟢 |
| records-10k/records/edit-cell@orders | −12% | −15%..−6% | −10% | −8% | −10% | −12% | −14% | 🟢 |
| records-10k/records/last@orders | −50% | −51%..−50% | −50% | −50% | −50% | −50% | −50% | 🟢 |
| records-10k/records/next@orders | −53% | −54%..−51% | −52% | −53% | −54% | −52% | −52% | 🟢 |
| records-10k/records/sort-header@orders | −54% | −56%..−53% | −55% | −55% | −54% | −55% | −53% | 🟢 |
| records-1k/load/paint | −12% | −13%..−11% | −12% | −13% | −12% | −13% | −13% | 🟢 |
| records-1k/records/next@ordersPanel | −73% | −74%..−72% | −73% | −72% | −73% | −73% | −73% | 🟢 |
| records-plain/records/next@panelsPaged | −71% | −73%..−68% | −70% | −71% | −70% | −70% | −73% | 🟢 |
| records-plain/records/sort-1@panels30 | −79% | −79%..−78% | −78% | −79% | −79% | −79% | −79% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −66% | −67%..−65% | −66% | −66% | −66% | −66% | −67% | 🟢 |
| records-plain/records/sort-header@orders30 | −74% | −75%..−73% | −75% | −74% | −74% | −74% | −75% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −68% | −69%..−68% | −68% | −69% | −68% | −69% | −69% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 303.19 → 303.43 (heap), blinkHeapGrowth -8.37 → 11.83 (heap)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 291.71 → 303.28 (heap), blinkHeapGrowth -2.32 → 12.05 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 313.42 → 303.1 (heap), blinkHeapGrowth -2.18 → 11.83 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 296.19 → 297.48 (heap), blinkHeapGrowth -24.06 → 4.39 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 336.1 → 296.7 (heap), blinkHeapGrowth -26.95 → -2.29 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 258.43 → 298.12 (heap), blinkHeapGrowth -2.15 → -2.29 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 16 → 5 (render)
- manyPages/pages/locale (1D): jsHeapGrowth 38.96 → 38.57 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 38.49 → 38.54 (heap), blinkHeapGrowth 2.42 → 2.46 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 51.79 → 38.61 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 113.78 → 114.5 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 114.29 → 116.05 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 114.92 → 113.03 (heap), blinkHeapGrowth -0.1 → -0.09 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 240.67 → 237.93 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 242.35 → 240.39 (heap), blinkHeapGrowth 2.25 → 1.76 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 256.12 → 241.36 (heap), blinkHeapGrowth 0.57 → 1.76 (heap)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), blinkHeapGrowth 8.09 → 0.66 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 258.68 → 258.53 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 261.94 → 259.32 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 254.7 → 259.42 (heap), blinkHeapGrowth -2.86 → -3 (heap)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 89 → 1 (render), recalcStyleCount 89 → 1 (render)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 61 → 1 (render), recalcStyleCount 61 → 1 (render), blinkHeapGrowth 4.2 → 12.82 (heap)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 183 → 1 (render), recalcStyleCount 183 → 1 (render)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 63 → 1 (render), recalcStyleCount 63 → 1 (render), blinkHeapGrowth 5.13 → 19.83 (heap)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (1D): blinkHeapGrowth 9.86 → 9.57 (heap)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work), blinkHeapGrowth 0.42 → 9.57 (heap)

Δ = today / build − 1.
