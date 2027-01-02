# survey-creator · vue3 · 02.01.2027 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53239289377

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 109 | +1% | +4% | +11% |
| huge/designer/expand-all | 233 | +2% | +3% | +4% |
| huge/designer/object-selector | 1324 | −3% | −2% | +1% |
| huge/edit/add-question | 187 | 0% | +3% | 🟢 **−15%** |
| huge/load/paint | 609 | 0% | 0% | +3% |
| huge/select/element@q3978 | 349 | −1% | +1% | 🟢 **−21%** |
| huge/tabs/designer | 192 | −1% | −2% | +3% |
| huge/tabs/preview | 892 | −1% | 0% | 0% |
| huge/tabs/translation | 274 | 0% | +1% | 🟢 **−26%** |
| typical/edit/title-type | 121 | 0% | −1% | +12% |
| typical/load/paint | 445 | 0% | +4% | +2% |
| typical/select/element@matrixdynamic1 | 75.2 | +1% | 0% | +4% |
| typical/tabs/theme | 655 | 0% | +1% | +3% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | +11% | +5%..+18% | +14% | +11% | +7% | +15% | +9% | 🔴 |
| huge/edit/add-question | −15% | −22%..−11% | −18% | −17% | −12% | −17% | −19% | 🟢 |
| huge/select/element@q3978 | −21% | −29%..−15% | −20% | −24% | −26% | −24% | −18% | 🟢 |
| huge/tabs/translation | −26% | −27%..−25% | −27% | −26% | −26% | −25% | −26% | 🟢 |
| typical/edit/title-type | +12% | +2%..+21% | +7% | +6% | +17% | +11% | +13% | 🔴 |

## Counters (information)
- huge/edit/add-question (7D): surveysCreated 2 → 1 (work)
- huge/edit/add-question (30D): surveysCreated 2 → 1 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)

Δ = today / build − 1.
