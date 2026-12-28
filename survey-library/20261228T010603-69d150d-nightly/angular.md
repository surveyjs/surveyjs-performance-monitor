# survey-library · angular · 28.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52199679187

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 749 | 0% | 0% | 🟢 **−9%** |
| complexLogic/answer/type | 267 | 0% | −2% | 🟢 **−29%** |
| complexLogic/load/paint | 1838 | 0% | +1% | 🟢 **−14%** |
| expressions/load/paint | 4649 | 0% | 0% | −1% |
| large/load/paint | 993 | 0% | +4% | +7% |
| manyPages/load/paint | 621 | 0% | +1% | +5% |
| manyPages/pages/next10 | 378 | +3% | +4% | +4% |
| records-10k/load/paint | 1254 | 0% | +2% | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 336 | +1% | −2% | 🟢 **−21%** |
| records-10k/records/sort-header@orders | 355 | +1% | −3% | 🟢 **−26%** |
| records-1k/load/paint | 1139 | −3% | +1% | −9% |
| records-plain/records/sort-header@orders30 | 73.6 | −3% | +1% | 🟢 **−15%** |
| records-plain/records/sort-header@ordersPaged | 71.6 | −1% | −2% | 🟢 **−12%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | blinkHeapGrowth | 0.66 | = | = | 🔴 **-33.06** |
| records-10k/records/sort-header@orders | blinkHeapGrowth | 22.89 | 22.89 | 🔴 **-41.74** | 26.91 |
| records-plain/records/sort-header@ordersPaged | blinkHeapGrowth | 11.96 | = | = | 🔴 **11.96** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −9% | −11%..−8% | −8% | −9% | −9% | −9% | −10% | 🟢 |
| complexLogic/answer/type | −29% | −39%..−14% | −29% | −25% | −20% | −28% | −35% | 🟢 |
| complexLogic/load/paint | −14% | −15%..−13% | −15% | −14% | −13% | −14% | −14% | 🟢 |
| records-10k/load/paint | −16% | −17%..−14% | −16% | −17% | −16% | −15% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −27%..−16% | −21% | −21% | −20% | −21% | −26% | 🟢 |
| records-10k/records/sort-header@orders | −26% | −29%..−23% | −25% | −27% | −28% | −25% | −26% | 🟢 |
| records-plain/records/sort-header@orders30 | −15% | −16%..−13% | −14% | −16% | −15% | −15% | −14% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −12% | −13%..−10% | −11% | −12% | −13% | −11% | −12% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 340.71 → 342.77 (heap), blinkHeapGrowth -22.08 → -26.63 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 314.22 → 341.77 (heap), blinkHeapGrowth -17.86 → -19.38 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 389.04 → 339.65 (heap), blinkHeapGrowth -2.22 → -21.12 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 198.77 → 200.7 (heap), blinkHeapGrowth -3.06 → -2.41 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 201.42 → 198.81 (heap), blinkHeapGrowth -66.55 → -54.56 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 201.48 → 200.29 (heap), blinkHeapGrowth -78.31 → -54.53 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 74.96 → 78.16 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 75.74 → 77.71 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 74.76 → 76.55 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 529.22 → 529.71 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 528.54 → 528.47 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 531.76 → 528.72 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 141.51 → 141.21 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 138.67 → 141.7 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 136.46 → 141.12 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 111.42 → 111.39 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 113.95 → 111.45 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 107.08 → 111.55 (heap)

Δ = today / build − 1.
