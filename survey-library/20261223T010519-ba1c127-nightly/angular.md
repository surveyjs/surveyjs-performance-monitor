# survey-library · angular · 23.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51214771919

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 618 | 0% | +1% | 🟢 **−10%** |
| complexLogic/answer/type | 257 | +1% | −2% | 🟢 **−29%** |
| complexLogic/load/paint | 1307 | 0% | 0% | 🟢 **−17%** |
| expressions/load/paint | 5778 | 0% | 0% | −5% |
| large/load/paint | 647 | +2% | +2% | −4% |
| manyPages/load/paint | 526 | 0% | +1% | 0% |
| manyPages/pages/next10 | 396 | +2% | +1% | +4% |
| records-10k/load/paint | 2241 | 0% | −2% | 🟢 **−15%** |
| records-10k/records/edit-cell@orders | 258 | 0% | −4% | 🟢 **−17%** |
| records-10k/records/sort-header@orders | 343 | 0% | −5% | 🟢 **−20%** |
| records-1k/load/paint | 1478 | 0% | −4% | −8% |
| records-plain/records/sort-header@orders30 | 149 | −1% | 🟢 **−11%** | 🟢 **−9%** |
| records-plain/records/sort-header@ordersPaged | 69.9 | −1% | −8% | −5% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| records-10k/records/sort-header@orders | jsHeapGrowth | 528.94 | 528.18 | 531 | 🔴 **330.46** |
|  | blinkHeapGrowth | -48.49 | -40.65 | -39.06 | 🟢 **26.91** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-plain/records/sort-header@orders30 | −11% | −15%..−6% | −13% | −9% | −12% | −11% | −9% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −10% | −12%..−7% | −7% | −10% | −10% | −11% | −11% | 🟢 |
| complexLogic/answer/type | −29% | −31%..−27% | −29% | −28% | −30% | −31% | −29% | 🟢 |
| complexLogic/load/paint | −17% | −19%..−15% | −16% | −17% | −17% | −19% | −16% | 🟢 |
| records-10k/load/paint | −15% | −15%..−14% | −15% | −15% | −14% | −15% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −19%..−15% | −16% | −16% | −17% | −18% | −17% | 🟢 |
| records-10k/records/sort-header@orders | −20% | −22%..−17% | −18% | −20% | −21% | −19% | −20% | 🟢 |
| records-plain/records/sort-header@orders30 | −9% | −13%..−6% | −11% | −10% | −8% | −12% | −8% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 316.5 → 319.6 (heap), blinkHeapGrowth -22.61 → 5.33 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 316.22 → 318.48 (heap), blinkHeapGrowth -7.13 → -5.64 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 344 → 320.52 (heap), blinkHeapGrowth -2.22 → -8.71 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 200.24 → 200.1 (heap), blinkHeapGrowth 0.66 → 47.63 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 201.44 → 200.58 (heap), blinkHeapGrowth 55.48 → 52.84 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 200.09 → 200.06 (heap), blinkHeapGrowth -19.53 → -2.53 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 79.35 → 80.12 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 75.47 → 79.25 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 71.69 → 79.53 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 185.57 → 185.38 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 187.44 → 186.33 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 169.5 → 185.47 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 114.4 → 114.07 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 109.64 → 114.49 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 100.46 → 114.4 (heap)

Δ = today / build − 1.
