# survey-library · vue3 · 12.12.2026 01:11 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48911106080

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 541 | 0% | +1% | 🟢 **−12%** |
| complexLogic/answer/type | 270 | 🟢 **−12%** | 🟢 **−14%** | 🟢 **−28%** |
| complexLogic/load/paint | 2253 | 🟢 **−11%** | 🟢 **−10%** | 🟢 **−15%** |
| expressions/load/paint | 3786 | −2% | 0% | −1% |
| large/load/paint | 747 | 0% | 0% | 🟢 **−10%** |
| manyPages/load/paint | 899 | +1% | +1% | −2% |
| manyPages/pages/next10 | 318 | 0% | +1% | −4% |
| records-10k/load/paint | 1351 | +1% | 🟢 **−10%** | 🟢 **−33%** |
| records-10k/records/edit-cell@orders | 422 | −1% | 🟢 **−16%** | 🟢 **−16%** |
| records-10k/records/sort-header@orders | 243 | +1% | 🟢 **−16%** | 🟢 **−16%** |
| records-1k/load/paint | 1082 | 0% | −2% | −9% |
| records-plain/records/sort-header@orders30 | 96.6 | −2% | +1% | +1% |
| records-plain/records/sort-header@ordersPaged | 47 | +3% | +1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -2.32 | -2.3 | 🔴 **-24.19** | -26.35 |
| records-10k/records/sort-header@orders | jsHeapGrowth | 623.36 | 622.75 | 624.91 | 🔴 **306.71** |

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −12% | −17%..−10% | −14% | −11% | −15% | −15% | −14% | 🟢 |
| complexLogic/load/paint | −11% | −12%..−10% | −11% | −11% | −11% | −11% | −10% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/type | −14% | −17%..−12% | −14% | −15% | −14% | −12% | −15% | 🟢 |
| complexLogic/load/paint | −10% | −11%..−8% | −9% | −10% | −10% | −8% | −10% | 🟢 |
| records-10k/load/paint | −10% | −12%..−7% | −8% | −11% | −10% | −9% | −10% | 🟢 |
| records-10k/records/edit-cell@orders | −16% | −20%..−13% | −14% | −19% | −16% | −16% | −16% | 🟢 |
| records-10k/records/sort-header@orders | −16% | −17%..−16% | −16% | −16% | −17% | −16% | −17% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −12% | −13%..−10% | −13% | −12% | −11% | −11% | −11% | 🟢 |
| complexLogic/answer/type | −28% | −31%..−22% | −27% | −29% | −27% | −24% | −24% | 🟢 |
| complexLogic/load/paint | −15% | −16%..−14% | −16% | −15% | −14% | −15% | −16% | 🟢 |
| large/load/paint | −10% | −11%..−10% | −10% | −10% | −10% | −11% | −10% | 🟢 |
| records-10k/load/paint | −33% | −37%..−28% | −33% | −30% | −36% | −32% | −33% | 🟢 |
| records-10k/records/edit-cell@orders | −16% | −19%..−12% | −17% | −15% | −18% | −14% | −16% | 🟢 |
| records-10k/records/sort-header@orders | −16% | −21%..−12% | −17% | −19% | −18% | −15% | −14% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work), layoutCount 18 → 6 (render), recalcStyleCount 18 → 6 (render)
- complexLogic/answer/type (1D): jsHeapGrowth 320.44 → 326.49 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 324.24 → 330.6 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 319.9 → 322.92 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work), layoutCount 13 → 5 (render), recalcStyleCount 13 → 5 (render)
- manyPages/pages/next10 (1D): jsHeapGrowth 135.1 → 134.53 (heap), blinkHeapGrowth 7.21 → -3.32 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 135.07 → 134.26 (heap), blinkHeapGrowth 6.88 → 3.06 (heap)
- manyPages/pages/next10 (30D): layoutCount 17 → 16 (render), recalcStyleCount 17 → 16 (render), jsHeapGrowth 148.07 → 135.21 (heap), blinkHeapGrowth -4.14 → -6.88 (heap)
- records-10k/load/paint (1D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (7D): expressionRuns 60922 → 60722 (work)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 61.28 → 61.94 (heap), blinkHeapGrowth -39.73 → -39.67 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 59.9 → 58.74 (heap), blinkHeapGrowth 0.66 → -39.67 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 74.04 → 61.23 (heap), blinkHeapGrowth -37.02 → -39.67 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth -26.16 → -30.04 (heap)
- records-10k/records/sort-header@orders (7D): blinkHeapGrowth -22.09 → -39.19 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth -23.15 → -29.96 (heap)
- records-1k/load/paint (1D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (7D): expressionRuns 6922 → 6722 (work)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 120.52 → 121.96 (heap), blinkHeapGrowth 26.92 → 10.67 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 120.33 → 121.61 (heap), blinkHeapGrowth 6.76 → 17.46 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 116.07 → 121.65 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 90.76 → 91.87 (heap), blinkHeapGrowth -20.68 → -18.24 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 89.33 → 91.89 (heap), blinkHeapGrowth -19.95 → 8.86 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 91.2 → 92.21 (heap), blinkHeapGrowth -16.96 → -18.2 (heap)

Δ = today / build − 1.
