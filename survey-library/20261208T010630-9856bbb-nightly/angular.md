# survey-library · angular · 08.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47959664207

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 807 | 0% | +1% | 🟢 **−13%** |
| complexLogic/answer/type | 503 | +1% | 🟢 **−11%** | 🟢 **−16%** |
| complexLogic/load/paint | 1520 | +1% | −5% | −4% |
| expressions/load/paint | 3853 | −1% | 0% | −1% |
| large/load/paint | 1064 | 0% | +1% | 🟢 **−11%** |
| manyPages/load/paint | 715 | −1% | +2% | −3% |
| manyPages/pages/next10 | 530 | 0% | −1% | −9% |
| records-10k/load/paint | 1436 | −6% | 🟢 **−13%** | 🟢 **−33%** |
| records-10k/records/edit-cell@orders | 255 | 🟢 **−15%** | 🟢 **−18%** | 🟢 **−34%** |
| records-10k/records/sort-header@orders | 227 | 🟢 **−17%** | 🟢 **−20%** | 🟢 **−22%** |
| records-1k/load/paint | 864 | −2% | −3% | 🟢 **−13%** |
| records-plain/records/sort-header@orders30 | 96.3 | −4% | −1% | 🟢 **−37%** |
| records-plain/records/sort-header@ordersPaged | 76.2 | 0% | −3% | 🟢 **−32%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | jsHeapGrowth | 277.28 | 275.69 | 🟢 **410.97** | 311.49 |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 75.77 | 74.52 | 74.15 | 🟢 **116.58** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 531.87 | 532.71 | 536.26 | 🔴 **301.77** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/records/edit-cell@orders | −15% | −24%..−7% | −17% | −23% | −15% | −12% | −14% | 🟢 |
| records-10k/records/sort-header@orders | −17% | −25%..−11% | −24% | −17% | −18% | −14% | −18% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −11% | −15%..−8% | −12% | −11% | −13% | −13% | −9% | 🟢 |
| records-10k/load/paint | −13% | −16%..−9% | −13% | −15% | −13% | −13% | −10% | 🟢 |
| records-10k/records/edit-cell@orders | −18% | −22%..−14% | −19% | −16% | −17% | −21% | −18% | 🟢 |
| records-10k/records/sort-header@orders | −20% | −23%..−14% | −20% | −18% | −21% | −15% | −19% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −13% | −14%..−12% | −13% | −13% | −13% | −13% | −13% | 🟢 |
| complexLogic/answer/type | −16% | −17%..−13% | −13% | −16% | −16% | −15% | −15% | 🟢 |
| large/load/paint | −11% | −14%..−10% | −10% | −12% | −13% | −11% | −13% | 🟢 |
| records-10k/load/paint | −33% | −37%..−31% | −35% | −35% | −32% | −32% | −34% | 🟢 |
| records-10k/records/edit-cell@orders | −34% | −36%..−32% | −34% | −33% | −34% | −35% | −34% | 🟢 |
| records-10k/records/sort-header@orders | −22% | −27%..−17% | −18% | −22% | −23% | −24% | −24% | 🟢 |
| records-1k/load/paint | −13% | −14%..−12% | −13% | −12% | −14% | −14% | −13% | 🟢 |
| records-plain/records/sort-header@orders30 | −37% | −39%..−34% | −35% | −37% | −35% | −38% | −36% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −32% | −35%..−30% | −34% | −32% | −33% | −32% | −32% | 🟢 |

## Counters (information)
- calculations/load/paint (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): blinkHeapGrowth -2.22 → -2.16 (heap)
- complexLogic/answer/type (7D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), blinkHeapGrowth -2.08 → -2.16 (heap)
- complexLogic/load/paint (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 199.72 → 200.46 (heap), blinkHeapGrowth -66.18 → -65.09 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 201.69 → 199.66 (heap), blinkHeapGrowth -62.64 → -64.06 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 198.81 → 200.83 (heap), blinkHeapGrowth 60.54 → -65.98 (heap)
- records-10k/load/paint (7D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60922 (work)
- records-10k/load/paint (30D): conditionRuns 40125 → 20070 (work), expressionRuns 81030 → 60922 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 30.76 → 30.72 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 77.23 → 30.72 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 31.12 → 30.72 (heap)
- records-1k/load/paint (7D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6922 (work)
- records-1k/load/paint (30D): conditionRuns 4125 → 2070 (work), expressionRuns 9030 → 6922 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 139.05 → 139.61 (heap), blinkHeapGrowth 10.87 → 9.95 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 136.45 → 139.94 (heap), blinkHeapGrowth 26.88 → 9.95 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 147.11 → 139.58 (heap), blinkHeapGrowth 31.99 → 26.88 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 107.43 → 108.2 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.85 → 108.19 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 119.59 → 107.74 (heap), blinkHeapGrowth 13.96 → 11.96 (heap)

Δ = today / build − 1.
