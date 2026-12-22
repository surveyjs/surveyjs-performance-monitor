# survey-creator · angular · 22.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50959265997

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 96.4 | 0% | −1% | −1% |
| huge/designer/expand-all | 351 | −1% | −2% | −8% |
| huge/designer/object-selector | 1403 | 0% | −1% | +1% |
| huge/edit/add-question | 161 | +2% | −2% | −18% |
| huge/load/paint | 1297 | 0% | +1% | +2% |
| huge/select/element@q3978 | 344 | 0% | +1% | 🟢 **−23%** |
| huge/tabs/designer | 394 | 0% | +1% | +1% |
| huge/tabs/preview | 863 | −1% | 0% | −3% |
| huge/tabs/translation | 165 | −1% | +1% | −8% |
| typical/edit/title-type | 66.8 | +2% | +1% | −3% |
| typical/load/paint | 622 | −1% | 0% | +1% |
| typical/select/element@matrixdynamic1 | 135 | 0% | 0% | −2% |
| typical/tabs/theme | 641 | −1% | +1% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −18% | −29%..−2% | −13% | −8% | −22% | −17% | −24% | 🔴 |
| huge/select/element@q3978 | −23% | −26%..−20% | −26% | −22% | −23% | −22% | −23% | 🟢 |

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
