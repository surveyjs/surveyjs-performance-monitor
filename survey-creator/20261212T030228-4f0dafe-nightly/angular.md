# survey-creator · angular · 12.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48922741199

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 97.4 | −1% | −1% | 🟢 **−45%** |
| huge/designer/expand-all | 418 | +1% | 0% | 🟢 **−26%** |
| huge/designer/object-selector | 2163 | 0% | 0% | 🟢 **−27%** |
| huge/edit/add-question | 187 | +1% | +2% | 🟢 **−50%** |
| huge/load/paint | 1102 | −1% | 0% | +3% |
| huge/select/element@q3978 | 351 | 0% | +1% | 🟢 **−37%** |
| huge/tabs/designer | 242 | +2% | +1% | +10% |
| huge/tabs/preview | 679 | 0% | −2% | −7% |
| huge/tabs/translation | 232 | +3% | +1% | 🔴 **+28%** |
| typical/edit/title-type | 63.5 | −1% | 0% | n/a¹ |
| typical/load/paint | 409 | +1% | 0% | +6% |
| typical/select/element@matrixdynamic1 | 87.1 | +1% | +1% | −2% |
| typical/tabs/theme | 579 | 0% | 0% | −3% |

n/a:
- ¹ Error: console.error: TypeError: Cannot read properties of undefined (reading 'canShowKeyboardHints')

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −45% | −47%..−43% | −44% | −45% | −44% | −45% | −46% | 🟢 |
| huge/designer/expand-all | −26% | −30%..−21% | −24% | −27% | −28% | −26% | −23% | 🟢 |
| huge/designer/object-selector | −27% | −29%..−26% | −28% | −27% | −27% | −27% | −27% | 🟢 |
| huge/edit/add-question | −50% | −52%..−49% | −51% | −50% | −50% | −49% | −51% | 🟢 |
| huge/select/element@q3978 | −37% | −39%..−34% | −35% | −36% | −38% | −37% | −38% | 🟢 |
| huge/tabs/translation | +28% | +25%..+32% | +26% | +30% | +30% | +30% | +27% | 🟢 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
