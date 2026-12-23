# survey-creator · angular · 23.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51233646468

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 112 | +3% | +1% | +1% |
| huge/designer/expand-all | 382 | +2% | 0% | −7% |
| huge/designer/object-selector | 1285 | 0% | −1% | −1% |
| huge/edit/add-question | 131 | −1% | −1% | 🟢 **−14%** |
| huge/load/paint | 763 | +1% | +1% | −4% |
| huge/select/element@q3978 | 309 | −2% | −1% | 🟢 **−25%** |
| huge/tabs/designer | 390 | −1% | +1% | +1% |
| huge/tabs/preview | 1067 | 0% | 0% | −4% |
| huge/tabs/translation | 211 | +1% | +2% | 🟢 **−11%** |
| typical/edit/title-type | 117 | +11% | +10% | +9% |
| typical/load/paint | 554 | +2% | +2% | +3% |
| typical/select/element@matrixdynamic1 | 81.4 | +1% | +2% | 0% |
| typical/tabs/theme | 803 | +2% | 0% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/title-type | +11% | +6%..+17% | +9% | +11% | +14% | +8% | +14% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −14% | −20%..−10% | −18% | −16% | −12% | −15% | −13% | 🟢 |
| huge/select/element@q3978 | −25% | −31%..−20% | −24% | −26% | −22% | −28% | −28% | 🟢 |
| huge/tabs/translation | −11% | −16%..−8% | −10% | −14% | −12% | −10% | −14% | 🟢 |
| typical/edit/title-type | +9% | +1%..+22% | +12% | +19% | +11% | +7% | +6% | 🔴 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/load/paint (7D): expressionRuns 48 → 52 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/title-type (30D): expressionRuns 256 → 240 (work)
- typical/load/paint (7D): expressionRuns 51 → 55 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
