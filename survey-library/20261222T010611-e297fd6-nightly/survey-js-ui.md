# survey-library · survey-js-ui · 22.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50941357007

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 516 | 0% | +1% | 🟢 **−12%** |
| complexLogic/answer/first | 181 | 0% | −2% | 🟢 **−39%** |
| complexLogic/answer/type | 273 | +3% | 0% | 🟢 **−33%** |
| complexLogic/load/paint | 1248 | 0% | −1% | 🟢 **−17%** |
| expressions/load/paint | 3719 | 0% | 0% | −6% |
| large/load/paint | 542 | +1% | 0% | −4% |
| manyPages/load/paint | 473 | 0% | +1% | +1% |
| manyPages/pages/locale | 89.4 | 0% | 0% | −1% |
| manyPages/pages/next10 | 374 | 0% | −2% | −1% |
| records-10k/load/paint | 1082 | +1% | −2% | 🟢 **−16%** |
| records-10k/records/add-row@orders | 230 | +2% | −5% | 🟢 **−19%** |
| records-10k/records/edit-cell@orders | 380 | +1% | −5% | 🟢 **−20%** |
| records-10k/records/filter-set@orders | 553 | −1% | −6% | 🟢 **−12%** |
| records-10k/records/last@orders | 181 | +4% | −8% | 🟢 **−22%** |
| records-10k/records/next@orders | 179 | +2% | −9% | 🟢 **−23%** |
| records-10k/records/sort-header@orders | 194 | 0% | −6% | 🟢 **−22%** |
| records-1k/load/paint | 680 | 0% | −5% | −9% |
| records-1k/records/next@ordersPanel | 47.6 | −4% | −1% | 0% |
| records-plain/records/next@panelsPaged | 48.5 | +1% | +3% | +5% |
| records-plain/records/sort-1@panels30 | 143 | +2% | −4% | −2% |
| records-plain/records/sort-1@panelsPaged | 72.7 | −4% | 0% | +3% |
| records-plain/records/sort-header@orders30 | 83.8 | +4% | −13% | 🟢 **−16%** |
| records-plain/records/sort-header@ordersPaged | 41.8 | 0% | −11% | −7% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -2.31 | = | = | 🔴 **-27.03** |
| records-10k/records/edit-cell@orders | blinkHeapGrowth | 0.66 | = | = | 🔴 **-32.18** |
| records-10k/records/last@orders | jsHeapGrowth | 483.34 | 485.49 | 488.28 | 🔴 **279.03** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 464.13 | 464.82 | 463.81 | 🔴 **262.89** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −13% | −19%..−3% | −14% | −5% | −15% | −10% | −11% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −15%..−9% | −12% | −11% | −10% | −12% | −13% | 🟢 |
| complexLogic/answer/first | −39% | −42%..−37% | −41% | −41% | −38% | −39% | −39% | 🟢 |
| complexLogic/answer/type | −33% | −36%..−27% | −31% | −33% | −28% | −34% | −33% | 🟢 |
| complexLogic/load/paint | −17% | −19%..−16% | −18% | −17% | −17% | −18% | −17% | 🟢 |
| records-10k/load/paint | −16% | −18%..−15% | −17% | −17% | −17% | −16% | −16% | 🟢 |
| records-10k/records/add-row@orders | −19% | −22%..−17% | −21% | −19% | −18% | −20% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −22%..−17% | −20% | −18% | −18% | −20% | −21% | 🟢 |
| records-10k/records/filter-set@orders | −12% | −17%..−10% | −13% | −13% | −12% | −16% | −12% | 🟢 |
| records-10k/records/last@orders | −22% | −25%..−19% | −21% | −21% | −20% | −24% | −23% | 🟢 |
| records-10k/records/next@orders | −23% | −27%..−18% | −25% | −22% | −24% | −24% | −20% | 🟢 |
| records-10k/records/sort-header@orders | −22% | −25%..−19% | −22% | −22% | −22% | −25% | −22% | 🟢 |
| records-plain/records/sort-header@orders30 | −16% | −21%..−10% | −14% | −18% | −14% | −19% | −14% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): jsHeapGrowth 317.67 → 320.14 (heap), blinkHeapGrowth -2.31 → -2.29 (heap)
- complexLogic/answer/first (7D): jsHeapGrowth 316.55 → 320.16 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), jsHeapGrowth 327.32 → 319.67 (heap), blinkHeapGrowth -2.6 → -2.29 (heap)
- complexLogic/answer/type (1D): jsHeapGrowth 317.03 → 313.03 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 312.02 → 315.58 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 297.4 → 313.77 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/locale (1D): jsHeapGrowth 38.93 → 39 (heap)
- manyPages/pages/locale (7D): jsHeapGrowth 38.98 → 38.93 (heap)
- manyPages/pages/locale (30D): jsHeapGrowth 39.35 → 38.66 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 130.21 → 127.88 (heap), blinkHeapGrowth 28.77 → 26.7 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 127.05 → 127.5 (heap), blinkHeapGrowth 23.21 → 22.68 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 131.68 → 129.22 (heap), blinkHeapGrowth 26.24 → 31.77 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (1D): jsHeapGrowth 243.95 → 248.26 (heap)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work), jsHeapGrowth 244.54 → 248.37 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work), jsHeapGrowth 235.76 → 247.42 (heap), blinkHeapGrowth 1.76 → 1.74 (heap)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 79.57 → 78.54 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 73.33 → 76.66 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 72.61 → 79.33 (heap)
- records-10k/records/filter-set@orders (1D): jsHeapGrowth 245.43 → 245.21 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 256.33 → 246.29 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 260.07 → 245.45 (heap)
- records-10k/records/last@orders (30D): blinkHeapGrowth 42.5 → 38.34 (heap)
- records-10k/records/next@orders (1D): jsHeapGrowth 156.78 → 154.27 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 159 → 158.52 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 149.94 → 155.81 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 26.87 → 26.15 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 30.27 → 26.15 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (1D): jsHeapGrowth 101.11 → 100.89 (heap), blinkHeapGrowth 17.49 → 17.45 (heap)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 103.49 → 101.04 (heap), blinkHeapGrowth 17.44 → 17.4 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 96.04 → 100.73 (heap)
- records-plain/records/next@panelsPaged (1D): jsHeapGrowth 108.42 → 110.02 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 110.38 → 107.98 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 103.26 → 107.93 (heap), blinkHeapGrowth -3.23 → -12.82 (heap)
- records-plain/records/sort-1@panels30 (1D): jsHeapGrowth 141.36 → 141.56 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 140.1 → 140.99 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 138.56 → 141.18 (heap)
- records-plain/records/sort-1@panelsPaged (1D): jsHeapGrowth 112.26 → 110.31 (heap), blinkHeapGrowth 16.8 → 16.81 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 111.55 → 110.28 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 105.91 → 112.85 (heap), blinkHeapGrowth 16.81 → 16.8 (heap)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 120.57 → 120.36 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 121.14 → 120.55 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 113.18 → 120.24 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 104.97 → 103.95 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 101.97 → 105.1 (heap), blinkHeapGrowth 9.86 → 9.57 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 95.69 → 105.19 (heap)

Δ = today / build − 1.
