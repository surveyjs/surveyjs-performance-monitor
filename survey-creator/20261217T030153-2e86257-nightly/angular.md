# survey-creator · angular · 17.12.2026 03:01 UTC

> not run (worker failed): survey-creator-js huge/designer/collapse-all https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49964121621/job/154009393505 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49964121621

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 121 | −1% | 0% | 🟢 **−44%** |
| huge/designer/expand-all | 340 | +2% | +1% | 🟢 **−26%** |
| huge/designer/object-selector | 1294 | −1% | 0% | 🟢 **−25%** |
| huge/edit/add-question | 137 | −2% | +1% | 🟢 **−49%** |
| huge/load/paint | 966 | 0% | 0% | +4% |
| huge/select/element@q3978 | 271 | −1% | 0% | 🟢 **−38%** |
| huge/tabs/designer | 407 | 0% | 0% | +6% |
| huge/tabs/preview | 617 | 0% | +1% | −8% |
| huge/tabs/translation | 257 | +1% | 🟢 **−34%** | 🟢 **−14%** |
| typical/edit/title-type | 73.5 | −1% | +1% | n/a¹ |
| typical/load/paint | 689 | 0% | 0% | +4% |
| typical/select/element@matrixdynamic1 | 151 | −1% | +1% | −5% |
| typical/tabs/theme | 742 | 0% | −1% | −3% |

n/a:
- ¹ Error: console.error: TypeError: Cannot read properties of undefined (reading 'canShowKeyboardHints')

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −34% | −36%..−31% | −32% | −32% | −34% | −33% | −35% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −44% | −46%..−41% | −44% | −42% | −44% | −44% | −42% | 🟢 |
| huge/designer/expand-all | −26% | −35%..−19% | −24% | −23% | −27% | −27% | −33% | 🟢 |
| huge/designer/object-selector | −25% | −29%..−21% | −27% | −27% | −23% | −25% | −23% | 🟢 |
| huge/edit/add-question | −49% | −51%..−45% | −49% | −48% | −49% | −46% | −48% | 🟢 |
| huge/select/element@q3978 | −38% | −42%..−34% | −37% | −41% | −36% | −37% | −40% | 🟢 |
| huge/tabs/translation | −14% | −17%..−11% | −13% | −16% | −15% | −13% | −14% | 🟢 |

## Counters (information)
- huge/load/paint (1D): expressionRuns 48 → 52 (work)
- huge/load/paint (7D): expressionRuns 48 → 52 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (1D): expressionRuns 51 → 55 (work)
- typical/load/paint (7D): expressionRuns 51 → 55 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
