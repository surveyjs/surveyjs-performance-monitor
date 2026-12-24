# survey-creator · angular · 24.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51496618265

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 103 | +1% | −1% | −1% |
| huge/designer/expand-all | 426 | +3% | +2% | −7% |
| huge/designer/object-selector | 1200 | +1% | 0% | −2% |
| huge/edit/add-question | 193 | −1% | 0% | 🟢 **−15%** |
| huge/load/paint | 710 | 0% | 0% | +3% |
| huge/select/element@q3978 | 312 | +1% | −1% | 🟢 **−24%** |
| huge/tabs/designer | 242 | −1% | +2% | −1% |
| huge/tabs/preview | 629 | +1% | −1% | −2% |
| huge/tabs/translation | 208 | −1% | +1% | 🟢 **−9%** |
| typical/edit/title-type | 76.6 | +3% | +13% | +6% |
| typical/load/paint | 628 | 0% | +3% | +2% |
| typical/select/element@matrixdynamic1 | 96.1 | +1% | 0% | 0% |
| typical/tabs/theme | 587 | −1% | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/title-type | +13% | +5%..+20% | +6% | +16% | +14% | +14% | +11% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −15% | −19%..−11% | −13% | −17% | −16% | −16% | −13% | 🟢 |
| huge/select/element@q3978 | −24% | −30%..−22% | −28% | −26% | −23% | −27% | −25% | 🟢 |
| huge/tabs/translation | −9% | −13%..−6% | −8% | −9% | −12% | −8% | −8% | 🟢 |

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
