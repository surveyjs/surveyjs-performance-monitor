# survey-library · angular · 29.11.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46209576316

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 851 | = today | −1% | −2% |
| complexLogic/answer/type | 404 | = today | −3% | +1% |
| complexLogic/load/paint | 1571 | = today | 0% | +2% |
| expressions/load/paint | 3892 | = today | −5% | −1% |
| large/load/paint | 567 | = today | −5% | −7% |
| manyPages/load/paint | 525 | = today | −1% | −1% |
| manyPages/pages/next10 | 475 | = today | +1% | −9% |
| records-10k/load/paint | 1443 | = today | +2% | 🟢 **−20%** |
| records-10k/records/edit-cell@orders | 315 | = today | +2% | 🟢 **−14%** |
| records-10k/records/sort-header@orders | 275 | = today | +4% | 🟢 **−58%** |
| records-1k/load/paint | 900 | = today | 0% | 🟢 **−12%** |
| records-plain/records/sort-header@orders30 | 102 | = today | +2% | 🟢 **−81%** |
| records-plain/records/sort-header@ordersPaged | 61.8 | = today | +6% | 🟢 **−74%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 389.825 | — | 344 | 🔴 **219.18** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 75.815 | — | 72.06 | 🟢 **114.59** |
| records-10k/records/sort-header@orders | listenerGrowth | 0 | — | = | 🟢 **1260** |
|  | nodeGrowth | 0 | — | = | 🟢 **38288** |
|  | jsHeapGrowth | 531.7950000000001 | — | 🔴 **331.4** | 🟢 **31289.42** |
|  | blinkHeapGrowth | 31.15 | — | 31.15 | 🟢 **8838.48** |
| records-plain/records/sort-header@orders30 | listenerGrowth | 0 | — | = | 🟢 **900** |
|  | nodeGrowth | 0 | — | = | 🟢 **35952** |
|  | jsHeapGrowth | 136.555 | — | 130.02 | 🟢 **12570.55** |
|  | blinkHeapGrowth | 26.9 | — | 26.21 | 🟢 **7894.43** |
| records-plain/records/sort-header@ordersPaged | listenerGrowth | 0 | — | = | 🟢 **300** |
|  | nodeGrowth | 0 | — | = | 🟢 **11985** |
|  | jsHeapGrowth | 103.61500000000001 | — | 97.55 | 🟢 **4310.24** |
|  | blinkHeapGrowth | 9.94 | — | 9.83 | 🟢 **2670.27** |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −20% | −21%..−18% | −21% | −20% | −19% | −20% | −20% | 🟢 |
| records-10k/records/edit-cell@orders | −14% | −22%..−6% | −17% | −14% | −19% | −12% | −10% | 🟢 |
| records-10k/records/sort-header@orders | −58% | −60%..−57% | −58% | −59% | −58% | −59% | −59% | 🟢 |
| records-1k/load/paint | −12% | −14%..−10% | −12% | −11% | −12% | −12% | −10% | 🟢 |
| records-plain/records/sort-header@orders30 | −81% | −82%..−81% | −81% | −81% | −81% | −81% | −82% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −74% | −76%..−72% | −74% | −73% | −74% | −75% | −76% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (30D): blinkHeapGrowth -2.11 → -2.22 (heap)
- expressions/load/paint (30D): layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (7D): jsHeapGrowth 201.23 → 200.36 (heap), blinkHeapGrowth 1.23 → 1.22 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 187.45 → 200.77 (heap), blinkHeapGrowth 1.49 → 1.33 (heap)
- records-10k/load/paint (30D): conditionRuns 40125 → 40080 (work), expressionRuns 81030 → 80940 (work)
- records-10k/records/sort-header@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 4080 (work), expressionRuns 9030 → 8940 (work)
- records-plain/records/sort-header@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-header@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)

Δ = today / build − 1.
