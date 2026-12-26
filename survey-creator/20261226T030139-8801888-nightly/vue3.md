# survey-creator · vue3 · 26.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51887543831

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 125 | +2% | 0% | +6% |
| huge/designer/expand-all | 325 | −1% | +2% | +4% |
| huge/designer/object-selector | 1612 | 0% | +1% | +1% |
| huge/edit/add-question | 113 | 0% | −2% | 🟢 **−13%** |
| huge/load/paint | 632 | 0% | +2% | +3% |
| huge/select/element@q3978 | 282 | 0% | 0% | 🟢 **−26%** |
| huge/tabs/designer | 304 | +2% | 0% | +1% |
| huge/tabs/preview | 1231 | 0% | +2% | −2% |
| huge/tabs/translation | 211 | +1% | 0% | 🟢 **−25%** |
| typical/edit/title-type | 136 | +2% | +11% | +7% |
| typical/load/paint | 584 | 0% | 0% | +2% |
| typical/select/element@matrixdynamic1 | 122 | −1% | +2% | −2% |
| typical/tabs/theme | 699 | 0% | +1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −13% | −19%..−8% | −15% | −16% | −14% | −14% | −10% | 🟢 |
| huge/select/element@q3978 | −26% | −28%..−22% | −27% | −25% | −24% | −26% | −23% | 🟢 |
| huge/tabs/translation | −25% | −29%..−22% | −24% | −27% | −24% | −26% | −28% | 🟢 |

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
