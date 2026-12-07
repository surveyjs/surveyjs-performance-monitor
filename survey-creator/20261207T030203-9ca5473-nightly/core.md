# survey-creator · core · 07.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47739523623

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 91.4 | = today | 0% | −2% |
| huge/edit/property | 41.8 | = today | +1% | −5% |
| huge/load/json | 658 | = today | +4% | +2% |
| huge/output/dispose ᶜ | 0.68 | = today | −3% | −1% |
| huge/output/text | 116 | = today | −3% | −10% |
| huge/select/element@q3978 | 116 | = today | −1% | 🟢 **−39%** |
| huge/tabs/designer | 59.1 | = today | +3% | −6% |
| huge/tabs/json | 427 | = today | −2% | −1% |
| huge/tabs/logic | 312 | = today | 0% | −3% |
| huge/tabs/preview | 1377 | = today | +2% | 🟢 **−13%** |
| huge/tabs/roundtrip ᶜ | 3662 | = today | +1% | −11% |
| huge/tabs/translation | 133 | = today | 0% | +3% |
| locales/load/json | 244 | = today | +1% | +1% |
| locales/tabs/translation | 98 | = today | +4% | +3% |
| typical/edit/add-question | 63.2 | = today | −5% | −4% |
| typical/edit/convert@dropdown1 | 66.2 | = today | +3% | −3% |
| typical/edit/delete | 108 | = today | +1% | −1% |
| typical/edit/property | 24.1 | = today | −3% | +2% |
| typical/edit/undo-redo | 90.8 | = today | −3% | −7% |
| typical/load/json | 191 | = today | 0% | +2% |
| typical/select/element@checkbox1 | 117 | = today | −3% | −1% |
| typical/select/element@dropdown1 | 75.7 | = today | +2% | −2% |
| typical/select/element@matrixdynamic1 | 95.7 | = today | +1% | −1% |
| typical/select/element@page1 | 33.1 | = today | +8% | +2% |
| typical/select/element@panel1 | 33.6 | = today | +1% | −2% |
| typical/select/element@paneldynamic1 | 119 | = today | 0% | −5% |
| typical/select/element@survey | 116 | = today | 0% | 0% |
| typical/select/element@text1 | 91.9 | = today | −1% | −5% |
| typical/tabs/theme | 715 | = today | 0% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/select/element@q3978 | −39% | −41%..−38% | −39% | −40% | −40% | −40% | −38% | 🟢 |
| huge/tabs/preview | −13% | −19%..−6% | −12% | −7% | −14% | −13% | −15% | 🟢 |

## Counters (information)
- typical/select/element@paneldynamic1 (30D): expressionRuns 58 → 60 (work)
- typical/tabs/theme (7D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
