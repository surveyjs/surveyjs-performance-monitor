# survey-creator · angular · 13.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49059409288

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 125 | = today | 0% | 🟢 **−44%** |
| huge/designer/expand-all | 315 | = today | −1% | 🟢 **−28%** |
| huge/designer/object-selector | 1623 | = today | +1% | 🟢 **−31%** |
| huge/edit/add-question | 178 | = today | −2% | 🟢 **−50%** |
| huge/load/paint | 815 | = today | −1% | +4% |
| huge/select/element@q3978 | 299 | = today | +1% | 🟢 **−40%** |
| huge/tabs/designer | 406 | = today | 0% | +11% |
| huge/tabs/preview | 1148 | = today | −1% | 🟢 **−10%** |
| huge/tabs/translation | 409 | = today | +1% | 🔴 **+27%** |
| typical/edit/title-type | 110 | = today | 0% | n/a¹ |
| typical/load/paint | 410 | = today | +3% | +4% |
| typical/select/element@matrixdynamic1 | 106 | = today | +1% | −4% |
| typical/tabs/theme | 778 | = today | +1% | −4% |

n/a:
- ¹ Error: console.error: TypeError: Cannot read properties of undefined (reading 'canShowKeyboardHints')

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −44% | −45%..−42% | −42% | −44% | −43% | −44% | −44% | 🟢 |
| huge/designer/expand-all | −28% | −31%..−26% | −26% | −28% | −29% | −29% | −30% | 🟢 |
| huge/designer/object-selector | −31% | −33%..−29% | −31% | −32% | −30% | −31% | −32% | 🟢 |
| huge/edit/add-question | −50% | −52%..−47% | −50% | −51% | −50% | −50% | −48% | 🟢 |
| huge/select/element@q3978 | −40% | −44%..−36% | −38% | −39% | −41% | −43% | −39% | 🟢 |
| huge/tabs/preview | −10% | −11%..−10% | −10% | −11% | −11% | −10% | −10% | 🟢 |
| huge/tabs/translation | +27% | +25%..+30% | +26% | +27% | +30% | +28% | +27% | 🟢 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
