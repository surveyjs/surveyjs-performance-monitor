# survey-library · angular · 12.12.2026 01:11 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48911106080

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 724 | 0% | 0% | 🟢 **−14%** |
| complexLogic/answer/type | 293 | 🟢 **−13%** | 🟢 **−14%** | 🟢 **−31%** |
| complexLogic/load/paint | 1822 | 🟢 **−10%** | −9% | 🟢 **−15%** |
| expressions/load/paint | 4800 | 0% | 0% | −3% |
| large/load/paint | 797 | −1% | 0% | 🟢 **−11%** |
| manyPages/load/paint | 547 | 0% | −1% | −4% |
| manyPages/pages/next10 | 349 | −1% | 0% | −8% |
| records-10k/load/paint | 1255 | 0% | −8% | 🟢 **−36%** |
| records-10k/records/edit-cell@orders | 452 | +1% | 🟢 **−14%** | 🟢 **−33%** |
| records-10k/records/sort-header@orders | 224 | +1% | 🟢 **−16%** | 🟢 **−24%** |
| records-1k/load/paint | 882 | 0% | −1% | 🟢 **−10%** |
| records-plain/records/sort-header@orders30 | 156 | 0% | +1% | 🟢 **−33%** |
| records-plain/records/sort-header@ordersPaged | 60.9 | +2% | −1% | 🟢 **−29%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | jsHeapGrowth | 74.82 | 74.61 | 72.38 | 🟢 **120.04** |
|  | blinkHeapGrowth | -32.79 | -32.83 | 🟢 **0.66** | 🟢 **-3.4** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 530.93 | 532.7 | 532.19 | 🔴 **293.68** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −13% | −22%..−6% | −19% | −14% | −11% | −10% | −17% | 🟢 |
| complexLogic/load/paint | −10% | −10%..−9% | −10% | −10% | −9% | −10% | −10% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −14% | −18%..−12% | −15% | −15% | −13% | −14% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −14% | −16%..−13% | −14% | −13% | −15% | −14% | −15% | 🟢 |
| records-10k/records/sort-header@orders | −16% | −21%..−12% | −16% | −18% | −19% | −13% | −15% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −14% | −15%..−12% | −14% | −14% | −14% | −12% | −13% | 🟢 |
| complexLogic/answer/type | −31% | −33%..−30% | −32% | −31% | −30% | −31% | −32% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−14% | −15% | −15% | −15% | −15% | −16% | 🟢 |
| large/load/paint | −11% | −13%..−8% | −12% | −10% | −10% | −10% | −12% | 🟢 |
| records-10k/load/paint | −36% | −37%..−35% | −36% | −36% | −36% | −36% | −36% | 🟢 |
| records-10k/records/edit-cell@orders | −33% | −34%..−30% | −34% | −32% | −31% | −32% | −31% | 🟢 |
| records-10k/records/sort-header@orders | −24% | −28%..−19% | −24% | −26% | −20% | −24% | −23% | 🟢 |
| records-1k/load/paint | −10% | −11%..−9% | −11% | −9% | −9% | −9% | −10% | 🟢 |
| records-plain/records/sort-header@orders30 | −33% | −36%..−30% | −35% | −32% | −33% | −32% | −34% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −29% | −33%..−24% | −29% | −26% | −27% | −31% | −30% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 274.37 → 312.21 (heap), blinkHeapGrowth -2.2 → -7.91 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 272.69 → 309.45 (heap), blinkHeapGrowth -2.22 → -26.67 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 343.13 → 308.64 (heap), blinkHeapGrowth -2.08 → -26.55 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 200.5 → 201.62 (heap), blinkHeapGrowth -61.14 → -64.17 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 199.89 → 201.54 (heap), blinkHeapGrowth -66.07 → -63.34 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 189.13 → 201.56 (heap), blinkHeapGrowth 0.76 → -61.4 (heap)
- records-10k/load/paint (1D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 31.15 → 26.57 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 31.12 → 26.57 (heap)
- records-1k/load/paint (1D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 185.56 → 187.31 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 184.43 → 187.42 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 158.96 → 187.34 (heap), blinkHeapGrowth 35.65 → 36.06 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 104.48 → 104.4 (heap), blinkHeapGrowth 9.94 → 10.01 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 103.48 → 105.14 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 108.98 → 104.29 (heap), blinkHeapGrowth 11.96 → 10.01 (heap)

Δ = today / build − 1.
