# survey-creator · vue3 · 29.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52437647953

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 135 | −1% | −1% | +4% |
| huge/designer/expand-all | 296 | −1% | +2% | +4% |
| huge/designer/object-selector | 1691 | +2% | +1% | +3% |
| huge/edit/add-question | 112 | +1% | −1% | 🟢 **−23%** |
| huge/load/paint | 605 | 0% | 0% | +2% |
| huge/select/element@q3978 | 342 | −1% | 0% | 🟢 **−22%** |
| huge/tabs/designer | 206 | +2% | +2% | −1% |
| huge/tabs/preview | 865 | −1% | 0% | +1% |
| huge/tabs/translation | 223 | −2% | +1% | 🟢 **−26%** |
| typical/edit/title-type | 73.3 | 0% | +14% | +13% |
| typical/load/paint | 530 | 0% | 0% | +4% |
| typical/select/element@matrixdynamic1 | 100 | +2% | +4% | +5% |
| typical/tabs/theme | 552 | 0% | +1% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/title-type | +14% | +7%..+22% | +16% | +13% | +19% | +9% | +15% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −23% | −27%..−19% | −22% | −25% | −21% | −26% | −23% | 🟢 |
| huge/select/element@q3978 | −22% | −26%..−17% | −18% | −24% | −22% | −23% | −22% | 🟢 |
| huge/tabs/translation | −26% | −29%..−24% | −28% | −25% | −27% | −28% | −27% | 🟢 |

## Counters (information)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
