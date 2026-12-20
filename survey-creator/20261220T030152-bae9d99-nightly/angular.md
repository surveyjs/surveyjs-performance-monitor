# survey-creator · angular · 20.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50573367520

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 155 | 0% | +2% | 0% |
| huge/designer/expand-all | 417 | 0% | 0% | −8% |
| huge/designer/object-selector | 1338 | 0% | +1% | +1% |
| huge/edit/add-question | 214 | +2% | +1% | 🟢 **−13%** |
| huge/load/paint | 1318 | 0% | +1% | +2% |
| huge/select/element@q3978 | 349 | 0% | −1% | 🟢 **−23%** |
| huge/tabs/designer | 390 | −1% | 0% | +2% |
| huge/tabs/preview | 848 | 0% | 0% | −3% |
| huge/tabs/translation | 251 | 0% | 🟢 **−34%** | 🟢 **−14%** |
| typical/edit/title-type | 67.9 | −3% | 0% | −4% |
| typical/load/paint | 388 | 0% | +1% | +1% |
| typical/select/element@matrixdynamic1 | 93.4 | +1% | +1% | −2% |
| typical/tabs/theme | 600 | −1% | −1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −34% | −35%..−33% | −34% | −34% | −34% | −34% | −33% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −13% | −19%..−8% | −15% | −15% | −16% | −12% | −10% | 🟢 |
| huge/select/element@q3978 | −23% | −26%..−19% | −21% | −22% | −23% | −24% | −24% | 🟢 |
| huge/tabs/translation | −14% | −15%..−12% | −13% | −13% | −14% | −14% | −15% | 🟢 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/load/paint (7D): expressionRuns 48 → 52 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/title-type (30D): expressionRuns 256 → 240 (work)
- typical/load/paint (7D): expressionRuns 51 → 55 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
