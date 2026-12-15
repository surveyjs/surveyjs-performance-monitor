# survey-library · vue3 · 15.12.2026 01:11 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49435951165

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 400 | +1% | 0% | 🟢 **−11%** |
| complexLogic/answer/type | 344 | −1% | 🟢 **−14%** | 🟢 **−26%** |
| complexLogic/load/paint | 1315 | 0% | 🟢 **−12%** | 🟢 **−16%** |
| expressions/load/paint | 4038 | 0% | 0% | −3% |
| large/load/paint | 720 | +2% | +4% | 🟢 **−13%** |
| manyPages/load/paint | 468 | 0% | −1% | −3% |
| manyPages/pages/next10 | 376 | 0% | −2% | −5% |
| records-10k/load/paint | 1152 | −1% | +1% | 🟢 **−36%** |
| records-10k/records/edit-cell@orders | 353 | 0% | −1% | 🟢 **−18%** |
| records-10k/records/sort-header@orders | 305 | −3% | +1% | 🟢 **−18%** |
| records-1k/load/paint | 776 | 0% | 0% | −8% |
| records-plain/records/sort-header@orders30 | 100 | −1% | −1% | +1% |
| records-plain/records/sort-header@ordersPaged | 67.3 | −2% | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -21.85 | -21.97 | 🟢 **-2.3** | 🟢 **-2.16** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 622.38 | 621.2 | 622.28 | 🔴 **309.55** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −14% | −17%..−10% | −13% | −15% | −11% | −15% | −13% | 🟢 |
| complexLogic/load/paint | −12% | −14%..−10% | −13% | −13% | −13% | −11% | −10% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −13%..−8% | −9% | −12% | −10% | −11% | −9% | 🟢 |
| complexLogic/answer/type | −26% | −27%..−23% | −26% | −25% | −24% | −27% | −25% | 🟢 |
| complexLogic/load/paint | −16% | −17%..−16% | −16% | −17% | −16% | −16% | −16% | 🟢 |
| large/load/paint | −13% | −17%..−6% | −11% | −15% | −13% | −8% | −12% | 🟢 |
| records-10k/load/paint | −36% | −37%..−35% | −37% | −36% | −35% | −36% | −36% | 🟢 |
| records-10k/records/edit-cell@orders | −18% | −21%..−13% | −18% | −18% | −15% | −16% | −20% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −20%..−15% | −18% | −18% | −18% | −16% | −18% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 321.64 → 324.19 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 322.2 → 329.36 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 319.35 → 330.73 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 132.94 → 133.71 (heap), blinkHeapGrowth 35.68 → 2.33 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 131.18 → 132.9 (heap), blinkHeapGrowth 2.31 → 2.32 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 147.18 → 132.67 (heap), blinkHeapGrowth 2.1 → 2.31 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 62.09 → 60.69 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 61.4 → 61.11 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 73.4 → 61.2 (heap), blinkHeapGrowth -33.12 → 0.66 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 25.85 → 21.69 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 26.35 → 21.69 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 121.78 → 121.69 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 120.44 → 121.52 (heap), blinkHeapGrowth 26.92 → 40.54 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 116.58 → 121.34 (heap), blinkHeapGrowth 23.56 → 26.92 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 97.05 → 96.66 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 97.04 → 97.72 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 97.62 → 97.19 (heap), blinkHeapGrowth 11.06 → 11.03 (heap)

Δ = today / build − 1.
