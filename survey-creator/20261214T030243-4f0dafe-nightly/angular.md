# survey-creator · angular · 14.12.2026 03:02 UTC

> not run (worker failed): react typical/edit/title-type https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49202505944/job/151365643339 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49202505944

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 95.1 | = today | +1% | 🟢 **−46%** |
| huge/designer/expand-all | 282 | = today | −1% | 🟢 **−27%** |
| huge/designer/object-selector | 1407 | = today | +1% | 🟢 **−27%** |
| huge/edit/add-question | 138 | = today | +2% | 🟢 **−48%** |
| huge/load/paint | 701 | = today | −1% | +6% |
| huge/select/element@q3978 | 275 | = today | +1% | 🟢 **−38%** |
| huge/tabs/designer | 408 | = today | 0% | +8% |
| huge/tabs/preview | 848 | = today | 0% | 🟢 **−10%** |
| huge/tabs/translation | 215 | = today | 0% | 🔴 **+27%** |
| typical/edit/title-type | 99.6 | = today | −4% | n/a¹ |
| typical/load/paint | 497 | = today | −1% | +4% |
| typical/select/element@matrixdynamic1 | 88.2 | = today | −3% | −7% |
| typical/tabs/theme | 762 | = today | 0% | −3% |

n/a:
- ¹ Error: console.error: TypeError: Cannot read properties of undefined (reading 'canShowKeyboardHints')

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −46% | −48%..−46% | −47% | −46% | −47% | −47% | −47% | 🟢 |
| huge/designer/expand-all | −27% | −29%..−25% | −26% | −27% | −26% | −28% | −26% | 🟢 |
| huge/designer/object-selector | −27% | −29%..−27% | −28% | −28% | −28% | −27% | −28% | 🟢 |
| huge/edit/add-question | −48% | −52%..−46% | −49% | −47% | −51% | −49% | −48% | 🟢 |
| huge/select/element@q3978 | −38% | −42%..−32% | −39% | −33% | −39% | −37% | −38% | 🟢 |
| huge/tabs/preview | −10% | −14%..−7% | −10% | −11% | −11% | −12% | −8% | 🟢 |
| huge/tabs/translation | +27% | +24%..+30% | +25% | +27% | +29% | +28% | +26% | 🟢 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
