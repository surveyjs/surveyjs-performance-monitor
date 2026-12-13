# survey-creator · vue3 · 13.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49059409288

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 153 | = today | +2% | +3% |
| huge/designer/expand-all | 252 | = today | −1% | −8% |
| huge/designer/object-selector | 2020 | = today | +2% | +1% |
| huge/edit/add-question | 176 | = today | 0% | 🟢 **−15%** |
| huge/load/paint | 610 | = today | 0% | +5% |
| huge/select/element@q3978 | 333 | = today | +1% | 🟢 **−38%** |
| huge/tabs/designer | 179 | = today | +2% | −2% |
| huge/tabs/preview | 675 | = today | −1% | 🟢 **−11%** |
| huge/tabs/translation | 369 | = today | −2% | 🔴 **+24%** |
| typical/edit/title-type | 66.8 | = today | +2% | −8% |
| typical/load/paint | 439 | = today | 0% | +3% |
| typical/select/element@matrixdynamic1 | 120 | = today | 0% | −2% |
| typical/tabs/theme | 450 | = today | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −15% | −19%..−11% | −13% | −16% | −17% | −14% | −16% | 🟢 |
| huge/select/element@q3978 | −38% | −43%..−33% | −34% | −38% | −37% | −39% | −41% | 🟢 |
| huge/tabs/preview | −11% | −14%..−6% | −11% | −10% | −7% | −11% | −12% | 🟢 |
| huge/tabs/translation | +24% | +20%..+26% | +25% | +22% | +24% | +23% | +22% | 🟢 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
