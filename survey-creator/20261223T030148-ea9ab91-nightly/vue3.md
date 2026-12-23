# survey-creator · vue3 · 23.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51233646468

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 127 | −2% | +2% | +2% |
| huge/designer/expand-all | 352 | +1% | +1% | −6% |
| huge/designer/object-selector | 1310 | +4% | +3% | +5% |
| huge/edit/add-question | 125 | 0% | +2% | 🟢 **−13%** |
| huge/load/paint | 1142 | 0% | +1% | +2% |
| huge/select/element@q3978 | 303 | −1% | +3% | 🟢 **−27%** |
| huge/tabs/designer | 294 | +1% | 0% | +2% |
| huge/tabs/preview | 869 | 0% | +1% | −4% |
| huge/tabs/translation | 178 | −1% | −2% | −12% |
| typical/edit/title-type | 73.2 | +11% | +7% | +6% |
| typical/load/paint | 530 | +2% | +2% | +4% |
| typical/select/element@matrixdynamic1 | 85 | +1% | +1% | −2% |
| typical/tabs/theme | 711 | 0% | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −13% | −13%..−12% | −12% | −12% | −13% | −13% | −13% | 🟢 |
| huge/select/element@q3978 | −27% | −31%..−22% | −29% | −28% | −26% | −26% | −24% | 🟢 |
| huge/tabs/translation | −12% | −25%..+3% | −1% | −17% | −19% | −9% | −13% | 🔴 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/load/paint (7D): expressionRuns 48 → 52 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/title-type (30D): expressionRuns 256 → 240 (work)
- typical/load/paint (7D): expressionRuns 51 → 55 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
