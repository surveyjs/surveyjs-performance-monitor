# survey-creator · vue3 · 19.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50435078368

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 96.5 | −1% | +1% | 0% |
| huge/designer/expand-all | 346 | −1% | 0% | −6% |
| huge/designer/object-selector | 1246 | +2% | −1% | +3% |
| huge/edit/add-question | 144 | +2% | +3% | 🟢 **−16%** |
| huge/load/paint | 1203 | 0% | 0% | +3% |
| huge/select/element@q3978 | 302 | −1% | +1% | 🟢 **−26%** |
| huge/tabs/designer | 240 | 0% | +1% | +2% |
| huge/tabs/preview | 674 | −1% | +2% | −3% |
| huge/tabs/translation | 269 | 0% | 🟢 **−26%** | 🟢 **−9%** |
| typical/edit/title-type | 124 | 0% | +6% | −10% |
| typical/load/paint | 565 | 0% | +2% | +2% |
| typical/select/element@matrixdynamic1 | 72 | +1% | +1% | −1% |
| typical/tabs/theme | 682 | +1% | 0% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −26% | −29%..−24% | −26% | −27% | −25% | −26% | −28% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −16% | −20%..−12% | −16% | −19% | −17% | −16% | −14% | 🟢 |
| huge/select/element@q3978 | −26% | −28%..−23% | −23% | −25% | −26% | −26% | −27% | 🟢 |
| huge/tabs/translation | −9% | −12%..−7% | −10% | −10% | −9% | −8% | −10% | 🟢 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/load/paint (7D): expressionRuns 48 → 52 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/title-type (30D): expressionRuns 256 → 240 (work)
- typical/load/paint (7D): expressionRuns 51 → 55 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
