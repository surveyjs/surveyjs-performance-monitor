# survey-creator · vue3 · 01.01.2027 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53079441753

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 106 | = today | +4% | +10% |
| huge/designer/expand-all | 375 | = today | 0% | +6% |
| huge/designer/object-selector | 1798 | = today | 0% | 0% |
| huge/edit/add-question | 155 | = today | +6% | 🟢 **−19%** |
| huge/load/paint | 1011 | = today | +1% | +4% |
| huge/select/element@q3978 | 299 | = today | −1% | 🟢 **−25%** |
| huge/tabs/designer | 190 | = today | +1% | +2% |
| huge/tabs/preview | 600 | = today | 0% | +1% |
| huge/tabs/translation | 276 | = today | +5% | 🟢 **−26%** |
| typical/edit/title-type | 92 | = today | +1% | 🔴 **+17%** |
| typical/load/paint | 556 | = today | +1% | +5% |
| typical/select/element@matrixdynamic1 | 132 | = today | +2% | +6% |
| typical/tabs/theme | 734 | = today | −1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | +10% | +7%..+16% | +9% | +9% | +11% | +12% | +14% | 🔴 |
| huge/edit/add-question | −19% | −30%..−12% | −27% | −18% | −25% | −18% | −19% | 🟢 |
| huge/select/element@q3978 | −25% | −29%..−19% | −22% | −27% | −23% | −23% | −27% | 🟢 |
| huge/tabs/translation | −26% | −27%..−24% | −25% | −26% | −26% | −24% | −27% | 🟢 |
| typical/edit/title-type | +17% | +13%..+17% | +16% | +16% | +14% | +16% | +15% | 🟢 |

## Counters (information)
- huge/edit/add-question (7D): surveysCreated 2 → 1 (work)
- huge/edit/add-question (30D): surveysCreated 2 → 1 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)

Δ = today / build − 1.
