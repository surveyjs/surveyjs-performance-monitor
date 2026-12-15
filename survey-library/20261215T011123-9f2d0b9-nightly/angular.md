# survey-library · angular · 15.12.2026 01:11 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49435951165

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 431 | 0% | 0% | 🟢 **−12%** |
| complexLogic/answer/type | 287 | +1% | 🟢 **−14%** | 🟢 **−29%** |
| complexLogic/load/paint | 2370 | +1% | 🟢 **−10%** | 🟢 **−15%** |
| expressions/load/paint | 6083 | +1% | 0% | −5% |
| large/load/paint | 570 | 0% | 0% | 🟢 **−10%** |
| manyPages/load/paint | 577 | 0% | −2% | −4% |
| manyPages/pages/next10 | 395 | −2% | −1% | −6% |
| records-10k/load/paint | 2259 | +1% | 0% | 🟢 **−35%** |
| records-10k/records/edit-cell@orders | 256 | +1% | 0% | 🟢 **−33%** |
| records-10k/records/sort-header@orders | 364 | +1% | +1% | 🟢 **−24%** |
| records-1k/load/paint | 1494 | 0% | 0% | 🟢 **−14%** |
| records-plain/records/sort-header@orders30 | 99.8 | −1% | +1% | 🟢 **−36%** |
| records-plain/records/sort-header@ordersPaged | 48 | +1% | −2% | 🟢 **−30%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | jsHeapGrowth | 74.11 | 74.31 | 74.88 | 🟢 **117.54** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 530.73 | 530.84 | 531.32 | 🔴 **294.49** |
|  | blinkHeapGrowth | -41.12 | -39.66 | -38.01 | 🟢 **27.05** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −14% | −20%..−10% | −16% | −13% | −19% | −12% | −15% | 🟢 |
| complexLogic/load/paint | −10% | −11%..−9% | −9% | −10% | −10% | −10% | −10% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −15%..−11% | −14% | −12% | −11% | −13% | −12% | 🟢 |
| complexLogic/answer/type | −29% | −32%..−28% | −30% | −31% | −31% | −28% | −30% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−14% | −15% | −15% | −16% | −15% | −15% | 🟢 |
| large/load/paint | −10% | −12%..−8% | −8% | −11% | −10% | −11% | −11% | 🟢 |
| records-10k/load/paint | −35% | −35%..−34% | −35% | −34% | −35% | −35% | −35% | 🟢 |
| records-10k/records/edit-cell@orders | −33% | −35%..−30% | −32% | −32% | −33% | −35% | −32% | 🟢 |
| records-10k/records/sort-header@orders | −24% | −27%..−21% | −26% | −24% | −22% | −22% | −23% | 🟢 |
| records-1k/load/paint | −14% | −15%..−13% | −14% | −14% | −14% | −14% | −13% | 🟢 |
| records-plain/records/sort-header@orders30 | −36% | −38%..−34% | −36% | −37% | −36% | −36% | −34% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −30% | −33%..−24% | −31% | −31% | −29% | −26% | −27% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 310.02 → 313.96 (heap), blinkHeapGrowth -20.46 → -22.54 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 272.05 → 308.48 (heap), blinkHeapGrowth -2.22 → -7.77 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 338 → 317.46 (heap), blinkHeapGrowth -2.08 → -27.01 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 200.73 → 200.66 (heap), blinkHeapGrowth 66.1 → 57.66 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 201.91 → 200.77 (heap), blinkHeapGrowth -6.54 → -3.69 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 189.86 → 201.96 (heap), blinkHeapGrowth 2.26 → 58.79 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 141.55 → 141.4 (heap), blinkHeapGrowth 26.88 → 36.46 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 139.42 → 141.39 (heap), blinkHeapGrowth 19.34 → 9.95 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 135.14 → 141.47 (heap), blinkHeapGrowth 31.99 → 36.45 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 105.06 → 104.87 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 104.9 → 104.95 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 96.26 → 105.05 (heap), blinkHeapGrowth 10.35 → 9.76 (heap)

Δ = today / build − 1.
