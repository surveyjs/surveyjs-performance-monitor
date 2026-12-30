# survey-creator · vue3 · 30.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52667490071

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 161 | build failed | +6% | +12% |
| huge/designer/expand-all | 373 | build failed | +3% | +4% |
| huge/designer/object-selector | 1444 | build failed | 0% | +4% |
| huge/edit/add-question | 185 | build failed | +1% | 🟢 **−16%** |
| huge/load/paint | 736 | build failed | +6% | +3% |
| huge/select/element@q3978 | 270 | build failed | −2% | 🟢 **−27%** |
| huge/tabs/designer | 179 | build failed | +4% | +1% |
| huge/tabs/preview | 864 | build failed | +1% | +1% |
| huge/tabs/translation | 190 | build failed | +11% | 🟢 **−26%** |
| typical/edit/title-type | 86 | build failed | −4% | +10% |
| typical/load/paint | 554 | build failed | −1% | +3% |
| typical/select/element@matrixdynamic1 | 128 | build failed | +3% | +6% |
| typical/tabs/theme | 396 | build failed | +1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | +11% | 0%..+23% | +12% | +5% | +6% | +16% | +16% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | +12% | +4%..+20% | +14% | +9% | +10% | +10% | +19% | 🔴 |
| huge/edit/add-question | −16% | −23%..−6% | −9% | −14% | −19% | −18% | −15% | 🟢 |
| huge/select/element@q3978 | −27% | −33%..−22% | −27% | −32% | −26% | −24% | −27% | 🟢 |
| huge/tabs/translation | −26% | −33%..−19% | −30% | −26% | −24% | −31% | −23% | 🟢 |
| typical/edit/title-type | +10% | +5%..+15% | +10% | +11% | +7% | +10% | +14% | 🔴 |

## Counters (information)
- huge/edit/add-question (7D): surveysCreated 2 → 1 (work)
- huge/edit/add-question (30D): surveysCreated 2 → 1 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

## 1D: the build job failed

Δ = today / build − 1.
