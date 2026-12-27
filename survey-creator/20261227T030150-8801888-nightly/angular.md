# survey-creator · angular · 27.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52047881365

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 101 | +1% | −2% | +5% |
| huge/designer/expand-all | 289 | +1% | +1% | +7% |
| huge/designer/object-selector | 1375 | 0% | −1% | −2% |
| huge/edit/add-question | 129 | −2% | 0% | 🟢 **−17%** |
| huge/load/paint | 1150 | 0% | +1% | +3% |
| huge/select/element@q3978 | 345 | −1% | −1% | 🟢 **−22%** |
| huge/tabs/designer | 257 | 0% | +3% | +2% |
| huge/tabs/preview | 1068 | 0% | +1% | +1% |
| huge/tabs/translation | 224 | 0% | +3% | 🟢 **−31%** |
| typical/edit/title-type | 114 | −2% | 🔴 **+14%** | +12% |
| typical/load/paint | 540 | 0% | +3% | +5% |
| typical/select/element@matrixdynamic1 | 98 | +1% | +1% | +2% |
| typical/tabs/theme | 622 | +2% | 0% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/title-type | +14% | +9%..+21% | +14% | +18% | +17% | +11% | +16% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −17% | −23%..−12% | −20% | −16% | −18% | −14% | −20% | 🟢 |
| huge/select/element@q3978 | −22% | −23%..−20% | −22% | −20% | −21% | −21% | −22% | 🟢 |
| huge/tabs/translation | −31% | −32%..−29% | −31% | −30% | −31% | −30% | −30% | 🟢 |
| typical/edit/title-type | +12% | +5%..+21% | +11% | +13% | +19% | +10% | +10% | 🔴 |

## Counters (information)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
