# survey-library · angular · 18.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50198085837

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 812 | 0% | −1% | 🟢 **−11%** |
| complexLogic/answer/type | 483 | −3% | 🟢 **−15%** | 🟢 **−27%** |
| complexLogic/load/paint | 1789 | 0% | 🟢 **−11%** | 🟢 **−14%** |
| expressions/load/paint | 3733 | −1% | +6% | −3% |
| large/load/paint | 538 | −3% | +1% | −3% |
| manyPages/load/paint | 698 | 0% | 0% | +2% |
| manyPages/pages/next10 | 351 | −3% | 0% | −9% |
| records-10k/load/paint | 1741 | 0% | +1% | 🟢 **−37%** |
| records-10k/records/edit-cell@orders | 250 | −2% | +1% | 🟢 **−33%** |
| records-10k/records/sort-header@orders | 223 | −3% | +1% | 🟢 **−23%** |
| records-1k/load/paint | 851 | +1% | 0% | 🟢 **−11%** |
| records-plain/records/sort-header@orders30 | 92.9 | +2% | −5% | 🟢 **−35%** |
| records-plain/records/sort-header@ordersPaged | 63.9 | +2% | −2% | 🟢 **−26%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| manyPages/pages/next10 | blinkHeapGrowth | -66.48 | -59.79 | -64.11 | 🟢 **0.68** |
| records-10k/records/edit-cell@orders | jsHeapGrowth | 75.41 | 75.32 | 72.45 | 🟢 **119.88** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 528.78 | 529.74 | 534.65 | 🔴 **299.32** |
| records-plain/records/sort-header@orders30 | blinkHeapGrowth | 10.31 | 10.28 | 9.85 | 🟢 **31.99** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −15% | −20%..−4% | −15% | −11% | −11% | −8% | −18% | 🟢 |
| complexLogic/load/paint | −11% | −14%..−9% | −11% | −13% | −12% | −13% | −10% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −11% | −12%..−11% | −12% | −11% | −11% | −11% | −11% | 🟢 |
| complexLogic/answer/type | −27% | −32%..−23% | −27% | −28% | −27% | −25% | −31% | 🟢 |
| complexLogic/load/paint | −14% | −17%..−13% | −14% | −14% | −14% | −15% | −16% | 🟢 |
| records-10k/load/paint | −37% | −38%..−36% | −37% | −36% | −37% | −36% | −37% | 🟢 |
| records-10k/records/edit-cell@orders | −33% | −35%..−30% | −32% | −33% | −32% | −32% | −35% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −27%..−17% | −24% | −23% | −24% | −22% | −18% | 🟢 |
| records-1k/load/paint | −11% | −13%..−10% | −13% | −11% | −11% | −11% | −11% | 🟢 |
| records-plain/records/sort-header@orders30 | −35% | −37%..−33% | −34% | −36% | −35% | −35% | −34% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −26% | −34%..−19% | −23% | −25% | −28% | −24% | −32% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 316.63 → 315.11 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 272.31 → 313.92 (heap), blinkHeapGrowth -2.2 → -2.23 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 328.9 → 312.34 (heap), blinkHeapGrowth 2 → -2.23 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 200.4 → 201.64 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 202.05 → 199.46 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 192.19 → 200.49 (heap)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 26.57 → 26.6 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 31.12 → 26.6 (heap)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 140.8 → 141.04 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 139.57 → 140.66 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 135.97 → 141.16 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 105.96 → 104.95 (heap), blinkHeapGrowth 10.05 → 10.01 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.09 → 104.67 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 106.56 → 105.17 (heap), blinkHeapGrowth 11.96 → 10.05 (heap)

Δ = today / build − 1.
