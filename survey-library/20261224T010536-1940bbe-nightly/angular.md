# survey-library · angular · 24.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51479083311

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 586 | 0% | 0% | 🟢 **−10%** |
| complexLogic/answer/type | 494 | −4% | 0% | 🟢 **−27%** |
| complexLogic/load/paint | 2491 | 0% | +1% | 🟢 **−15%** |
| expressions/load/paint | 3824 | −1% | −1% | −6% |
| large/load/paint | 574 | 0% | +1% | −3% |
| manyPages/load/paint | 720 | 0% | −2% | 0% |
| manyPages/pages/next10 | 508 | 0% | +2% | +4% |
| records-10k/load/paint | 1716 | −1% | −1% | 🟢 **−15%** |
| records-10k/records/edit-cell@orders | 337 | 0% | −5% | 🟢 **−19%** |
| records-10k/records/sort-header@orders | 317 | −4% | 0% | 🟢 **−21%** |
| records-1k/load/paint | 1155 | 0% | −4% | −8% |
| records-plain/records/sort-header@orders30 | 130 | −1% | 🟢 **−12%** | 🟢 **−12%** |
| records-plain/records/sort-header@ordersPaged | 59 | +1% | −13% | −9% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | blinkHeapGrowth | 0.66 | = | = | 🔴 **-33.12** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 528.68 | 528.47 | 528.93 | 🔴 **331.78** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −12% | −16%..−9% | −14% | −10% | −14% | −12% | −12% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −12%..−8% | −10% | −9% | −10% | −11% | −11% | 🟢 |
| complexLogic/answer/type | −27% | −31%..−22% | −27% | −30% | −28% | −25% | −25% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−14% | −15% | −15% | −15% | −14% | −15% | 🟢 |
| records-10k/load/paint | −15% | −17%..−14% | −15% | −16% | −16% | −15% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −25%..−16% | −23% | −19% | −19% | −23% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −21% | −36%..−4% | −16% | −34% | −20% | −17% | −18% | 🟢 |
| records-plain/records/sort-header@orders30 | −12% | −14%..−8% | −12% | −9% | −12% | −13% | −10% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 323.14 → 320.96 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 317.55 → 321.87 (heap), blinkHeapGrowth -2.23 → -2.49 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 348.83 → 324.54 (heap), blinkHeapGrowth 1.99 → -2.49 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 199.02 → 199.23 (heap), blinkHeapGrowth 1.55 → 1.98 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 199.39 → 199.01 (heap), blinkHeapGrowth 1.38 → 1.55 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 198.47 → 198.29 (heap), blinkHeapGrowth 1.24 → 1.35 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 81.16 → 78.97 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 73.55 → 82.29 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 70.91 → 80.24 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth -20.37 → 22.53 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 23.15 → -50.39 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth -38.28 → 22.89 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 186.03 → 186.19 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 186.07 → 185.82 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 171.91 → 186.5 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 111.7 → 111.6 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 106.02 → 110.43 (heap), blinkHeapGrowth 10.05 → 9.9 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 100.01 → 111.49 (heap)

Δ = today / build − 1.
