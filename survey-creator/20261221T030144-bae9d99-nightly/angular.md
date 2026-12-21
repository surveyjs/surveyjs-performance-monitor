# survey-creator · angular · 21.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50718220823

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 153 | −2% | +2% | −3% |
| huge/designer/expand-all | 419 | 0% | +2% | −8% |
| huge/designer/object-selector | 1659 | +1% | −2% | −3% |
| huge/edit/add-question | 129 | 0% | −1% | 🟢 **−15%** |
| huge/load/paint | 1263 | −1% | +2% | +1% |
| huge/select/element@q3978 | 341 | −1% | +1% | 🟢 **−25%** |
| huge/tabs/designer | 242 | +1% | 0% | +2% |
| huge/tabs/preview | 832 | 0% | 0% | −3% |
| huge/tabs/translation | 155 | 0% | 🟢 **−32%** | 🟢 **−15%** |
| typical/edit/title-type | 120 | −2% | −1% | −1% |
| typical/load/paint | 627 | 0% | 0% | +1% |
| typical/select/element@matrixdynamic1 | 86.3 | −2% | 0% | 0% |
| typical/tabs/theme | 768 | 0% | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −32% | −34%..−32% | −32% | −33% | −33% | −34% | −32% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −15% | −21%..−10% | −17% | −12% | −17% | −13% | −18% | 🟢 |
| huge/select/element@q3978 | −25% | −30%..−18% | −20% | −28% | −23% | −25% | −25% | 🟢 |
| huge/tabs/translation | −15% | −19%..−12% | −18% | −16% | −15% | −16% | −13% | 🟢 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/load/paint (7D): expressionRuns 48 → 52 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/title-type (30D): expressionRuns 256 → 240 (work)
- typical/load/paint (7D): expressionRuns 51 → 55 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
