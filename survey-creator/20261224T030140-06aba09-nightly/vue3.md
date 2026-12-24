# survey-creator · vue3 · 24.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51496618265

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 98.9 | +2% | 0% | +2% |
| huge/designer/expand-all | 236 | +1% | +2% | −4% |
| huge/designer/object-selector | 1981 | 0% | +3% | 0% |
| huge/edit/add-question | 140 | −4% | +3% | 🟢 **−16%** |
| huge/load/paint | 1166 | 0% | +1% | +2% |
| huge/select/element@q3978 | 338 | −2% | +3% | 🟢 **−23%** |
| huge/tabs/designer | 229 | −1% | 0% | +4% |
| huge/tabs/preview | 1060 | +1% | 0% | −4% |
| huge/tabs/translation | 155 | −1% | −5% | −11% |
| typical/edit/title-type | 78.8 | +2% | +10% | +12% |
| typical/load/paint | 473 | −1% | +1% | +3% |
| typical/select/element@matrixdynamic1 | 127 | +1% | +1% | −1% |
| typical/tabs/theme | 542 | −3% | 0% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/title-type | +10% | −16%..+45% | −8% | +29% | +19% | +13% | +4% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −16% | −18%..−14% | −15% | −16% | −15% | −17% | −17% | 🟢 |
| huge/select/element@q3978 | −23% | −24%..−22% | −23% | −23% | −23% | −24% | −23% | 🟢 |
| huge/tabs/translation | −11% | −18%..−2% | −8% | −16% | −11% | −5% | −9% | 🔴 |
| typical/edit/title-type | +12% | −5%..+32% | +27% | +12% | +9% | +9% | +2% | 🔴 |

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
