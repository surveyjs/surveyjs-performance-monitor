# survey-library · angular · 27.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52035619972

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 619 | +1% | −1% | −10% |
| complexLogic/answer/type | 440 | 0% | +2% | 🟢 **−24%** |
| complexLogic/load/paint | 2470 | 0% | +1% | 🟢 **−14%** |
| expressions/load/paint | 3848 | −1% | 0% | 0% |
| large/load/paint | 1008 | 0% | +5% | +6% |
| manyPages/load/paint | 983 | 0% | +3% | +4% |
| manyPages/pages/next10 | 384 | −2% | +10% | +4% |
| records-10k/load/paint | 2270 | 0% | +1% | 🟢 **−16%** |
| records-10k/records/edit-cell@orders | 416 | +1% | −1% | 🟢 **−22%** |
| records-10k/records/sort-header@orders | 214 | −1% | +2% | 🟢 **−25%** |
| records-1k/load/paint | 887 | −1% | +1% | −8% |
| records-plain/records/sort-header@orders30 | 109 | +3% | −1% | 🟢 **−12%** |
| records-plain/records/sort-header@ordersPaged | 65.7 | +1% | −4% | −12% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | blinkHeapGrowth | -52.13 | -52.12 | 🟢 **-33.33** | 🟢 **0.66** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −24% | −28%..−20% | −26% | −25% | −21% | −25% | −22% | 🟢 |
| complexLogic/load/paint | −14% | −15%..−13% | −14% | −13% | −14% | −14% | −14% | 🟢 |
| records-10k/load/paint | −16% | −17%..−15% | −16% | −16% | −15% | −17% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −24%..−18% | −22% | −20% | −22% | −20% | −23% | 🟢 |
| records-10k/records/sort-header@orders | −25% | −35%..−13% | −28% | −24% | −16% | −29% | −28% | 🟢 |
| records-plain/records/sort-header@orders30 | −12% | −14%..−10% | −13% | −13% | −12% | −11% | −11% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −12% | −16%..−8% | −10% | −14% | −11% | −14% | −11% | 🔴 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 339.8 → 340.21 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 313.41 → 340.43 (heap), blinkHeapGrowth -2.23 → -2.5 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 388.94 → 342.62 (heap), blinkHeapGrowth -2.22 → -2.5 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 198.45 → 199.89 (heap), blinkHeapGrowth 48 → 52.07 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 200.63 → 199.79 (heap), blinkHeapGrowth -5.98 → 1.85 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 200.94 → 199.74 (heap), blinkHeapGrowth -22.52 → -11.23 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 80.46 → 81.2 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 74.81 → 78.16 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 73.24 → 78.39 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 529.38 → 528.54 (heap), blinkHeapGrowth 69.26 → 26.96 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 529.35 → 529.5 (heap), blinkHeapGrowth 78.35 → 78.98 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 531.84 → 529.31 (heap), blinkHeapGrowth 31.15 → 69.97 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 164.76 → 164.39 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 162.24 → 164.51 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 161.19 → 164.57 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 111.87 → 112.06 (heap), blinkHeapGrowth 32.11 → 11.96 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 114.33 → 111.94 (heap), blinkHeapGrowth 11.96 → 31.35 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 106.87 → 112.05 (heap), blinkHeapGrowth 11.96 → 31.38 (heap)

Δ = today / build − 1.
