# survey-creator · angular · 26.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51887543831

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 131 | 0% | −1% | +5% |
| huge/designer/expand-all | 440 | +1% | +2% | +3% |
| huge/designer/object-selector | 1334 | +3% | −2% | −1% |
| huge/edit/add-question | 139 | +1% | 0% | 🟢 **−16%** |
| huge/load/paint | 720 | +1% | +1% | +3% |
| huge/select/element@q3978 | 312 | 0% | −1% | 🟢 **−22%** |
| huge/tabs/designer | 244 | +2% | +3% | +3% |
| huge/tabs/preview | 1171 | 0% | +2% | −3% |
| huge/tabs/translation | 290 | +6% | +2% | 🟢 **−28%** |
| typical/edit/title-type | 103 | +1% | +12% | +15% |
| typical/load/paint | 404 | +1% | +3% | +3% |
| typical/select/element@matrixdynamic1 | 112 | −1% | 0% | −2% |
| typical/tabs/theme | 495 | 0% | +1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/title-type | +12% | −13%..+44% | +22% | +25% | +2% | +20% | −4% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −16% | −20%..−9% | −13% | −11% | −18% | −15% | −16% | 🟢 |
| huge/select/element@q3978 | −22% | −28%..−19% | −21% | −26% | −23% | −22% | −26% | 🟢 |
| huge/tabs/translation | −28% | −31%..−25% | −29% | −29% | −26% | −26% | −28% | 🟢 |
| typical/edit/title-type | +15% | −3%..+32% | +10% | +4% | +17% | +10% | +27% | 🔴 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/title-type (30D): expressionRuns 256 → 240 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
