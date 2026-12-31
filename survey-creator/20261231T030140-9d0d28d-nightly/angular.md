# survey-creator · angular · 31.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52890648173

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 130 | +2% | +4% | +6% |
| huge/designer/expand-all | 428 | +2% | +3% | +6% |
| huge/designer/object-selector | 1609 | +1% | −1% | 0% |
| huge/edit/add-question | 137 | +2% | 0% | 🟢 **−28%** |
| huge/load/paint | 712 | 0% | +1% | +4% |
| huge/select/element@q3978 | 314 | −1% | +1% | 🟢 **−25%** |
| huge/tabs/designer | 256 | +3% | +3% | +2% |
| huge/tabs/preview | 914 | 0% | +2% | +1% |
| huge/tabs/translation | 221 | +1% | +4% | 🟢 **−29%** |
| typical/edit/title-type | 79 | −6% | +1% | +18% |
| typical/load/paint | 636 | 0% | +1% | +4% |
| typical/select/element@matrixdynamic1 | 95.4 | +1% | −1% | +5% |
| typical/tabs/theme | 585 | 0% | +1% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −28% | −42%..−12% | −30% | −27% | −39% | −25% | −20% | 🟢 |
| huge/select/element@q3978 | −25% | −28%..−20% | −23% | −27% | −23% | −22% | −25% | 🟢 |
| huge/tabs/translation | −29% | −31%..−25% | −30% | −29% | −27% | −27% | −28% | 🟢 |
| typical/edit/title-type | +18% | +3%..+34% | +24% | +15% | +21% | +22% | +6% | 🔴 |

## Counters (information)
- huge/edit/add-question (7D): surveysCreated 2 → 1 (work)
- huge/edit/add-question (30D): surveysCreated 2 → 1 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
