# survey-creator · angular · 15.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49451710475

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 112 | +1% | +1% | 🟢 **−45%** |
| huge/designer/expand-all | 287 | +3% | +3% | 🟢 **−26%** |
| huge/designer/object-selector | 1628 | +1% | +1% | 🟢 **−31%** |
| huge/edit/add-question | 127 | +2% | +1% | 🟢 **−47%** |
| huge/load/paint | 956 | 0% | −1% | +3% |
| huge/select/element@q3978 | 283 | −1% | +1% | 🟢 **−37%** |
| huge/tabs/designer | 292 | −1% | 0% | +7% |
| huge/tabs/preview | 826 | 0% | 0% | 🟢 **−10%** |
| huge/tabs/translation | 155 | 🟢 **−32%** | 🟢 **−32%** | 🟢 **−14%** |
| typical/edit/title-type | 68 | 0% | +1% | n/a¹ |
| typical/load/paint | 508 | −1% | +1% | +4% |
| typical/select/element@matrixdynamic1 | 150 | +1% | +3% | −4% |
| typical/tabs/theme | 500 | 0% | 0% | −3% |

n/a:
- ¹ Error: console.error: TypeError: Cannot read properties of undefined (reading 'canShowKeyboardHints')

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −32% | −37%..−26% | −32% | −32% | −27% | −34% | −33% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −32% | −35%..−30% | −30% | −34% | −32% | −33% | −33% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −45% | −47%..−42% | −46% | −44% | −45% | −45% | −43% | 🟢 |
| huge/designer/expand-all | −26% | −30%..−21% | −26% | −22% | −28% | −26% | −27% | 🟢 |
| huge/designer/object-selector | −31% | −33%..−28% | −32% | −31% | −29% | −30% | −31% | 🟢 |
| huge/edit/add-question | −47% | −50%..−44% | −47% | −49% | −45% | −48% | −46% | 🟢 |
| huge/select/element@q3978 | −37% | −41%..−35% | −36% | −37% | −40% | −39% | −37% | 🟢 |
| huge/tabs/preview | −10% | −11%..−9% | −11% | −10% | −10% | −10% | −10% | 🟢 |
| huge/tabs/translation | −14% | −19%..−8% | −16% | −14% | −10% | −12% | −16% | 🟢 |

## Counters (information)
- huge/tabs/translation (1D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
