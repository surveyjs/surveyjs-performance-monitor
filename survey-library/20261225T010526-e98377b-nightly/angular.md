# survey-library · angular · 25.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51698862174

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/load/paint | 822 | +1% | +1% | 🟢 **−9%** |
| complexLogic/answer/type | 293 | +2% | +1% | 🟢 **−30%** |
| complexLogic/load/paint | 1500 | +2% | 0% | 🟢 **−15%** |
| expressions/load/paint | 6042 | +1% | 0% | −4% |
| large/load/paint | 598 | +4% | +6% | +2% |
| manyPages/load/paint | 745 | +2% | +2% | +3% |
| manyPages/pages/next10 | 447 | +1% | +3% | +4% |
| records-10k/load/paint | 1251 | 0% | −1% | 🟢 **−14%** |
| records-10k/records/edit-cell@orders | 312 | −2% | −14% | 🟢 **−21%** |
| records-10k/records/sort-header@orders | 212 | +3% | −6% | 🟢 **−23%** |
| records-1k/load/paint | 1429 | 0% | −4% | −8% |
| records-plain/records/sort-header@orders30 | 147 | 0% | 🟢 **−11%** | −9% |
| records-plain/records/sort-header@ordersPaged | 52.6 | 0% | −9% | −10% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
Counters: 🔴/🟢 the build's value, a leak or heap counter changed in every repeat (leak: by 1 or more per sample; heap: over 25% and over 16 KB per sample) · = as today
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Counters

| scenario | counter | today | 1D | 7D | 30D |
|---|---|--:|--:|--:|--:|
| complexLogic/answer/type | blinkHeapGrowth | -31.79 | -5.13 | -22.5 | 🟢 **-2.22** |
| manyPages/pages/next10 | blinkHeapGrowth | 52.74 | 2.4 | 🔴 **2.25** | 2.2 |
| records-10k/records/edit-cell@orders | blinkHeapGrowth | -58.8 | 0.66 | = | 🟢 **-33.03** |
| records-10k/records/sort-header@orders | jsHeapGrowth | 528.21 | 528.06 | 528.86 | 🔴 **331.75** |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/records/edit-cell@orders | −14% | −31%..+13% | +7% | −7% | −18% | −15% | −21% | 🔴 |
| records-plain/records/sort-header@orders30 | −11% | −13%..−6% | −9% | −12% | −10% | −8% | −11% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/load/paint | −9% | −10%..−8% | −9% | −10% | −9% | −9% | −9% | 🟢 |
| complexLogic/answer/type | −30% | −40%..−20% | −33% | −37% | −31% | −24% | −29% | 🟢 |
| complexLogic/load/paint | −15% | −19%..−11% | −16% | −15% | −15% | −12% | −17% | 🟢 |
| records-10k/load/paint | −14% | −15%..−14% | −14% | −14% | −14% | −15% | −14% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −26%..−17% | −21% | −19% | −21% | −22% | −25% | 🟢 |
| records-10k/records/sort-header@orders | −23% | −28%..−17% | −26% | −22% | −21% | −25% | −19% | 🟢 |

## Counters (information)
- calculations/load/paint (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/type (1D): jsHeapGrowth 319.51 → 339.9 (heap)
- complexLogic/answer/type (7D): jsHeapGrowth 316.78 → 337.78 (heap)
- complexLogic/answer/type (30D): conditionRuns 52 → 48 (work), expressionRuns 256 → 222 (work), jsHeapGrowth 343.65 → 339.66 (heap)
- complexLogic/load/paint (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/paint (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- manyPages/pages/next10 (1D): jsHeapGrowth 199.98 → 201.86 (heap)
- manyPages/pages/next10 (7D): jsHeapGrowth 199.12 → 200.14 (heap)
- manyPages/pages/next10 (30D): jsHeapGrowth 199.94 → 200.68 (heap)
- records-10k/load/paint (30D): conditionRuns 40080 → 20070 (work), expressionRuns 80940 → 60722 (work)
- records-10k/records/edit-cell@orders (1D): jsHeapGrowth 79.53 → 78.38 (heap)
- records-10k/records/edit-cell@orders (7D): jsHeapGrowth 75.93 → 81.35 (heap)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work), jsHeapGrowth 71.76 → 78.14 (heap)
- records-10k/records/sort-header@orders (1D): blinkHeapGrowth 70.43 → 69.54 (heap)
- records-10k/records/sort-header@orders (30D): blinkHeapGrowth 31.15 → 77.39 (heap)
- records-1k/load/paint (30D): conditionRuns 4080 → 2070 (work), expressionRuns 8940 → 6722 (work)
- records-plain/records/sort-header@orders30 (1D): jsHeapGrowth 186.27 → 188.68 (heap)
- records-plain/records/sort-header@orders30 (7D): jsHeapGrowth 186.18 → 188.31 (heap)
- records-plain/records/sort-header@orders30 (30D): jsHeapGrowth 172.46 → 188.35 (heap)
- records-plain/records/sort-header@ordersPaged (1D): jsHeapGrowth 110.93 → 109.39 (heap), blinkHeapGrowth 9.83 → 9.87 (heap)
- records-plain/records/sort-header@ordersPaged (7D): jsHeapGrowth 105.31 → 109.63 (heap), blinkHeapGrowth 9.94 → 9.87 (heap)
- records-plain/records/sort-header@ordersPaged (30D): jsHeapGrowth 99.07 → 109.38 (heap), blinkHeapGrowth 10.01 → 9.87 (heap)

Δ = today / build − 1.
