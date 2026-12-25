# survey-creator · angular · 25.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51713689395

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 155 | +1% | −3% | +1% |
| huge/designer/expand-all | 384 | +1% | +1% | −8% |
| huge/designer/object-selector | 1869 | −2% | +1% | 0% |
| huge/edit/add-question | 133 | +2% | −1% | 🟢 **−19%** |
| huge/load/paint | 942 | +1% | 0% | +2% |
| huge/select/element@q3978 | 351 | −1% | 0% | 🟢 **−23%** |
| huge/tabs/designer | 399 | −2% | +1% | +1% |
| huge/tabs/preview | 1023 | +2% | +1% | −3% |
| huge/tabs/translation | 246 | +1% | 0% | 🟢 **−13%** |
| typical/edit/title-type | 119 | −1% | +11% | +8% |
| typical/load/paint | 652 | 0% | +3% | +3% |
| typical/select/element@matrixdynamic1 | 111 | −1% | +2% | −1% |
| typical/tabs/theme | 439 | +1% | +1% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/title-type | +11% | +1%..+27% | +9% | +11% | +12% | +25% | +10% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −19% | −29%..−7% | −21% | −20% | −24% | −10% | −19% | 🟢 |
| huge/select/element@q3978 | −23% | −25%..−18% | −23% | −22% | −23% | −19% | −21% | 🟢 |
| huge/tabs/translation | −13% | −14%..−13% | −14% | −13% | −13% | −13% | −13% | 🟢 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/title-type (30D): expressionRuns 256 → 240 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
