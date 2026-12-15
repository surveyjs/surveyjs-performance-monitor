# survey-creator · vue3 · 15.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49451710475

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 148 | −1% | +3% | +2% |
| huge/designer/expand-all | 375 | +2% | 0% | −8% |
| huge/designer/object-selector | 1268 | +2% | +3% | −2% |
| huge/edit/add-question | 116 | +1% | 0% | 🟢 **−17%** |
| huge/load/paint | 585 | −1% | 0% | +3% |
| huge/select/element@q3978 | 324 | −1% | 0% | 🟢 **−37%** |
| huge/tabs/designer | 301 | 0% | +1% | +4% |
| huge/tabs/preview | 628 | +1% | 0% | 🟢 **−12%** |
| huge/tabs/translation | 154 | 🟢 **−28%** | 🟢 **−30%** | −8% |
| typical/edit/title-type | 123 | −2% | +6% | −10% |
| typical/load/paint | 579 | 0% | +1% | +2% |
| typical/select/element@matrixdynamic1 | 86.8 | 0% | 0% | +1% |
| typical/tabs/theme | 447 | 0% | −1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −28% | −32%..−22% | −23% | −28% | −28% | −29% | −28% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −30% | −35%..−24% | −28% | −29% | −34% | −28% | −28% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −17% | −20%..−14% | −16% | −19% | −18% | −17% | −15% | 🟢 |
| huge/select/element@q3978 | −37% | −40%..−34% | −36% | −38% | −35% | −37% | −38% | 🟢 |
| huge/tabs/preview | −12% | −14%..−9% | −10% | −13% | −12% | −11% | −11% | 🟢 |
| typical/edit/title-type | −10% | −34%..+21% | −15% | −29% | −6% | −6% | +5% | 🔴 |

## Counters (information)
- huge/tabs/translation (1D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
