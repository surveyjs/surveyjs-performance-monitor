# survey-creator · angular · 19.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50435078368

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 122 | 0% | +3% | 🟢 **−44%** |
| huge/designer/expand-all | 267 | +1% | +2% | 🟢 **−26%** |
| huge/designer/object-selector | 1250 | −1% | +1% | 🟢 **−26%** |
| huge/edit/add-question | 151 | +1% | +1% | 🟢 **−51%** |
| huge/load/paint | 733 | 0% | 0% | +2% |
| huge/select/element@q3978 | 287 | +2% | +1% | 🟢 **−28%** |
| huge/tabs/designer | 303 | +2% | 0% | +8% |
| huge/tabs/preview | 851 | 0% | 0% | −1% |
| huge/tabs/translation | 239 | 0% | 🟢 **−34%** | 🟢 **−17%** |
| typical/edit/title-type | 85.9 | +3% | −3% | n/a¹ |
| typical/load/paint | 680 | −1% | 0% | +2% |
| typical/select/element@matrixdynamic1 | 88.4 | +2% | 0% | −2% |
| typical/tabs/theme | 575 | +1% | 0% | −3% |

n/a:
- ¹ Error: console.error: TypeError: Cannot read properties of undefined (reading 'canShowKeyboardHints')

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −34% | −37%..−31% | −35% | −32% | −35% | −35% | −32% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −44% | −47%..−40% | −45% | −44% | −43% | −41% | −44% | 🟢 |
| huge/designer/expand-all | −26% | −30%..−23% | −29% | −25% | −28% | −26% | −25% | 🟢 |
| huge/designer/object-selector | −26% | −28%..−24% | −27% | −27% | −26% | −25% | −26% | 🟢 |
| huge/edit/add-question | −51% | −53%..−49% | −50% | −51% | −52% | −50% | −52% | 🟢 |
| huge/select/element@q3978 | −28% | −33%..−24% | −28% | −29% | −25% | −32% | −29% | 🟢 |
| huge/tabs/translation | −17% | −19%..−16% | −18% | −17% | −18% | −18% | −17% | 🟢 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/load/paint (7D): expressionRuns 48 → 52 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (7D): expressionRuns 51 → 55 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
