# survey-creator · core · 12.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48922741199

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 85.7 | −3% | −1% | +2% |
| huge/edit/property | 55.9 | +1% | 0% | −2% |
| huge/load/json | 536 | +1% | +1% | +4% |
| huge/output/dispose ᶜ | 0.66 | −3% | −3% | −3% |
| huge/output/text | 110 | +1% | 0% | −9% |
| huge/select/element@q3978 | 169 | −1% | 0% | 🟢 **−37%** |
| huge/tabs/designer | 58.6 | +2% | 0% | −5% |
| huge/tabs/json | 369 | −1% | +1% | −1% |
| huge/tabs/logic | 353 | −2% | −1% | 0% |
| huge/tabs/preview | 1339 | −1% | 0% | 🟢 **−12%** |
| huge/tabs/roundtrip ᶜ | 3803 | +2% | 0% | −5% |
| huge/tabs/translation | 126 | −2% | +1% | +2% |
| locales/load/json | 393 | 0% | 0% | +5% |
| locales/tabs/translation | 155 | 0% | 0% | +3% |
| typical/edit/add-question | 64.4 | −1% | +1% | −1% |
| typical/edit/convert@dropdown1 | 108 | 0% | 0% | −2% |
| typical/edit/delete | 78.4 | +1% | 0% | +1% |
| typical/edit/property | 21.8 | −2% | −5% | −5% |
| typical/edit/undo-redo | 93.8 | 0% | 0% | 0% |
| typical/load/json | 233 | 0% | +2% | 0% |
| typical/select/element@checkbox1 | 83.7 | 0% | 0% | −1% |
| typical/select/element@dropdown1 | 78.4 | 0% | 0% | −2% |
| typical/select/element@matrixdynamic1 | 126 | −1% | 0% | 0% |
| typical/select/element@page1 | 26.8 | −1% | 0% | −1% |
| typical/select/element@panel1 | 37.3 | −2% | 0% | −1% |
| typical/select/element@paneldynamic1 | 81.5 | 0% | 0% | −2% |
| typical/select/element@survey | 81.5 | −2% | +1% | 0% |
| typical/select/element@text1 | 66 | −1% | −1% | −2% |
| typical/tabs/theme | 744 | 0% | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/select/element@q3978 | −37% | −39%..−36% | −37% | −37% | −39% | −38% | −37% | 🟢 |
| huge/tabs/preview | −12% | −14%..−11% | −13% | −12% | −12% | −13% | −13% | 🟢 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
