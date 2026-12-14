# survey-creator · vue3 · 14.12.2026 03:02 UTC

> not run (worker failed): react typical/edit/title-type https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49202505944/job/151365643339 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49202505944

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 103 | = today | −1% | +1% |
| huge/designer/expand-all | 222 | = today | −2% | −6% |
| huge/designer/object-selector | 1624 | = today | −1% | 0% |
| huge/edit/add-question | 125 | = today | 0% | 🟢 **−15%** |
| huge/load/paint | 615 | = today | 0% | +3% |
| huge/select/element@q3978 | 278 | = today | 0% | 🟢 **−36%** |
| huge/tabs/designer | 250 | = today | −1% | +2% |
| huge/tabs/preview | 856 | = today | 0% | 🟢 **−11%** |
| huge/tabs/translation | 215 | = today | 0% | 🔴 **+27%** |
| typical/edit/title-type | 113 | = today | +1% | −12% |
| typical/load/paint | 333 | = today | −1% | +2% |
| typical/select/element@matrixdynamic1 | 95.9 | = today | +3% | −5% |
| typical/tabs/theme | 715 | = today | 0% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −15% | −20%..−11% | −15% | −19% | −16% | −13% | −15% | 🟢 |
| huge/select/element@q3978 | −36% | −38%..−33% | −36% | −36% | −37% | −36% | −34% | 🟢 |
| huge/tabs/preview | −11% | −12%..−10% | −11% | −11% | −11% | −10% | −11% | 🟢 |
| huge/tabs/translation | +27% | +22%..+33% | +29% | +28% | +27% | +24% | +31% | 🟢 |
| typical/edit/title-type | −12% | −18%..−3% | −4% | −14% | −13% | −11% | −12% | 🔴 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
