# survey-creator · vue3 · 31.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52890648173

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 131 | +1% | +3% | +11% |
| huge/designer/expand-all | 248 | +1% | +1% | +4% |
| huge/designer/object-selector | 1271 | −1% | −3% | +4% |
| huge/edit/add-question | 121 | 0% | 0% | 🟢 **−24%** |
| huge/load/paint | 610 | +1% | +2% | +3% |
| huge/select/element@q3978 | 278 | +2% | +2% | 🟢 **−25%** |
| huge/tabs/designer | 229 | −1% | +3% | +1% |
| huge/tabs/preview | 623 | 0% | +1% | +1% |
| huge/tabs/translation | 166 | +2% | +3% | 🟢 **−27%** |
| typical/edit/title-type | 79.7 | −1% | +6% | +12% |
| typical/load/paint | 430 | +2% | 0% | +4% |
| typical/select/element@matrixdynamic1 | 73.3 | +1% | +2% | +6% |
| typical/tabs/theme | 748 | 0% | +2% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −24% | −33%..−16% | −30% | −21% | −21% | −24% | −28% | 🟢 |
| huge/select/element@q3978 | −25% | −30%..−21% | −24% | −24% | −26% | −25% | −29% | 🟢 |
| huge/tabs/translation | −27% | −31%..−22% | −29% | −26% | −28% | −24% | −26% | 🟢 |
| typical/edit/title-type | +12% | −3%..+31% | +20% | +15% | +10% | 0% | +18% | 🔴 |

## Counters (information)
- huge/edit/add-question (7D): surveysCreated 2 → 1 (work)
- huge/edit/add-question (30D): surveysCreated 2 → 1 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
