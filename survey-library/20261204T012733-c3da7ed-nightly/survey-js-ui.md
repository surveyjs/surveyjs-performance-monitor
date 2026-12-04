# survey-library · survey-js-ui · 04.12.2026 01:27 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47243594995

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 610 | 0% | 🟢 **−12%** | 🟢 **−14%** |
| complexLogic/answer/first | 164 | +1% | 🟢 **−30%** | 🟢 **−30%** |
| complexLogic/answer/type | 498 | −2% | 🟢 **−15%** | 🟢 **−14%** |
| complexLogic/load/paint | 1444 | −1% | −7% | −4% |
| expressions/load/paint | 3593 | −1% | −1% | −5% |
| large/load/paint | 955 | +1% | 0% | 🟢 **−9%** |
| manyPages/load/paint | 473 | −1% | +3% | 0% |
| manyPages/pages/locale | 70.3 | −3% | −2% | −14% |
| manyPages/pages/next10 | 341 | +1% | 0% | +5% |
| records-10k/load/paint | 1327 | −8% | −7% | 🟢 **−27%** |
| records-10k/records/add-row@orders | 278 | +4% | −4% | −2% |
| records-10k/records/edit-cell@orders | 316 | +3% | −6% | 🟢 **−12%** |
| records-10k/records/filter-set@orders | 624 | −1% | 0% | −6% |
| records-10k/records/last@orders | 272 | −1% | +1% | 🟢 **−51%** |
| records-10k/records/next@orders | 434 | −2% | −3% | 🟢 **−52%** |
| records-10k/records/sort-header@orders | 346 | −2% | −1% | 🟢 **−49%** |
| records-1k/load/paint | 999 | −2% | −1% | 🟢 **−13%** |
| records-1k/records/next@ordersPanel | 67.5 | −2% | −7% | 🟢 **−74%** |
| records-plain/records/next@panelsPaged | 65.1 | +3% | +4% | 🟢 **−68%** |
| records-plain/records/sort-1@panels30 | 104 | +1% | −1% | 🟢 **−78%** |
| records-plain/records/sort-1@panelsPaged | 48.5 | −1% | 0% | 🟢 **−72%** |
| records-plain/records/sort-header@orders30 | 97.2 | +1% | −1% | 🟢 **−74%** |
| records-plain/records/sort-header@ordersPaged | 50.4 | −2% | +1% | 🟢 **−66%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | jsHeapGrowth | 73.09 | 71.54 | 73.33 | 🟢 **130.35** |
| records-10k/records/last@orders | jsHeapGrowth | 493.16 | 484.05 | 480.63 | 🔴 **267.5** |
| records-10k/records/next@orders | jsHeapGrowth | 161.06 | 156.21 | 156.89 | 🟢 **260.94** |
|  | blinkHeapGrowth | 27.18 | = | = | 🔴 **-2.36** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 464.32 | 462.29 | 463.91 | 🔴 **202.5** |
|  | blinkHeapGrowth | 26.46 | = | = | 🔴 **-1.58** |
| records-1k/records/next@ordersPanel | jsHeapGrowth | 104.58 | 101.41 | 108.54 | 🟢 **222.45** |
| records-plain/records/next@panelsPaged | jsHeapGrowth | 111.5 | 104.64 | 108.96 | 🟢 **220.34** |
| records-plain/records/sort-1@panels30 | jsHeapGrowth | 120.31 | 112.78 | 116.97 | 🟢 **202.17** |
|  | blinkHeapGrowth | 43.3 | = | = | 🔴 **-2.13** |
| records-plain/records/sort-1@panelsPaged | jsHeapGrowth | 110.54 | 108.81 | 109.28 | 🟢 **225.06** |
| records-plain/records/sort-header@orders30 | jsHeapGrowth | 118.65 | 120.69 | 120.04 | 🟢 **256.33** |
|  | blinkHeapGrowth | 27.19 | = | = | 🟢 **59.65** |
| records-plain/records/sort-header@ordersPaged | jsHeapGrowth | 98.57 | 95.54 | 99.04 | 🟢 **187.29** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −14%..−11% | −11% | −12% | −13% | −13% | −13% | 🟢 |
| complexLogic/answer/first | −30% | −42%..−14% | −20% | −27% | −27% | −37% | −33% | 🟢 |
| complexLogic/answer/type | −15% | −19%..−12% | −16% | −13% | −17% | −14% | −16% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −15%..−14% | −14% | −14% | −15% | −14% | −14% | 🟢 |
| complexLogic/answer/first | −30% | −34%..−27% | −30% | −33% | −30% | −30% | −29% | 🟢 |
| complexLogic/answer/type | −14% | −17%..−10% | −15% | −15% | −10% | −14% | −14% | 🟢 |
| large/load/paint | −9% | −12%..−7% | −11% | −8% | −9% | −10% | −10% | 🟢 |
| manyPages/pages/locale | −14% | −19%..−9% | −16% | −11% | −12% | −16% | −15% | 🔴 |
| records-10k/load/paint | −27% | −32%..−23% | −28% | −27% | −29% | −30% | −25% | 🟢 |
| records-10k/records/edit-cell@orders | −12% | −18%..−2% | −8% | −13% | −5% | −14% | −12% | 🟢 |
| records-10k/records/last@orders | −51% | −54%..−49% | −52% | −52% | −50% | −51% | −52% | 🟢 |
| records-10k/records/next@orders | −52% | −54%..−49% | −51% | −49% | −52% | −53% | −52% | 🟢 |
| records-10k/records/sort-header@orders | −49% | −50%..−48% | −50% | −49% | −50% | −50% | −49% | 🟢 |
| records-1k/load/paint | −13% | −15%..−11% | −14% | −12% | −12% | −12% | −14% | 🟢 |
| records-1k/records/next@ordersPanel | −74% | −75%..−72% | −74% | −75% | −74% | −74% | −72% | 🟢 |
| records-plain/records/next@panelsPaged | −68% | −69%..−67% | −68% | −69% | −68% | −68% | −69% | 🟢 |
| records-plain/records/sort-1@panels30 | −78% | −80%..−75% | −78% | −77% | −78% | −76% | −80% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −72% | −73%..−71% | −72% | −72% | −72% | −72% | −72% | 🟢 |
| records-plain/records/sort-header@orders30 | −74% | −75%..−74% | −74% | −74% | −75% | −74% | −74% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −66% | −67%..−65% | −66% | −66% | −67% | −65% | −66% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 21 → 6 (render), recalcStyleCount 21 → 6 (render)
- complexLogic/answer/first (1D): jsHeapGrowth 325.8 → 301.85 (heap)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 296.98 → 307.52 (heap), blinkHeapGrowth -7.55 → 11.95 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 310.65 → 303.94 (heap), blinkHeapGrowth -30.69 → -2.29 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 292.11 → 297.49 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 338.17 → 296.82 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 263.08 → 297.41 (heap), blinkHeapGrowth -2.15 → -2.29 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 15 → 5 (render), recalcStyleCount 16 → 5 (render)
- manyPages/pages/locale (1D): blinkHeapGrowth 2.32 → 2.31 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 38.32 → 38.7 (heap), blinkHeapGrowth 2.46 → 2.32 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 51.78 → 38.6 (heap), blinkHeapGrowth 2.46 → 2.32 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 128.55 → 129.94 (heap), blinkHeapGrowth -15.69 → -18.32 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 129.88 → 129.07 (heap), blinkHeapGrowth -16.85 → -21.23 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 137.66 → 129.62 (heap), blinkHeapGrowth -2.67 → -16.28 (heap)
- records-10k/load/paint (1D): expressionRuns 80912 → 60922 (work)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/add-row@orders (1D): expressionRuns 20529 → 20129 (work), jsHeapGrowth 244.33 → 245.37 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), jsHeapGrowth 243.06 → 243.2 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 257.58 → 243.8 (heap), blinkHeapGrowth 0.57 → 1.76 (heap)
- records-10k/records/edit-cell@orders (1D): expressionRuns 20784 → 20184 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), layoutCount 2 → 1 (render), recalcStyleCount 2 → 1 (render), blinkHeapGrowth 8.09 → 0.66 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 257.08 → 260.07 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 261.32 → 257.63 (heap), blinkHeapGrowth -2.76 → -3.01 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 258.84 → 258.59 (heap), blinkHeapGrowth -2.87 → -3.01 (heap)
- records-10k/records/last@orders (1D): blinkHeapGrowth 32.75 → -5.76 (heap)
- records-10k/records/last@orders (7D): blinkHeapGrowth 37.78 → -0.73 (heap)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work), blinkHeapGrowth -2.27 → 42.1 (heap)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (1D): expressionRuns 8912 → 6922 (work)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-1k/records/next@ordersPanel (7D): blinkHeapGrowth 40.61 → 17.9 (heap)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work), layoutCount 84 → 1 (render), recalcStyleCount 84 → 1 (render), blinkHeapGrowth 3.79 → 17.9 (heap)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 61 → 1 (render), recalcStyleCount 61 → 1 (render), blinkHeapGrowth 4.34 → 13.05 (heap)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work), layoutCount 183 → 1 (render), recalcStyleCount 183 → 1 (render)
- records-plain/records/sort-1@panelsPaged (1D): blinkHeapGrowth 16.58 → 16.45 (heap)
- records-plain/records/sort-1@panelsPaged (7D): blinkHeapGrowth 16.58 → 16.59 (heap)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work), layoutCount 108 → 1 (render), recalcStyleCount 108 → 1 (render), blinkHeapGrowth 3.36 → 16.59 (heap)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (1D): blinkHeapGrowth -17.17 → -19.21 (heap)
- records-plain/records/sort-header@ordersPaged (7D): blinkHeapGrowth -18.36 → -16.9 (heap)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work), blinkHeapGrowth 0.42 → -19.46 (heap)

Δ = today / build − 1.
