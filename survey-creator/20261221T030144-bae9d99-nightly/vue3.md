# survey-creator · vue3 · 21.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50718220823

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 136 | −1% | +4% | 0% |
| huge/designer/expand-all | 244 | +1% | +1% | −7% |
| huge/designer/object-selector | 1589 | +1% | 0% | +1% |
| huge/edit/add-question | 183 | +1% | +1% | 🟢 **−12%** |
| huge/load/paint | 618 | −1% | +1% | +2% |
| huge/select/element@q3978 | 300 | +2% | +1% | 🟢 **−26%** |
| huge/tabs/designer | 244 | +1% | +2% | +2% |
| huge/tabs/preview | 616 | −1% | +2% | −3% |
| huge/tabs/translation | 169 | −1% | 🟢 **−29%** | 🟢 **−10%** |
| typical/edit/title-type | 117 | 0% | +2% | −6% |
| typical/load/paint | 541 | 0% | +1% | +4% |
| typical/select/element@matrixdynamic1 | 82.4 | −1% | +1% | −3% |
| typical/tabs/theme | 537 | 0% | −3% | −3% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −29% | −30%..−28% | −30% | −29% | −29% | −28% | −29% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −12% | −17%..−7% | −11% | −11% | −15% | −10% | −14% | 🟢 |
| huge/select/element@q3978 | −26% | −29%..−21% | −23% | −28% | −26% | −25% | −26% | 🟢 |
| huge/tabs/translation | −10% | −14%..−6% | −10% | −11% | −12% | −11% | −7% | 🟢 |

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
