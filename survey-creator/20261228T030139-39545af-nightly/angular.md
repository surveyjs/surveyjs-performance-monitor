# survey-creator · angular · 28.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52213718917

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 137 | 0% | 0% | +6% |
| huge/designer/expand-all | 294 | 0% | −1% | +2% |
| huge/designer/object-selector | 1745 | +2% | −2% | +1% |
| huge/edit/add-question | 194 | 0% | 0% | 🟢 **−15%** |
| huge/load/paint | 759 | −1% | +2% | 0% |
| huge/select/element@q3978 | 359 | −1% | +2% | 🟢 **−21%** |
| huge/tabs/designer | 409 | 0% | +3% | +4% |
| huge/tabs/preview | 633 | −1% | +1% | +1% |
| huge/tabs/translation | 172 | −1% | +4% | 🟢 **−32%** |
| typical/edit/title-type | 90.1 | 0% | +16% | +16% |
| typical/load/paint | 412 | 0% | +4% | +4% |
| typical/select/element@matrixdynamic1 | 147 | −1% | +1% | +6% |
| typical/tabs/theme | 527 | 0% | +1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/title-type | +16% | +8%..+25% | +20% | +20% | +13% | +17% | +11% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −15% | −19%..−10% | −16% | −16% | −14% | −12% | −17% | 🟢 |
| huge/select/element@q3978 | −21% | −24%..−17% | −21% | −19% | −20% | −20% | −23% | 🟢 |
| huge/tabs/translation | −32% | −38%..−24% | −31% | −36% | −27% | −34% | −29% | 🟢 |
| typical/edit/title-type | +16% | +9%..+26% | +16% | +13% | +24% | +15% | +17% | 🔴 |

## Counters (information)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
