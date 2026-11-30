# survey-library · vue3 · 30.11.2026 01:06 UTC

> cancelled: 1 scenario not measured · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46332857862

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 828 | 0% | 0% | +1% |
| complexLogic/answer/type | 339 | −1% | −3% | +3% |
| complexLogic/load/paint | 1584 | 0% | −1% | +2% |
| expressions/load/paint | 4583 | +1% | −5% | −4% |
| large/load/paint | 1032 | 0% | −5% | −7% |
| manyPages/load/paint | 869 | +1% | −1% | 0% |
| manyPages/pages/next10 | 322 | 0% | −2% | +3% |
| records-10k/load/paint | 1422 | +1% | +2% | 🟢 **−19%** |
| records-10k/records/edit-cell@orders | 568 | +1% | +3% | +4% |
| records-10k/records/sort-header@orders | 296 | 0% | +4% | 🟢 **−53%** |
| records-1k/load/paint | 1450 | 0% | 0% | −8% |
| records-plain/records/sort-header@orders30 | 94.3 | 0% | −2% | 🟢 **−80%** |
| records-plain/records/sort-header@ordersPaged | 49 | −1% | +1% | 🟢 **−73%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | listenerGrowth | 0 | = | = | 🟢 **6520** |
|  | nodeGrowth | 0 | = | = | 🟢 **21628** |
|  | jsHeapGrowth | 624.91 | 624.41 | 🔴 **318.11** | 🟢 **50152.09** |
|  | blinkHeapGrowth | -25.02 | -29.41 | -25.15 | 🟢 **7081.66** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | = | = | 🟢 **6000** |
|  | nodeGrowth | 0 | = | = | 🟢 **20772** |
|  | jsHeapGrowth | 118.07 | 118.1 | 116.91 | 🟢 **35244.53** |
|  | blinkHeapGrowth | 14.4 | 7.73 | 14.56 | 🟢 **6249.47** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | = | = | 🟢 **2000** |
|  | nodeGrowth | 0 | = | = | 🟢 **6925** |
|  | jsHeapGrowth | 92.52 | 91.4 | 88.45 | 🟢 **11896.87** |
|  | blinkHeapGrowth | 8.86 | = | = | 🟢 **2109.49** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −19% | −20%..−18% | −20% | −19% | −19% | −19% | −19% | 🟢 |
| records-10k/records/sort-header@orders | −53% | −55%..−52% | −53% | −53% | −53% | −55% | −53% | 🟢 |
| records-plain/records/sort-header@orders30 | −80% | −81%..−79% | −80% | −81% | −80% | −80% | −80% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −73% | −74%..−72% | −73% | −74% | −73% | −73% | −73% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 342.37 → 346.23 (heap), blinkHeapGrowth -24.18 → -22.74 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 330.83 → 344.46 (heap), blinkHeapGrowth -25.88 → -22.49 (heap)
- complexLogic/answer/type (30D): jsHeapGrowth 306.48 → 342.46 (heap), blinkHeapGrowth -2.17 → -22.87 (heap)
- expressions/load/paint (30D): layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 135.91 → 134.89 (heap), blinkHeapGrowth 11.73 → 5.07 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 134.61 → 136.1 (heap), blinkHeapGrowth 3.45 → -0.33 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 140.61 → 134.32 (heap), blinkHeapGrowth -30.99 → 6.97 (heap)
- records-10k/load/paint (30D): conditionRuns 40125 → 40080 (work), expressionRuns 81030 → 80940 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 69.41 → 68.05 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 61.48 → 69.63 (heap)
- records-10k/records/edit-cell@orders (30D): jsHeapGrowth 65.26 → 70.43 (heap), blinkHeapGrowth -3.42 → -3.55 (heap)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 4080 (work), expressionRuns 9030 → 8940 (work)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
