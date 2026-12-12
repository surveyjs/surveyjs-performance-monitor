# survey-creator · vue3 · 12.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48922741199

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 131 | +3% | −1% | +4% |
| huge/designer/expand-all | 295 | +1% | −4% | −9% |
| huge/designer/object-selector | 2047 | 0% | +1% | +2% |
| huge/edit/add-question | 125 | 0% | +2% | 🟢 **−16%** |
| huge/load/paint | 1143 | 0% | 0% | +4% |
| huge/select/element@q3978 | 273 | −1% | −2% | 🟢 **−38%** |
| huge/tabs/designer | 191 | −1% | +1% | +3% |
| huge/tabs/preview | 709 | 0% | +1% | −9% |
| huge/tabs/translation | 356 | 0% | −2% | 🔴 **+23%** |
| typical/edit/title-type | 68.3 | 0% | +1% | −9% |
| typical/load/paint | 545 | 0% | 0% | +3% |
| typical/select/element@matrixdynamic1 | 127 | +2% | 0% | −2% |
| typical/tabs/theme | 465 | 0% | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −16% | −20%..−10% | −13% | −18% | −13% | −15% | −17% | 🟢 |
| huge/select/element@q3978 | −38% | −39%..−36% | −38% | −37% | −39% | −37% | −38% | 🟢 |
| huge/tabs/translation | +23% | +20%..+26% | +25% | +24% | +21% | +23% | +24% | 🟢 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
