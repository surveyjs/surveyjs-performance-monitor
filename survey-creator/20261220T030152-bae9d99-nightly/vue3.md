# survey-creator · vue3 · 20.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50573367520

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 127 | −2% | +4% | +5% |
| huge/designer/expand-all | 290 | −1% | +2% | −8% |
| huge/designer/object-selector | 1225 | +1% | +2% | +1% |
| huge/edit/add-question | 124 | −2% | 0% | 🟢 **−15%** |
| huge/load/paint | 588 | 0% | +1% | +2% |
| huge/select/element@q3978 | 331 | −1% | −1% | 🟢 **−25%** |
| huge/tabs/designer | 265 | +2% | +1% | +3% |
| huge/tabs/preview | 627 | 0% | 0% | −2% |
| huge/tabs/translation | 265 | −1% | 🟢 **−27%** | −8% |
| typical/edit/title-type | 65.3 | −2% | −1% | −4% |
| typical/load/paint | 425 | −4% | +1% | +1% |
| typical/select/element@matrixdynamic1 | 124 | 0% | +2% | −4% |
| typical/tabs/theme | 531 | +1% | −1% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −27% | −29%..−25% | −27% | −28% | −25% | −26% | −28% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −15% | −21%..−10% | −19% | −15% | −17% | −14% | −13% | 🟢 |
| huge/select/element@q3978 | −25% | −29%..−21% | −23% | −23% | −24% | −27% | −27% | 🟢 |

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
