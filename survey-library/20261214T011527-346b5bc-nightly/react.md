# survey-library · react · 14.12.2026 01:15 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49190443274

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 669 | = today | 0% | 🟢 **−11%** |
| complexLogic/answer/first | 245 | = today | 🟢 **−10%** | 🟢 **−39%** |
| complexLogic/answer/type | 301 | = today | 🟢 **−13%** | 🟢 **−28%** |
| complexLogic/load/paint | 2404 | = today | −9% | 🟢 **−15%** |
| expressions/load/paint | 5931 | = today | +1% | −3% |
| large/load/paint | 1033 | = today | −1% | 🟢 **−11%** |
| manyPages/load/paint | 636 | = today | −1% | −2% |
| manyPages/pages/locale | 74.7 | = today | +1% | 0% |
| manyPages/pages/next10 | 256 | = today | −3% | −4% |
| manyPages/pages/preview | 6844 | = today | 0% | 🟢 **−23%** |
| records-10k/load/paint | 1388 | = today | −7% | 🟢 **−34%** |
| records-10k/records/add-row@orders | 353 | = today | 🟢 **−15%** | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 435 | = today | 🟢 **−14%** | 🟢 **−17%** |
| records-10k/records/filter-set@orders | 752 | = today | −7% | −6% |
| records-10k/records/last@orders | 279 | = today | 🟢 **−17%** | 🟢 **−15%** |
| records-10k/records/next@orders | 362 | = today | 🟢 **−18%** | 🟢 **−17%** |
| records-10k/records/sort-header@orders | 199 | = today | 🟢 **−17%** | 🟢 **−19%** |
| records-1k/load/paint | 1185 | = today | −3% | 🟢 **−10%** |
| records-1k/records/next@ordersPanel | 92.2 | = today | −3% | +10% |
| records-plain/records/next@panelsPaged | 47.2 | = today | −1% | −1% |
| records-plain/records/sort-1@panels30 | 103 | = today | 0% | 0% |
| records-plain/records/sort-1@panelsPaged | 47.8 | = today | −3% | +2% |
| records-plain/records/sort-header@orders30 | 162 | = today | −2% | −1% |
| records-plain/records/sort-header@ordersPaged | 48.3 | = today | +2% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| manyPages/pages/preview | blinkHeapGrowth | 6.26 | — | 6.32 | 🟢 **79.98** |
| records-10k/records/add-row@orders | blinkHeapGrowth | 35.78 | — | 🔴 **3.4** | 🔴 **3.26** |
| records-10k/records/last@orders | jsHeapGrowth | 510.08500000000004 | — | 510.67 | 🔴 **285.39** |
|  | blinkHeapGrowth | 87.2 | — | 🔴 **40.04** | 🔴 **39.97** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 472 | — | 471.14 | 🔴 **264.56** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −10% | −16%..−4% | −7% | −8% | −10% | −14% | −10% | 🟢 |
| complexLogic/answer/type | −13% | −15%..−10% | −13% | −11% | −13% | −13% | −14% | 🟢 |
| records-10k/records/add-row@orders | −15% | −24%..−6% | −18% | −19% | −8% | −18% | −13% | 🟢 |
| records-10k/records/edit-cell@orders | −14% | −16%..−12% | −13% | −14% | −15% | −14% | −13% | 🟢 |
| records-10k/records/last@orders | −17% | −20%..−14% | −17% | −17% | −19% | −17% | −15% | 🟢 |
| records-10k/records/next@orders | −18% | −21%..−16% | −18% | −20% | −18% | −17% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −17% | −23%..−8% | −10% | −17% | −17% | −19% | −18% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −13%..−9% | −9% | −12% | −11% | −11% | −11% | 🟢 |
| complexLogic/answer/first | −39% | −41%..−35% | −39% | −39% | −35% | −38% | −38% | 🟢 |
| complexLogic/answer/type | −28% | −31%..−26% | −28% | −30% | −27% | −29% | −28% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−14% | −15% | −16% | −14% | −15% | −16% | 🟢 |
| large/load/paint | −11% | −13%..−9% | −11% | −12% | −10% | −12% | −11% | 🟢 |
| manyPages/pages/preview | −23% | −25%..−21% | −23% | −23% | −25% | −23% | −22% | 🟢 |
| records-10k/load/paint | −34% | −37%..−32% | −34% | −35% | −36% | −33% | −34% | 🟢 |
| records-10k/records/add-row@orders | −16% | −19%..−14% | −18% | −18% | −14% | −17% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −21%..−13% | −17% | −20% | −15% | −16% | −17% | 🟢 |
| records-10k/records/last@orders | −15% | −17%..−13% | −15% | −16% | −15% | −14% | −15% | 🟢 |
| records-10k/records/next@orders | −17% | −21%..−12% | −17% | −19% | −17% | −13% | −17% | 🟢 |
| records-10k/records/sort-header@orders | −19% | −22%..−16% | −17% | −20% | −20% | −19% | −19% | 🟢 |
| records-1k/load/paint | −10% | −12%..−8% | −9% | −9% | −11% | −11% | −10% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 5 (render), recalcStyleCount 19 → 6 (render)
- complexLogic/answer/first (7D): jsHeapGrowth 311.17 → 337.55 (heap), blinkHeapGrowth -2.19 → -2.4 (heap)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 387.3 → 338.45 (heap), blinkHeapGrowth -1.97 → -2.16 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 250.51 → 286.7 (heap), blinkHeapGrowth -19.35 → -16.33 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), layoutCount 5 → 2 (render), recalcStyleCount 6 → 2 (render), jsHeapGrowth 289.53 → 288.86 (heap), blinkHeapGrowth -15.8 → -16.66 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 4 (render), recalcStyleCount 14 → 5 (render)
- manyPages/pages/locale (7D): jsHeapGrowth 41.64 → 41.6 (heap)
- manyPages/pages/locale (30D): layoutCount 6 → 3 (render), recalcStyleCount 6 → 3 (render), jsHeapGrowth 39.18 → 41.75 (heap), blinkHeapGrowth 2.67 → 2.47 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 138.13 → 138.77 (heap), blinkHeapGrowth 0.82 → 0.84 (heap)
- manyPages/pages/next10 (30D): layoutCount 26 → 16 (render), recalcStyleCount 26 → 16 (render), jsHeapGrowth 144.29 → 141.36 (heap), blinkHeapGrowth 0.82 → 0.85 (heap)
- manyPages/pages/preview (7D): jsHeapGrowth 578.3 → 574.46 (heap)
- manyPages/pages/preview (30D): layoutCount 1203 → 3 (render), recalcStyleCount 1203 → 3 (render), jsHeapGrowth 551.52 → 576.7 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/add-row@orders (7D): jsHeapGrowth 259.9 → 259.37 (heap)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work), layoutCount 5 → 4 (render), recalcStyleCount 5 → 4 (render), jsHeapGrowth 268.45 → 258.34 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 90.35 → 89.11 (heap), blinkHeapGrowth -30.56 → -27.25 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), recalcStyleCount 2 → 1 (render), jsHeapGrowth 92.75 → 91.22 (heap), blinkHeapGrowth -34.62 → -25.43 (heap)
- records-10k/records/filter-set@orders (7D): jsHeapGrowth 271.99 → 269.64 (heap)
- records-10k/records/filter-set@orders (30D): jsHeapGrowth 262.01 → 269.25 (heap), blinkHeapGrowth -1.51 → -1.65 (heap)
- records-10k/records/next@orders (7D): jsHeapGrowth 181.26 → 176.84 (heap), blinkHeapGrowth 27.49 → 31.69 (heap)
- records-10k/records/next@orders (30D): jsHeapGrowth 161.93 → 176.32 (heap), blinkHeapGrowth 27.56 → 31.69 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 30.51 → 26.38 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 30.51 → 26.38 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-1k/records/next@ordersPanel (7D): jsHeapGrowth 134.7 → 132.19 (heap), blinkHeapGrowth 46.63 → 38.36 (heap)
- records-1k/records/next@ordersPanel (30D): jsHeapGrowth 122.04 → 132.79 (heap), blinkHeapGrowth 39.4 → 42.37 (heap)
- records-plain/records/next@panelsPaged (7D): jsHeapGrowth 113.09 → 114.89 (heap)
- records-plain/records/next@panelsPaged (30D): jsHeapGrowth 106.9 → 112.97 (heap), blinkHeapGrowth 13.87 → 4.02 (heap)
- records-plain/records/sort-1@panels30 (7D): jsHeapGrowth 128.14 → 128.39 (heap)
- records-plain/records/sort-1@panels30 (30D): jsHeapGrowth 128.99 → 129.81 (heap)
- records-plain/records/sort-1@panelsPaged (7D): jsHeapGrowth 118.37 → 118.58 (heap), blinkHeapGrowth 6.56 → 8.72 (heap)
- records-plain/records/sort-1@panelsPaged (30D): jsHeapGrowth 110.12 → 118.48 (heap), blinkHeapGrowth 2.08 → 8.59 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 176.62 → 176.29 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 143.91 → 178.62 (heap), blinkHeapGrowth 32.53 → 36.61 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 103.47 → 104.73 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 92.79 → 105.16 (heap), blinkHeapGrowth 8.36 → -1.31 (heap)

Δ = today / build − 1.
