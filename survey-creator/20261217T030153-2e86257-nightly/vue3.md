# survey-creator · vue3 · 17.12.2026 03:01 UTC

> not run (worker failed): survey-creator-js huge/designer/collapse-all https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49964121621/job/154009393505 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49964121621

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 104 | −1% | 0% | +3% |
| huge/designer/expand-all | 243 | 0% | +2% | −8% |
| huge/designer/object-selector | 1644 | 0% | 0% | 0% |
| huge/edit/add-question | 142 | +1% | −1% | 🟢 **−18%** |
| huge/load/paint | 1002 | 0% | −1% | +3% |
| huge/select/element@q3978 | 340 | +1% | +1% | 🟢 **−37%** |
| huge/tabs/designer | 180 | 0% | 0% | +2% |
| huge/tabs/preview | 799 | +1% | 0% | −6% |
| huge/tabs/translation | 216 | −1% | 🟢 **−26%** | −10% |
| typical/edit/title-type | 104 | +1% | +1% | −7% |
| typical/load/paint | 423 | 0% | +1% | +4% |
| typical/select/element@matrixdynamic1 | 124 | 0% | +1% | −3% |
| typical/tabs/theme | 451 | 0% | −1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −26% | −30%..−21% | −29% | −24% | −27% | −24% | −25% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −18% | −25%..−13% | −18% | −16% | −23% | −22% | −17% | 🟢 |
| huge/select/element@q3978 | −37% | −37%..−36% | −37% | −36% | −36% | −36% | −36% | 🟢 |

## Counters (information)
- huge/load/paint (1D): expressionRuns 48 → 52 (work)
- huge/load/paint (7D): expressionRuns 48 → 52 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (1D): expressionRuns 51 → 55 (work)
- typical/load/paint (7D): expressionRuns 51 → 55 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
