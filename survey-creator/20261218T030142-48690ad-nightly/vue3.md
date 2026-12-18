# survey-creator · vue3 · 18.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50213910499

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 150 | +1% | −2% | −1% |
| huge/designer/expand-all | 357 | +1% | +1% | −5% |
| huge/designer/object-selector | 1608 | −1% | 0% | +2% |
| huge/edit/add-question | 178 | −1% | +1% | 🟢 **−18%** |
| huge/load/paint | 777 | 0% | +1% | +4% |
| huge/select/element@q3978 | 299 | 0% | 0% | 🟢 **−38%** |
| huge/tabs/designer | 181 | +4% | 0% | −1% |
| huge/tabs/preview | 1231 | 0% | 0% | −3% |
| huge/tabs/translation | 178 | +3% | 🟢 **−23%** | −10% |
| typical/edit/title-type | 73.6 | +2% | +2% | −9% |
| typical/load/paint | 564 | +1% | +2% | +2% |
| typical/select/element@matrixdynamic1 | 94.1 | −2% | 0% | −5% |
| typical/tabs/theme | 667 | 0% | −1% | −3% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −23% | −29%..−18% | −23% | −20% | −27% | −24% | −26% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −18% | −21%..−13% | −19% | −17% | −16% | −18% | −15% | 🟢 |
| huge/select/element@q3978 | −38% | −43%..−34% | −38% | −39% | −43% | −38% | −37% | 🟢 |
| huge/tabs/translation | −10% | −19%..+1% | −5% | −7% | −17% | −8% | −12% | 🔴 |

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
