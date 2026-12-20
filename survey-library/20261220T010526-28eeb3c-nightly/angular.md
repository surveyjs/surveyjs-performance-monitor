# survey-library · angular · 20.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50562896656

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 612 | 0% | 0% | 🟢 **−11%** |
| complexLogic/answer/type | 468 | −2% | −1% | 🟢 **−27%** |
| complexLogic/load/paint | 2437 | 0% | 0% | 🟢 **−15%** |
| expressions/load/paint | 4564 | 0% | 0% | −4% |
| large/load/paint | 795 | −1% | +1% | −3% |
| manyPages/load/paint | 620 | +1% | −2% | −1% |
| manyPages/pages/next10 | 644 | +2% | +1% | −1% |
| records-10k/load/paint | 1366 | +1% | −2% | 🟢 **−14%** |
| records-10k/records/edit-cell@orders | 269 | +1% | −4% | 🟢 **−20%** |
| records-10k/records/sort-header@orders | 218 | +2% | −6% | 🟢 **−20%** |
| records-1k/load/paint | 822 | 0% | −3% | −7% |
| records-plain/records/sort-header@orders30 | 117 | −2% | −11% | 🟢 **−11%** |
| records-plain/records/sort-header@ordersPaged | 47.1 | +1% | −8% | −6% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 529.58 | 528.66 | 530.61 | 🔴 **331.85** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −11% | −16%..−6% | −12% | −11% | −7% | −14% | −12% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −13%..−9% | −10% | −12% | −11% | −10% | −10% | 🟢 |
| complexLogic/answer/type | −27% | −29%..−25% | −27% | −27% | −29% | −28% | −26% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−14% | −15% | −15% | −16% | −15% | −14% | 🟢 |
| records-10k/load/paint | −14% | −16%..−12% | −16% | −14% | −14% | −13% | −14% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −23%..−16% | −18% | −20% | −22% | −21% | −17% | 🟢 |
| records-10k/records/sort-header@orders | −20% | −25%..−13% | −19% | −16% | −20% | −18% | −24% | 🟢 |
| records-plain/records/sort-header@orders30 | −11% | −16%..−8% | −11% | −13% | −10% | −15% | −12% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 322.44 → 317.03 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 307.29 → 313.83 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 344.68 → 315.94 (heap), blinkHeapGrowth -2.22 → -2.23 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 195.25 → 194.7 (heap), blinkHeapGrowth 0.66 → 0.61 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 197.43 → 195.24 (heap), blinkHeapGrowth 0.51 → 0.39 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 198.38 → 195.13 (heap), blinkHeapGrowth 0.29 → -0.04 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 74.93 → 77.1 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 75.23 → 74.53 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 74.01 → 76.63 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 26.57 → 26.6 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 30.76 → 26.99 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 162.19 → 161.86 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 165.51 → 162.26 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 151.33 → 162.24 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 111.54 → 111.51 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 104.9 → 111.62 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 97.5 → 111.55 (heap)

Δ = today / build − 1.
