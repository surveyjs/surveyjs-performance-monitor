# survey-creator · angular · 02.01.2027 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53239289377

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 148 | −1% | +4% | +10% |
| huge/designer/expand-all | 302 | +1% | +3% | +4% |
| huge/designer/object-selector | 2126 | −1% | 0% | 0% |
| huge/edit/add-question | 159 | +1% | +3% | 🟢 **−24%** |
| huge/load/paint | 1318 | −1% | +1% | +3% |
| huge/select/element@q3978 | 289 | −1% | −1% | 🟢 **−24%** |
| huge/tabs/designer | 253 | +2% | −2% | +4% |
| huge/tabs/preview | 1180 | 0% | 0% | +1% |
| huge/tabs/translation | 288 | −3% | −1% | 🟢 **−29%** |
| typical/edit/title-type | 135 | −4% | +4% | +14% |
| typical/load/paint | 740 | 0% | −2% | +4% |
| typical/select/element@matrixdynamic1 | 96.3 | −1% | +1% | +1% |
| typical/tabs/theme | 777 | 0% | +1% | +3% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | +10% | +5%..+17% | +8% | +9% | +10% | +15% | +13% | 🔴 |
| huge/edit/add-question | −24% | −29%..−19% | −25% | −23% | −23% | −27% | −21% | 🟢 |
| huge/select/element@q3978 | −24% | −30%..−19% | −27% | −27% | −20% | −26% | −24% | 🟢 |
| huge/tabs/translation | −29% | −31%..−26% | −26% | −29% | −29% | −29% | −28% | 🟢 |
| typical/edit/title-type | +14% | +7%..+21% | +17% | +15% | +14% | +8% | +15% | 🔴 |

## Counters (information)
- huge/edit/add-question (7D): surveysCreated 2 → 1 (work)
- huge/edit/add-question (30D): surveysCreated 2 → 1 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)

Δ = today / build − 1.
