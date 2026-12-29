# survey-creator · angular · 29.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52437647953

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 97.9 | +3% | −3% | +5% |
| huge/designer/expand-all | 279 | 0% | 0% | +2% |
| huge/designer/object-selector | 1205 | −1% | 0% | 0% |
| huge/edit/add-question | 200 | +1% | −1% | 🟢 **−19%** |
| huge/load/paint | 697 | 0% | +2% | +3% |
| huge/select/element@q3978 | 322 | 0% | +1% | 🟢 **−22%** |
| huge/tabs/designer | 222 | +1% | +3% | +4% |
| huge/tabs/preview | 619 | +1% | +1% | +2% |
| huge/tabs/translation | 247 | +2% | +3% | 🟢 **−32%** |
| typical/edit/title-type | 93.6 | +1% | +12% | +20% |
| typical/load/paint | 403 | 0% | +5% | +5% |
| typical/select/element@matrixdynamic1 | 152 | +1% | +2% | +3% |
| typical/tabs/theme | 442 | 0% | 0% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/title-type | +12% | −3%..+26% | +18% | 0% | +11% | +12% | +12% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −19% | −27%..−12% | −18% | −24% | −24% | −17% | −18% | 🟢 |
| huge/select/element@q3978 | −22% | −24%..−20% | −21% | −21% | −22% | −23% | −23% | 🟢 |
| huge/tabs/translation | −32% | −33%..−30% | −31% | −32% | −31% | −31% | −32% | 🟢 |
| typical/edit/title-type | +20% | +5%..+31% | +18% | +8% | +16% | +23% | +23% | 🔴 |

## Counters (information)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
