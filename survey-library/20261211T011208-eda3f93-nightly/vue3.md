# survey-library · vue3 · 11.12.2026 01:12 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48688133283

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 567 | 0% | 0% | 🟢 **−11%** |
| complexLogic/answer/type | 345 | 0% | −1% | 🟢 **−15%** |
| complexLogic/load/paint | 1760 | −1% | +1% | −6% |
| expressions/load/paint | 3852 | 0% | 0% | −1% |
| large/load/paint | 745 | 0% | 0% | 🟢 **−10%** |
| manyPages/load/paint | 549 | −2% | +2% | −3% |
| manyPages/pages/next10 | 315 | −2% | −1% | −4% |
| records-10k/load/paint | 1199 | +1% | 🟢 **−9%** | 🟢 **−37%** |
| records-10k/records/edit-cell@orders | 258 | +3% | 🟢 **−17%** | 🟢 **−19%** |
| records-10k/records/sort-header@orders | 237 | +1% | 🟢 **−18%** | 🟢 **−18%** |
| records-1k/load/paint | 782 | −1% | −2% | −7% |
| records-plain/records/sort-header@orders30 | 164 | 0% | −1% | 0% |
| records-plain/records/sort-header@ordersPaged | 49.5 | −3% | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 625.27 | 623.21 | 625.85 | 🔴 **307.29** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/paint | −9% | −10%..−9% | −10% | −10% | −9% | −9% | −9% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −20%..−13% | −15% | −17% | −19% | −17% | −16% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −23%..−15% | −17% | −21% | −18% | −20% | −19% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −14%..−8% | −10% | −10% | −11% | −12% | −13% | 🟢 |
| complexLogic/answer/type | −15% | −20%..−9% | −16% | −17% | −13% | −11% | −16% | 🟢 |
| large/load/paint | −10% | −11%..−9% | −10% | −10% | −10% | −10% | −11% | 🟢 |
| records-10k/load/paint | −37% | −37%..−36% | −37% | −37% | −37% | −37% | −37% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −20%..−17% | −19% | −18% | −18% | −19% | −18% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −20%..−15% | −16% | −17% | −18% | −16% | −19% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 322.25 → 318.79 (heap), blinkHeapGrowth -26.87 → -27.83 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 323.38 → 318.74 (heap), blinkHeapGrowth -23.4 → -27.85 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 313.37 → 321.09 (heap), blinkHeapGrowth -26.33 → -26.15 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 135.25 → 135.49 (heap), blinkHeapGrowth -0.94 → 5.08 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 135.77 → 135.62 (heap), blinkHeapGrowth -8.64 → 2.97 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 145.71 → 135.45 (heap), blinkHeapGrowth -3.34 → 3.17 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 63.36 → 62.62 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 60.95 → 62.12 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 66.59 → 60.63 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth -26.16 → -29.96 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth -25.03 → -30.04 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth -23.12 → -29.96 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 167.68 → 168.22 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 167.5 → 168.49 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 160.94 → 167.35 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 91.3 → 90.61 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 90.5 → 91.62 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 91.06 → 91.61 (heap)

Δ = today / build − 1.
