# survey-creator · core · 14.12.2026 03:02 UTC

> not run (worker failed): react typical/edit/title-type https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49202505944/job/151365643339 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49202505944

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 147 | = today | +3% | 0% |
| huge/edit/property | 45.8 | = today | +2% | +1% |
| huge/load/json | 673 | = today | −1% | +5% |
| huge/output/dispose ᶜ | 0.67 | = today | +3% | −4% |
| huge/output/text | 118 | = today | +2% | −8% |
| huge/select/element@q3978 | 114 | = today | 0% | 🟢 **−38%** |
| huge/tabs/designer | 60.4 | = today | −2% | −5% |
| huge/tabs/json | 373 | = today | 0% | −1% |
| huge/tabs/logic | 269 | = today | −2% | +2% |
| huge/tabs/preview | 822 | = today | 0% | 🟢 **−12%** |
| huge/tabs/roundtrip ᶜ | 5704 | = today | 0% | −10% |
| huge/tabs/translation | 165 | = today | −2% | +1% |
| locales/load/json | 396 | = today | −1% | +3% |
| locales/tabs/translation | 117 | = today | −1% | +2% |
| typical/edit/add-question | 69.5 | = today | −2% | −1% |
| typical/edit/convert@dropdown1 | 84.8 | = today | 0% | −2% |
| typical/edit/delete | 112 | = today | 0% | −3% |
| typical/edit/property | 21.6 | = today | 0% | −2% |
| typical/edit/undo-redo | 95.1 | = today | 0% | −1% |
| typical/load/json | 160 | = today | 0% | +2% |
| typical/select/element@checkbox1 | 75.1 | = today | +2% | −1% |
| typical/select/element@dropdown1 | 75.4 | = today | 0% | −1% |
| typical/select/element@matrixdynamic1 | 81.3 | = today | 0% | −2% |
| typical/select/element@page1 | 28.6 | = today | +3% | +3% |
| typical/select/element@panel1 | 34.3 | = today | +2% | 0% |
| typical/select/element@paneldynamic1 | 87.3 | = today | −2% | −5% |
| typical/select/element@survey | 98.1 | = today | 0% | +1% |
| typical/select/element@text1 | 70.5 | = today | +1% | −2% |
| typical/tabs/theme | 1093 | = today | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/select/element@q3978 | −38% | −40%..−38% | −39% | −38% | −38% | −39% | −39% | 🟢 |
| huge/tabs/preview | −12% | −15%..−10% | −12% | −13% | −13% | −11% | −14% | 🟢 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
