# survey-creator · vue3 · 28.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52213718917

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 120 | +1% | 0% | +5% |
| huge/designer/expand-all | 373 | −1% | 0% | +3% |
| huge/designer/object-selector | 1296 | 0% | +1% | +4% |
| huge/edit/add-question | 130 | 0% | +1% | 🟢 **−15%** |
| huge/load/paint | 1009 | −1% | +2% | +3% |
| huge/select/element@q3978 | 297 | 0% | −1% | 🟢 **−25%** |
| huge/tabs/designer | 230 | −1% | 0% | +1% |
| huge/tabs/preview | 1045 | 0% | +1% | +1% |
| huge/tabs/translation | 178 | −2% | +2% | 🟢 **−26%** |
| typical/edit/title-type | 129 | +3% | +9% | +10% |
| typical/load/paint | 342 | 0% | +1% | +3% |
| typical/select/element@matrixdynamic1 | 102 | −1% | +1% | +3% |
| typical/tabs/theme | 549 | 0% | −1% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/title-type | +9% | 0%..+23% | +5% | +15% | +10% | +18% | +7% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −15% | −19%..−13% | −18% | −17% | −15% | −14% | −15% | 🟢 |
| huge/select/element@q3978 | −25% | −32%..−19% | −24% | −27% | −21% | −27% | −30% | 🟢 |
| huge/tabs/translation | −26% | −38%..−10% | −27% | −22% | −33% | −15% | −28% | 🟢 |
| typical/edit/title-type | +10% | +3%..+21% | +10% | +17% | +14% | +7% | +9% | 🔴 |

## Counters (information)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
