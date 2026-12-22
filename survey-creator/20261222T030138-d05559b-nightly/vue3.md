# survey-creator · vue3 · 22.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50959265997

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 97.4 | −1% | +3% | +4% |
| huge/designer/expand-all | 243 | +1% | 0% | −6% |
| huge/designer/object-selector | 1705 | −3% | −4% | +2% |
| huge/edit/add-question | 151 | +3% | +4% | 🟢 **−16%** |
| huge/load/paint | 989 | 0% | 0% | +1% |
| huge/select/element@q3978 | 313 | +2% | 0% | 🟢 **−25%** |
| huge/tabs/designer | 185 | −1% | 0% | +2% |
| huge/tabs/preview | 643 | −1% | +2% | −2% |
| huge/tabs/translation | 157 | +1% | 0% | 🟢 **−10%** |
| typical/edit/title-type | 147 | −2% | +6% | −14% |
| typical/load/paint | 342 | −1% | +1% | +3% |
| typical/select/element@matrixdynamic1 | 119 | +3% | +1% | −2% |
| typical/tabs/theme | 697 | +1% | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −16% | −24%..−6% | −20% | −15% | −11% | −11% | −20% | 🟢 |
| huge/select/element@q3978 | −25% | −26%..−23% | −24% | −25% | −25% | −24% | −25% | 🟢 |
| huge/tabs/translation | −10% | −13%..−8% | −9% | −10% | −10% | −12% | −10% | 🟢 |
| typical/edit/title-type | −14% | −27%..+5% | −4% | −16% | −9% | −24% | −10% | 🔴 |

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
