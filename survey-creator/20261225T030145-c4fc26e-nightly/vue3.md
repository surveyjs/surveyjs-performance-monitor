# survey-creator · vue3 · 25.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51713689395

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 127 | −1% | +1% | +2% |
| huge/designer/expand-all | 295 | +3% | +1% | −5% |
| huge/designer/object-selector | 2048 | −1% | +1% | +2% |
| huge/edit/add-question | 120 | +1% | −1% | 🟢 **−14%** |
| huge/load/paint | 843 | +3% | +2% | +3% |
| huge/select/element@q3978 | 302 | 0% | 0% | 🟢 **−25%** |
| huge/tabs/designer | 170 | 0% | −1% | +1% |
| huge/tabs/preview | 873 | +1% | +1% | −2% |
| huge/tabs/translation | 246 | 0% | −1% | 🟢 **−14%** |
| typical/edit/title-type | 114 | +1% | +12% | +7% |
| typical/load/paint | 342 | +2% | 0% | +2% |
| typical/select/element@matrixdynamic1 | 128 | +1% | +2% | 0% |
| typical/tabs/theme | 573 | +1% | +2% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/title-type | +12% | −5%..+30% | +22% | +11% | 0% | +16% | +8% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −14% | −19%..−11% | −13% | −16% | −18% | −15% | −14% | 🟢 |
| huge/select/element@q3978 | −25% | −27%..−23% | −26% | −27% | −25% | −24% | −25% | 🟢 |
| huge/tabs/translation | −14% | −15%..−12% | −14% | −12% | −14% | −13% | −15% | 🟢 |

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
