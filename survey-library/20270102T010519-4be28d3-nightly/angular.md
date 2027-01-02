# survey-library · angular · 02.01.2027 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53227023369

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 444 | 0% | 0% | +1% |
| complexLogic/answer/type | 343 | −1% | +5% | 🟢 **−15%** |
| complexLogic/load/paint | 2493 | 0% | 0% | 🟢 **−10%** |
| expressions/load/paint | 4530 | 0% | +1% | 0% |
| large/load/paint | 820 | 0% | 0% | +5% |
| manyPages/load/paint | 529 | 0% | −1% | +2% |
| manyPages/pages/next10 | 507 | 0% | 0% | +1% |
| records-10k/load/paint | 1815 | +1% | +1% | 🟢 **−17%** |
| records-10k/records/edit-cell@orders | 439 | +1% | −1% | 🟢 **−18%** |
| records-10k/records/sort-header@orders | 280 | 0% | −1% | 🟢 **−25%** |
| records-1k/load/paint | 1467 | 0% | +2% | −6% |
| records-plain/records/sort-header@orders30 | 153 | +1% | +1% | −8% |
| records-plain/records/sort-header@ordersPaged | 45.2 | 0% | +2% | −8% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | blinkHeapGrowth | -52.32 | = | -58.84 | 🟢 **-3.54** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −15% | −17%..−12% | −15% | −15% | −13% | −15% | −13% | 🟢 |
| complexLogic/load/paint | −10% | −11%..−9% | −10% | −10% | −10% | −10% | −10% | 🟢 |
| records-10k/load/paint | −17% | −21%..−13% | −20% | −16% | −15% | −18% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −18% | −20%..−14% | −15% | −19% | −16% | −18% | −16% | 🟢 |
| records-10k/records/sort-header@orders | −25% | −28%..−22% | −27% | −24% | −23% | −26% | −23% | 🟢 |

## Counters (information)
- complexLogic/answer/type (1D): jsHeapGrowth 341.23 → 344.02 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 343.51 → 342.74 (heap)
- complexLogic/answer/type (30D): jsHeapGrowth 309.03 → 339.1 (heap), blinkHeapGrowth -2.16 → -2.5 (heap)
- manyPages/pages/next10 (1D): jsHeapGrowth 201.09 → 200.75 (heap), blinkHeapGrowth 1.54 → 1.44 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 199.7 → 199.93 (heap), blinkHeapGrowth 1.72 → 1.65 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 197.74 → 200.58 (heap), blinkHeapGrowth 1.22 → 1.55 (heap)
- records-10k/load/paint (30D): expressionRuns 80912 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 80.35 → 80.3 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 77.83 → 80.32 (heap)
- records-10k/records/edit-cell@orders (30D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 73.31 → 82.82 (heap)
- records-10k/records/sort-header@orders (1D): jsHeapGrowth 533.95 → 534.59 (heap)
- records-10k/records/sort-header@orders (7D): jsHeapGrowth 530.12 → 534.09 (heap), blinkHeapGrowth 22.53 → 26.99 (heap)
- records-10k/records/sort-header@orders (30D): jsHeapGrowth 534.46 → 535.21 (heap), blinkHeapGrowth 27.28 → 26.99 (heap)
- records-1k/load/paint (30D): expressionRuns 8912 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 191.65 → 191.9 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 188.78 → 191.61 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 182.06 → 191.32 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 108.53 → 107.76 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 108.47 → 108.06 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 102.12 → 107.92 (heap)

Δ = today / build − 1.
