# survey-library · vue3 · 01.12.2026 01:20 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46552525451

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 471 | 🟢 **−11%** | 🟢 **−12%** | 🟢 **−11%** |
| complexLogic/answer/type | 343 | −5% | −5% | −4% |
| complexLogic/load/paint | 1565 | 0% | −1% | +2% |
| expressions/load/paint | 3825 | 0% | −5% | −4% |
| large/load/paint | 945 | 0% | −5% | −8% |
| manyPages/load/paint | 491 | 0% | −2% | 0% |
| manyPages/pages/next10 | 391 | −2% | +1% | −3% |
| records-10k/load/paint | 2734 | +2% | +3% | 🟢 **−15%** |
| records-10k/records/edit-cell@orders | 433 | 0% | +1% | +6% |
| records-10k/records/sort-header@orders | 277 | +2% | +4% | 🟢 **−55%** |
| records-1k/load/paint | 906 | +1% | −1% | −8% |
| records-plain/records/sort-header@orders30 | 186 | +2% | −1% | 🟢 **−75%** |
| records-plain/records/sort-header@ordersPaged | 52.9 | −2% | +1% | 🟢 **−72%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **6520** |
|  | nodeGrowth | 0 | = | = | 🟢 **21628** |
|  | jsHeapGrowth | 629.93 | 625.77 | 🔴 **316.52** | 🟢 **50163.74** |
|  | blinkHeapGrowth | 20.79 | 30.82 | -25.06 | 🟢 **7081.66** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **6000** |
|  | nodeGrowth | 0 | = | = | 🟢 **20772** |
|  | jsHeapGrowth | 164.17 | 164.98 | 161.67 | 🟢 **35239.65** |
|  | blinkHeapGrowth | 35.38 | 36.12 | 36.12 | 🟢 **6318.21** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **2000** |
|  | nodeGrowth | 0 | = | = | 🟢 **6925** |
|  | jsHeapGrowth | 91.49 | 92.88 | 91.33 | 🟢 **11897.62** |
|  | blinkHeapGrowth | 8.86 | = | = | 🟢 **2109.49** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −13%..−8% | −12% | −12% | −11% | −9% | −11% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −17%..−6% | −14% | −11% | −13% | −7% | −12% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −12%..−9% | −11% | −11% | −11% | −11% | −9% | 🟢 |
| records-10k/load/paint | −15% | −18%..−13% | −13% | −17% | −16% | −16% | −15% | 🟢 |
| records-10k/records/sort-header@orders | −55% | −58%..−53% | −53% | −57% | −55% | −56% | −55% | 🟢 |
| records-plain/records/sort-header@orders30 | −75% | −76%..−74% | −76% | −74% | −76% | −75% | −74% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −72% | −74%..−71% | −72% | −72% | −71% | −74% | −73% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 344.38 → 338.05 (heap), blinkHeapGrowth -25.5 → -25.25 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 328.56 → 329.64 (heap), blinkHeapGrowth -26.17 → -24.09 (heap)
- complexLogic/answer/type (30D): jsHeapGrowth 306.14 → 330.87 (heap), blinkHeapGrowth -2.17 → -23.79 (heap)
- expressions/load/paint (30D): layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 133.82 → 134.67 (heap), blinkHeapGrowth 2.26 → 2.16 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 133.7 → 134.01 (heap), blinkHeapGrowth 2.38 → 2.19 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 140.85 → 134.05 (heap), blinkHeapGrowth 2.19 → 2.15 (heap)
- records-10k/load/paint (30D): conditionRuns 40125 → 40080 (work), expressionRuns 81030 → 80940 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 64.36 → 65.49 (heap), blinkHeapGrowth -39.77 → -39.32 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 59.12 → 68.49 (heap), blinkHeapGrowth -40.74 → -39.77 (heap)
- records-10k/records/edit-cell@orders (30D): jsHeapGrowth 66.65 → 66.77 (heap), blinkHeapGrowth 0.66 → -39.77 (heap)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 4080 (work), expressionRuns 9030 → 8940 (work)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
