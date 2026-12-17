# survey-library · angular · 17.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49947388445

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 598 | −1% | +1% | 🟢 **−13%** |
| complexLogic/answer/type | 310 | +5% | −8% | 🟢 **−29%** |
| complexLogic/load/paint | 2433 | 0% | 🟢 **−10%** | 🟢 **−14%** |
| expressions/load/paint | 3753 | +1% | −2% | +1% |
| large/load/paint | 565 | −1% | 0% | −8% |
| manyPages/load/paint | 613 | −1% | 0% | −2% |
| manyPages/pages/next10 | 489 | 0% | −1% | −7% |
| records-10k/load/paint | 1348 | −2% | +4% | 🟢 **−34%** |
| records-10k/records/edit-cell@orders | 255 | +1% | 0% | 🟢 **−33%** |
| records-10k/records/sort-header@orders | 384 | −3% | +1% | 🟢 **−23%** |
| records-1k/load/paint | 1174 | +1% | +1% | 🟢 **−12%** |
| records-plain/records/sort-header@orders30 | 139 | 0% | +1% | 🟢 **−33%** |
| records-plain/records/sort-header@ordersPaged | 51.9 | −2% | +3% | 🟢 **−27%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | jsHeapGrowth | 72.62 | 73.73 | 76.33 | 🟢 **121.14** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 529.34 | 531.6 | 532.43 | 🔴 **293.44** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/load/paint | −10% | −12%..−9% | −10% | −11% | −11% | −9% | −11% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −15%..−11% | −13% | −13% | −14% | −13% | −11% | 🟢 |
| complexLogic/answer/type | −29% | −35%..−22% | −27% | −32% | −31% | −24% | −30% | 🟢 |
| complexLogic/load/paint | −14% | −15%..−14% | −14% | −15% | −15% | −14% | −15% | 🟢 |
| records-10k/load/paint | −34% | −38%..−32% | −34% | −35% | −36% | −34% | −37% | 🟢 |
| records-10k/records/edit-cell@orders | −33% | −35%..−32% | −32% | −34% | −34% | −33% | −33% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −27%..−20% | −23% | −24% | −25% | −25% | −21% | 🟢 |
| records-1k/load/paint | −12% | −16%..−10% | −11% | −13% | −15% | −15% | −12% | 🟢 |
| records-plain/records/sort-header@orders30 | −33% | −37%..−29% | −33% | −33% | −30% | −36% | −33% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −27% | −37%..−15% | −24% | −24% | −35% | −23% | −26% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 315.93 → 319.14 (heap), blinkHeapGrowth -26.56 → -26.95 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 269.88 → 311.2 (heap), blinkHeapGrowth -2.2 → -2.23 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 343.79 → 315.84 (heap), blinkHeapGrowth -2.08 → -21.82 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 199.79 → 196.81 (heap), blinkHeapGrowth 1.33 → 1.28 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 200.91 → 199.44 (heap), blinkHeapGrowth 1.39 → 1.33 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 190.63 → 196.49 (heap), blinkHeapGrowth 1.99 → 1.22 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth -41.13 → -41.73 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 22.72 → 22.75 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 27.05 → -39.34 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 187.37 → 186.06 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 185.44 → 185.98 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 159.47 → 186.09 (heap), blinkHeapGrowth 35.25 → 36.06 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 104.71 → 105.78 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 103.84 → 106 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 96.9 → 105.86 (heap), blinkHeapGrowth 10.35 → 9.76 (heap)

Δ = today / build − 1.
