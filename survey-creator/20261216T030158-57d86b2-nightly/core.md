# survey-creator · core · 16.12.2026 03:01 UTC

> not run (worker failed): vue3 huge/designer/object-selector https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49706474939/job/153119594195 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49706474939

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 145 | 0% | −1% | 0% |
| huge/edit/property | 44.4 | +1% | +1% | −2% |
| huge/load/json | 531 | −1% | 0% | +3% |
| huge/output/dispose ᶜ | 0.61 | +5% | +2% | +2% |
| huge/output/text | 111 | −2% | 0% | −10% |
| huge/select/element@q3978 | 105 | −1% | −1% | 🟢 **−41%** |
| huge/tabs/designer | 48.9 | +3% | +2% | −4% |
| huge/tabs/json | 372 | +2% | +2% | −2% |
| huge/tabs/logic | 298 | +3% | +1% | 0% |
| huge/tabs/preview | 1034 | −2% | +1% | 🟢 **−12%** |
| huge/tabs/roundtrip ᶜ | 5384 | 0% | +1% | −9% |
| huge/tabs/translation | 131 | +1% | −5% | 0% |
| locales/load/json | 241 | 0% | 0% | +3% |
| locales/tabs/translation | 114 | +3% | −3% | 0% |
| typical/edit/add-question | 64.5 | 0% | −2% | +1% |
| typical/edit/convert@dropdown1 | 111 | −1% | +1% | −2% |
| typical/edit/delete | 145 | 0% | +2% | −2% |
| typical/edit/property | 20.7 | −5% | −4% | −5% |
| typical/edit/undo-redo | 90.6 | 0% | +3% | −2% |
| typical/load/json | 225 | 0% | +2% | 0% |
| typical/select/element@checkbox1 | 82.1 | 0% | +2% | −1% |
| typical/select/element@dropdown1 | 89.7 | +2% | +1% | −1% |
| typical/select/element@matrixdynamic1 | 123 | +1% | −2% | −1% |
| typical/select/element@page1 | 45.7 | +1% | +1% | −3% |
| typical/select/element@panel1 | 36.2 | −1% | +2% | 0% |
| typical/select/element@paneldynamic1 | 81.9 | 0% | +3% | −3% |
| typical/select/element@survey | 92.6 | 0% | −2% | +4% |
| typical/select/element@text1 | 65.2 | −2% | 0% | −1% |
| typical/tabs/theme | 735 | 0% | −1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/output/text | −10% | −19%..−1% | −6% | −11% | −17% | −8% | −10% | 🔴 |
| huge/select/element@q3978 | −41% | −44%..−37% | −40% | −43% | −40% | −40% | −42% | 🟢 |
| huge/tabs/preview | −12% | −13%..−11% | −13% | −12% | −12% | −11% | −11% | 🟢 |

## Counters (information)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (7D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
