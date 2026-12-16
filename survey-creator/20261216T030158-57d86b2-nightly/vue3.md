# survey-creator · vue3 · 16.12.2026 03:01 UTC

> not run (worker failed): vue3 huge/designer/object-selector https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49706474939/job/153119594195 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49706474939

- today — incomplete: 1 unrun (worker failed)
- 1D — incomplete: 1 unrun (worker failed)
- 7D — incomplete: 1 unrun (worker failed)
- 30D — incomplete: 1 unrun (worker failed)

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 137 | −2% | +3% | +2% |
| huge/designer/expand-all | 276 | +3% | +4% | −5% |
| huge/designer/object-selector | n/a | not run | not run | not run |
| huge/edit/add-question | 132 | +3% | −1% | 🟢 **−15%** |
| huge/load/paint | 620 | 0% | 0% | +3% |
| huge/select/element@q3978 | 296 | −2% | 0% | 🟢 **−38%** |
| huge/tabs/designer | 186 | 0% | +1% | +3% |
| huge/tabs/preview | 657 | −1% | −2% | 🟢 **−12%** |
| huge/tabs/translation | 165 | 0% | 🟢 **−27%** | 🟢 **−10%** |
| typical/edit/title-type | 87.5 | −7% | +2% | −5% |
| typical/load/paint | 331 | 0% | +1% | +3% |
| typical/select/element@matrixdynamic1 | 82.7 | −1% | 0% | −1% |
| typical/tabs/theme | 449 | 0% | −1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −27% | −30%..−24% | −26% | −26% | −27% | −29% | −25% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −15% | −18%..−12% | −15% | −15% | −14% | −17% | −16% | 🟢 |
| huge/select/element@q3978 | −38% | −40%..−36% | −37% | −37% | −39% | −38% | −39% | 🟢 |
| huge/tabs/preview | −12% | −18%..−6% | −11% | −12% | −12% | −10% | −17% | 🟢 |
| huge/tabs/translation | −10% | −13%..−7% | −9% | −9% | −8% | −12% | −11% | 🟢 |

## Counters (information)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
