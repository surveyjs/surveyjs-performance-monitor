# survey-library · angular · 13.12.2026 01:13 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49049899555

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 822 | = today | +1% | 🟢 **−12%** |
| complexLogic/answer/type | 486 | = today | 🟢 **−11%** | 🟢 **−24%** |
| complexLogic/load/paint | 2336 | = today | 🟢 **−10%** | 🟢 **−16%** |
| expressions/load/paint | 4587 | = today | 0% | −3% |
| large/load/paint | 567 | = today | 0% | 🟢 **−10%** |
| manyPages/load/paint | 934 | = today | 0% | −4% |
| manyPages/pages/next10 | 391 | = today | −1% | −9% |
| records-10k/load/paint | 1270 | = today | −9% | 🟢 **−37%** |
| records-10k/records/edit-cell@orders | 253 | = today | 🟢 **−12%** | 🟢 **−33%** |
| records-10k/records/sort-header@orders | 282 | = today | 🟢 **−18%** | 🟢 **−20%** |
| records-1k/load/paint | 857 | = today | −1% | 🟢 **−11%** |
| records-plain/records/sort-header@orders30 | 102 | = today | +2% | 🟢 **−34%** |
| records-plain/records/sort-header@ordersPaged | 65 | = today | −2% | 🟢 **−29%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | jsHeapGrowth | 74.075 | — | 72.32 | 🟢 **119.56** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 530.65 | — | 533.62 | 🔴 **293.47** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −11% | −20%..−5% | −16% | −11% | −11% | −17% | −8% | 🟢 |
| complexLogic/load/paint | −10% | −11%..−9% | −10% | −10% | −10% | −10% | −10% | 🟢 |
| records-10k/records/edit-cell@orders | −12% | −18%..−4% | −5% | −11% | −14% | −13% | −12% | 🟢 |
| records-10k/records/sort-header@orders | −18% | −23%..−12% | −18% | −16% | −21% | −17% | −15% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −15%..−8% | −13% | −12% | −12% | −9% | −12% | 🟢 |
| complexLogic/answer/type | −24% | −31%..−22% | −23% | −26% | −28% | −27% | −28% | 🟢 |
| complexLogic/load/paint | −16% | −17%..−14% | −16% | −15% | −15% | −16% | −16% | 🟢 |
| large/load/paint | −10% | −13%..−7% | −12% | −11% | −9% | −8% | −10% | 🟢 |
| records-10k/load/paint | −37% | −38%..−35% | −36% | −36% | −37% | −37% | −36% | 🟢 |
| records-10k/records/edit-cell@orders | −33% | −36%..−30% | −33% | −32% | −34% | −35% | −31% | 🟢 |
| records-10k/records/sort-header@orders | −20% | −26%..−12% | −22% | −23% | −20% | −16% | −15% | 🟢 |
| records-1k/load/paint | −11% | −12%..−10% | −10% | −11% | −11% | −11% | −10% | 🟢 |
| records-plain/records/sort-header@orders30 | −34% | −41%..−23% | −33% | −34% | −35% | −36% | −25% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −29% | −33%..−23% | −27% | −29% | −32% | −29% | −26% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (7D): jsHeapGrowth 283.38 → 308.43 (heap), blinkHeapGrowth -2.22 → -2.23 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 343.16 → 308.24 (heap), blinkHeapGrowth -2.08 → -2.23 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (7D): jsHeapGrowth 202.33 → 198.7 (heap), blinkHeapGrowth 2.29 → 1.18 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 189.05 → 201.62 (heap), blinkHeapGrowth 1.83 → 56.9 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 27.28 → 26.96 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 27.42 → 26.96 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 139.06 → 141.4 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 159.71 → 141.45 (heap), blinkHeapGrowth 36.06 → 26.88 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 104.14 → 104.62 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 107.21 → 106.1 (heap), blinkHeapGrowth 11.96 → 10.01 (heap)

Δ = today / build − 1.
