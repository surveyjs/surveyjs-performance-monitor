# survey-library · angular · 19.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50422776518

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 859 | 0% | 0% | 🟢 **−10%** |
| complexLogic/answer/type | 342 | −1% | −1% | 🟢 **−29%** |
| complexLogic/load/paint | 2078 | 0% | 0% | 🟢 **−15%** |
| expressions/load/paint | 4780 | 0% | 0% | −5% |
| large/load/paint | 598 | +1% | 0% | −3% |
| manyPages/load/paint | 560 | 0% | +2% | +1% |
| manyPages/pages/next10 | 616 | −1% | +1% | −5% |
| records-10k/load/paint | 1281 | −1% | −3% | 🟢 **−19%** |
| records-10k/records/edit-cell@orders | 277 | −2% | −3% | 🟢 **−33%** |
| records-10k/records/sort-header@orders | 279 | −5% | −4% | 🟢 **−27%** |
| records-1k/load/paint | 809 | −5% | −5% | 🟢 **−12%** |
| records-plain/records/sort-header@orders30 | 117 | 🟢 **−13%** | −9% | 🟢 **−41%** |
| records-plain/records/sort-header@ordersPaged | 41.9 | −12% | −9% | 🟢 **−35%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/edit-cell@orders | jsHeapGrowth | 76.03 | 73.61 | 73.94 | 🟢 **119.47** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 528.42 | 528.15 | 530 | 🔴 **298.93** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −13% | −18%..−7% | −10% | −16% | −16% | −11% | −13% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −12%..−9% | −11% | −11% | −11% | −10% | −10% | 🟢 |
| complexLogic/answer/type | −29% | −33%..−23% | −27% | −31% | −25% | −30% | −28% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−13% | −14% | −15% | −16% | −14% | −15% | 🟢 |
| records-10k/load/paint | −19% | −24%..−13% | −17% | −23% | −17% | −20% | −18% | 🟢 |
| records-10k/records/edit-cell@orders | −33% | −37%..−26% | −34% | −33% | −34% | −30% | −28% | 🟢 |
| records-10k/records/sort-header@orders | −27% | −29%..−25% | −27% | −28% | −27% | −28% | −26% | 🟢 |
| records-1k/load/paint | −12% | −13%..−11% | −12% | −12% | −11% | −12% | −12% | 🟢 |
| records-plain/records/sort-header@orders30 | −41% | −46%..−36% | −43% | −43% | −37% | −42% | −42% | 🟢 |
| records-plain/records/sort-header@ordersPaged | −35% | −39%..−32% | −38% | −36% | −33% | −35% | −36% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 311.86 → 315.07 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 309.58 → 315.81 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 320.19 → 315.4 (heap), blinkHeapGrowth -2.2 → -2.23 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 14 → 6 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 196.43 → 195.69 (heap), blinkHeapGrowth 0.06 → -0.1 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 197.66 → 195.19 (heap), blinkHeapGrowth -0.28 → -0.09 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 190.82 → 196.57 (heap), blinkHeapGrowth 1.73 → -0.21 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth 26.96 → 26.99 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 27.28 → 26.99 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 165.28 → 161.81 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 165.67 → 161.77 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 160.2 → 161.75 (heap), blinkHeapGrowth 36.06 → 31.99 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 105.97 → 111.61 (heap), blinkHeapGrowth -36.32 → -39.03 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 104.95 → 111.32 (heap), blinkHeapGrowth 9.76 → -38.95 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 98.91 → 111.47 (heap), blinkHeapGrowth 10.35 → -36.24 (heap)

Δ = today / build − 1.
