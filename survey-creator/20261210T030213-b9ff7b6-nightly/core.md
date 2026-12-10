# survey-creator · core · 10.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48461204760

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 110 | 0% | −1% | −4% |
| huge/edit/property | 56.5 | +4% | +1% | −2% |
| huge/load/json | 530 | −1% | −2% | +2% |
| huge/output/dispose ᶜ | 0.73 | +1% | 0% | −1% |
| huge/output/text | 120 | +2% | 0% | 🟢 **−8%** |
| huge/select/element@q3978 | 116 | −2% | +1% | 🟢 **−39%** |
| huge/tabs/designer | 60.7 | +1% | −2% | −4% |
| huge/tabs/json | 628 | +1% | +1% | −2% |
| huge/tabs/logic | 369 | 0% | 0% | −1% |
| huge/tabs/preview | 1347 | −1% | −2% | 🟢 **−13%** |
| huge/tabs/roundtrip ᶜ | 4432 | 0% | 0% | −9% |
| huge/tabs/translation | 127 | +3% | +2% | +1% |
| locales/load/json | 394 | 0% | −1% | +4% |
| locales/tabs/translation | 98 | +3% | +2% | +6% |
| typical/edit/add-question | 70 | +2% | +1% | −2% |
| typical/edit/convert@dropdown1 | 72.8 | −2% | −2% | −2% |
| typical/edit/delete | 91 | −1% | −1% | −2% |
| typical/edit/property | 22.2 | −1% | 0% | −5% |
| typical/edit/undo-redo | 125 | +1% | 0% | −1% |
| typical/load/json | 151 | 0% | 0% | +1% |
| typical/select/element@checkbox1 | 81.8 | −1% | 0% | −3% |
| typical/select/element@dropdown1 | 111 | 0% | 0% | 0% |
| typical/select/element@matrixdynamic1 | 83.7 | 0% | +1% | −2% |
| typical/select/element@page1 | 31.4 | +1% | +1% | 0% |
| typical/select/element@panel1 | 54 | 0% | −2% | −1% |
| typical/select/element@paneldynamic1 | 76.8 | −3% | 0% | −4% |
| typical/select/element@survey | 76.7 | 0% | 0% | −1% |
| typical/select/element@text1 | 69.7 | +1% | +1% | −1% |
| typical/tabs/theme | 1025 | 0% | 0% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/output/text | −8% | −12%..−6% | −12% | −9% | −8% | −9% | −8% | 🟢 |
| huge/select/element@q3978 | −39% | −44%..−35% | −42% | −37% | −37% | −41% | −40% | 🟢 |
| huge/tabs/preview | −13% | −17%..−6% | −12% | −12% | −13% | −7% | −14% | 🟢 |

## Counters (information)
- typical/select/element@paneldynamic1 (30D): expressionRuns 58 → 60 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
