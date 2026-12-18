# survey-creator · angular · 18.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50213910499

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 125 | 0% | +2% | 🟢 **−43%** |
| huge/designer/expand-all | 340 | +1% | +2% | 🟢 **−26%** |
| huge/designer/object-selector | 1660 | 0% | 0% | 🟢 **−31%** |
| huge/edit/add-question | 137 | −1% | +2% | 🟢 **−49%** |
| huge/load/paint | 685 | +1% | +1% | +5% |
| huge/select/element@q3978 | 300 | +1% | +2% | 🟢 **−38%** |
| huge/tabs/designer | 245 | +2% | 0% | +8% |
| huge/tabs/preview | 609 | +1% | 0% | −3% |
| huge/tabs/translation | 188 | −1% | 🟢 **−33%** | 🟢 **−18%** |
| typical/edit/title-type | 124 | +4% | +2% | n/a¹ |
| typical/load/paint | 385 | 0% | +1% | +4% |
| typical/select/element@matrixdynamic1 | 94 | −2% | +1% | −5% |
| typical/tabs/theme | 486 | +1% | −1% | −2% |

n/a:
- ¹ Error: console.error: TypeError: Cannot read properties of undefined (reading 'canShowKeyboardHints')

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −33% | −35%..−30% | −33% | −33% | −32% | −31% | −35% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −43% | −47%..−39% | −44% | −42% | −46% | −41% | −42% | 🟢 |
| huge/designer/expand-all | −26% | −28%..−24% | −27% | −24% | −26% | −27% | −27% | 🟢 |
| huge/designer/object-selector | −31% | −34%..−29% | −31% | −33% | −31% | −31% | −29% | 🟢 |
| huge/edit/add-question | −49% | −50%..−47% | −50% | −48% | −48% | −48% | −48% | 🟢 |
| huge/select/element@q3978 | −38% | −42%..−34% | −39% | −39% | −39% | −35% | −40% | 🟢 |
| huge/tabs/translation | −18% | −22%..−13% | −19% | −15% | −20% | −17% | −17% | 🟢 |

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
