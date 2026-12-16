# survey-creator · angular · 16.12.2026 03:01 UTC

> not run (worker failed): vue3 huge/designer/object-selector https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49706474939/job/153119594195 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49706474939

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 143 | −1% | −1% | 🟢 **−45%** |
| huge/designer/expand-all | 351 | 0% | +2% | 🟢 **−25%** |
| huge/designer/object-selector | 2181 | 0% | +1% | 🟢 **−27%** |
| huge/edit/add-question | 137 | 0% | −1% | 🟢 **−48%** |
| huge/load/paint | 1282 | 0% | 0% | +5% |
| huge/select/element@q3978 | 283 | +2% | −1% | 🟢 **−37%** |
| huge/tabs/designer | 377 | +3% | 0% | +8% |
| huge/tabs/preview | 974 | 0% | 0% | 🟢 **−11%** |
| huge/tabs/translation | 218 | +1% | 🟢 **−32%** | 🟢 **−15%** |
| typical/edit/title-type | 137 | 0% | +3% | n/a¹ |
| typical/load/paint | 532 | −1% | 0% | +3% |
| typical/select/element@matrixdynamic1 | 96.4 | +2% | 0% | −3% |
| typical/tabs/theme | 746 | 0% | −1% | −3% |

n/a:
- ¹ Error: console.error: TypeError: Cannot read properties of undefined (reading 'canShowKeyboardHints')

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −32% | −34%..−28% | −29% | −31% | −32% | −32% | −31% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −45% | −48%..−41% | −43% | −45% | −45% | −48% | −44% | 🟢 |
| huge/designer/expand-all | −25% | −29%..−22% | −28% | −23% | −24% | −27% | −26% | 🟢 |
| huge/designer/object-selector | −27% | −29%..−25% | −27% | −27% | −28% | −25% | −27% | 🟢 |
| huge/edit/add-question | −48% | −51%..−45% | −46% | −50% | −47% | −49% | −48% | 🟢 |
| huge/select/element@q3978 | −37% | −39%..−35% | −36% | −38% | −37% | −38% | −37% | 🟢 |
| huge/tabs/preview | −11% | −12%..−8% | −9% | −11% | −11% | −9% | −10% | 🟢 |
| huge/tabs/translation | −15% | −21%..−7% | −8% | −14% | −16% | −17% | −15% | 🟢 |

## Counters (information)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
