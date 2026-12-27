# survey-creator · vue3 · 27.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52047881365

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 122 | 0% | −1% | +3% |
| huge/designer/expand-all | 265 | 0% | −1% | +2% |
| huge/designer/object-selector | 1258 | −1% | +1% | +1% |
| huge/edit/add-question | 196 | +2% | 0% | 🟢 **−16%** |
| huge/load/paint | 623 | +1% | +1% | +3% |
| huge/select/element@q3978 | 283 | +1% | +1% | 🟢 **−26%** |
| huge/tabs/designer | 235 | +1% | +3% | 0% |
| huge/tabs/preview | 736 | −1% | +2% | 0% |
| huge/tabs/translation | 167 | −1% | +1% | 🟢 **−28%** |
| typical/edit/title-type | 93 | −6% | +14% | +15% |
| typical/load/paint | 335 | 0% | +2% | +3% |
| typical/select/element@matrixdynamic1 | 130 | +2% | +1% | +3% |
| typical/tabs/theme | 539 | +1% | 0% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/title-type | +14% | −10%..+35% | +8% | +20% | +22% | −5% | +7% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −16% | −23%..−8% | −13% | −17% | −12% | −22% | −16% | 🟢 |
| huge/select/element@q3978 | −26% | −29%..−23% | −26% | −26% | −28% | −25% | −25% | 🟢 |
| huge/tabs/translation | −28% | −30%..−27% | −28% | −28% | −28% | −29% | −29% | 🟢 |
| typical/edit/title-type | +15% | −1%..+35% | +7% | +10% | +25% | +13% | +26% | 🔴 |

## Counters (information)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
