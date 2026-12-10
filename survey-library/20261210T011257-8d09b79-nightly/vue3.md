# survey-library · vue3 · 10.12.2026 01:12 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48446444618

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 388 | 0% | 0% | 🟢 **−10%** |
| complexLogic/answer/type | 408 | 0% | 0% | 🟢 **−16%** |
| complexLogic/load/paint | 1460 | 0% | 0% | −4% |
| expressions/load/paint | 3566 | 0% | −1% | −2% |
| large/load/paint | 559 | −1% | 0% | −9% |
| manyPages/load/paint | 492 | −1% | +1% | −1% |
| manyPages/pages/next10 | 306 | +2% | +1% | −3% |
| records-10k/load/paint | 1189 | 0% | 🟢 **−16%** | 🟢 **−37%** |
| records-10k/records/edit-cell@orders | 291 | +1% | 🟢 **−15%** | 🟢 **−17%** |
| records-10k/records/sort-header@orders | 240 | +1% | 🟢 **−19%** | 🟢 **−17%** |
| records-1k/load/paint | 1052 | 0% | −4% | −9% |
| records-plain/records/sort-header@orders30 | 98.5 | 0% | −2% | −2% |
| records-plain/records/sort-header@ordersPaged | 48 | +1% | −2% | −3% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 624.23 | 624.68 | 629.03 | 🔴 **306.73** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −16% | −17%..−15% | −17% | −15% | −15% | −16% | −16% | 🟢 |
| records-10k/records/edit-cell@orders | −15% | −19%..−13% | −17% | −17% | −17% | −13% | −16% | 🟢 |
| records-10k/records/sort-header@orders | −19% | −22%..−17% | −20% | −21% | −19% | −20% | −18% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −13%..−8% | −11% | −11% | −10% | −9% | −11% | 🟢 |
| complexLogic/answer/type | −16% | −19%..−13% | −18% | −15% | −15% | −16% | −16% | 🟢 |
| records-10k/load/paint | −37% | −38%..−36% | −37% | −37% | −36% | −37% | −37% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −22%..−10% | −19% | −13% | −13% | −20% | −17% | 🟢 |
| records-10k/records/sort-header@orders | −17% | −20%..−13% | −15% | −17% | −16% | −19% | −18% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 326.03 → 322.71 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 322.7 → 325.14 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 321.8 → 326.19 (heap), blinkHeapGrowth -2.16 → -2.3 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 136.26 → 134.29 (heap), blinkHeapGrowth -37.67 → -6.6 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 134.64 → 134.97 (heap), blinkHeapGrowth -37.83 → -45.51 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 143.16 → 133.44 (heap), blinkHeapGrowth 2.31 → -1.88 (heap)
- records-10k/load/paint (7D): expressionRuns 80912 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 61.17 → 61.97 (heap)
- records-10k/records/edit-cell@orders (7D): expressionRuns 20784 → 20184 (work), jsHeapGrowth 64.08 → 61.62 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 65.37 → 59.99 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth -29.96 → 25.51 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 30.06 → 25.51 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth -21.91 → -29.96 (heap)
- records-1k/load/paint (7D): expressionRuns 8912 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 120.48 → 120.26 (heap), blinkHeapGrowth 36.63 → 27.87 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 117.76 → 120.63 (heap), blinkHeapGrowth 26.92 → 36.26 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 116.6 → 120.37 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 91.48 → 90.63 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 90.25 → 90.69 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 91.12 → 91.22 (heap)

Δ = today / build − 1.
