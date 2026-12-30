# survey-creator · angular · 30.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52667490071

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 95.9 | build failed | +2% | +9% |
| huge/designer/expand-all | 427 | build failed | +3% | +2% |
| huge/designer/object-selector | 1640 | build failed | −2% | 0% |
| huge/edit/add-question | 134 | build failed | +1% | 🟢 **−16%** |
| huge/load/paint | 802 | build failed | +1% | +2% |
| huge/select/element@q3978 | 304 | build failed | −1% | 🟢 **−26%** |
| huge/tabs/designer | 400 | build failed | +2% | +2% |
| huge/tabs/preview | 1008 | build failed | +2% | +1% |
| huge/tabs/translation | 275 | build failed | +4% | 🟢 **−29%** |
| typical/edit/title-type | 65.6 | build failed | +1% | +18% |
| typical/load/paint | 664 | build failed | +1% | +3% |
| typical/select/element@matrixdynamic1 | 108 | build failed | 0% | +3% |
| typical/tabs/theme | 495 | build failed | −1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −16% | −21%..−9% | −16% | −19% | −14% | −14% | −11% | 🟢 |
| huge/select/element@q3978 | −26% | −31%..−21% | −23% | −24% | −28% | −26% | −28% | 🟢 |
| huge/tabs/translation | −29% | −32%..−27% | −31% | −28% | −30% | −28% | −29% | 🟢 |
| typical/edit/title-type | +18% | +8%..+24% | +19% | +18% | +13% | +19% | +11% | 🔴 |

## Counters (information)
- huge/edit/add-question (7D): surveysCreated 2 → 1 (work)
- huge/edit/add-question (30D): surveysCreated 2 → 1 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

## 1D: the build job failed

Δ = today / build − 1.
