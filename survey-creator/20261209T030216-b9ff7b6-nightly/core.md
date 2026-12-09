# survey-creator · core · 09.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48217737172

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 105 | +1% | 0% | −6% |
| huge/edit/property | 46.7 | +1% | +2% | −3% |
| huge/load/json | 888 | +2% | −1% | +2% |
| huge/output/dispose ᶜ | 0.99 | −3% | +4% | 0% |
| huge/output/text | 117 | −1% | −1% | 🟢 **−10%** |
| huge/select/element@q3978 | 167 | −1% | −1% | 🟢 **−40%** |
| huge/tabs/designer | 65.3 | +1% | 0% | −7% |
| huge/tabs/json | 629 | −2% | +1% | −3% |
| huge/tabs/logic | 439 | −2% | −4% | −8% |
| huge/tabs/preview | 1321 | −1% | 0% | 🟢 **−15%** |
| huge/tabs/roundtrip ᶜ | 3725 | +1% | +2% | −11% |
| huge/tabs/translation | 117 | +3% | +1% | +3% |
| locales/load/json | 240 | −1% | +1% | 0% |
| locales/tabs/translation | 118 | 0% | −1% | −2% |
| typical/edit/add-question | 67.5 | 0% | −1% | −4% |
| typical/edit/convert@dropdown1 | 83.9 | 0% | +1% | −5% |
| typical/edit/delete | 115 | −1% | −2% | −1% |
| typical/edit/property | 21.7 | −9% | +1% | −1% |
| typical/edit/undo-redo | 129 | 0% | 0% | −1% |
| typical/load/json | 154 | −1% | +1% | −1% |
| typical/select/element@checkbox1 | 106 | +1% | 0% | −3% |
| typical/select/element@dropdown1 | 79.1 | −2% | −1% | −4% |
| typical/select/element@matrixdynamic1 | 78.3 | 0% | +2% | −5% |
| typical/select/element@page1 | 34.6 | −1% | +3% | −1% |
| typical/select/element@panel1 | 54.9 | 0% | 0% | −1% |
| typical/select/element@paneldynamic1 | 76.6 | +1% | +1% | −4% |
| typical/select/element@survey | 78.3 | −2% | +1% | −3% |
| typical/select/element@text1 | 65.7 | +1% | −1% | −4% |
| typical/tabs/theme | 722 | 0% | 0% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/output/text | −10% | −13%..−9% | −12% | −11% | −10% | −12% | −11% | 🟢 |
| huge/select/element@q3978 | −40% | −42%..−37% | −39% | −38% | −39% | −40% | −41% | 🟢 |
| huge/tabs/preview | −15% | −17%..−13% | −16% | −15% | −16% | −15% | −14% | 🟢 |

## Counters (information)
- typical/select/element@paneldynamic1 (30D): expressionRuns 58 → 60 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
