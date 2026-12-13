# survey-creator · core · 13.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49059409288

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 108 | = today | +1% | −1% |
| huge/edit/property | 45.4 | = today | −1% | −1% |
| huge/load/json | 536 | = today | 0% | +4% |
| huge/output/dispose ᶜ | 0.83 | = today | −1% | +1% |
| huge/output/text | 108 | = today | +1% | −8% |
| huge/select/element@q3978 | 109 | = today | −8% | 🟢 **−36%** |
| huge/tabs/designer | 74.1 | = today | −4% | −3% |
| huge/tabs/json | 608 | = today | 0% | −1% |
| huge/tabs/logic | 455 | = today | +2% | −3% |
| huge/tabs/preview | 1197 | = today | 0% | 🟢 **−12%** |
| huge/tabs/roundtrip ᶜ | 5707 | = today | +1% | −9% |
| huge/tabs/translation | 157 | = today | +1% | 0% |
| locales/load/json | 395 | = today | 0% | +4% |
| locales/tabs/translation | 156 | = today | +3% | +6% |
| typical/edit/add-question | 99.2 | = today | −1% | +2% |
| typical/edit/convert@dropdown1 | 106 | = today | +1% | −5% |
| typical/edit/delete | 113 | = today | +2% | −2% |
| typical/edit/property | 21.2 | = today | +2% | −7% |
| typical/edit/undo-redo | 93.6 | = today | +2% | 0% |
| typical/load/json | 174 | = today | +2% | +3% |
| typical/select/element@checkbox1 | 108 | = today | −1% | −4% |
| typical/select/element@dropdown1 | 72.8 | = today | 0% | +2% |
| typical/select/element@matrixdynamic1 | 80 | = today | +1% | +1% |
| typical/select/element@page1 | 46.9 | = today | 0% | −5% |
| typical/select/element@panel1 | 52.8 | = today | 0% | −1% |
| typical/select/element@paneldynamic1 | 123 | = today | 0% | −6% |
| typical/select/element@survey | 74 | = today | +3% | +5% |
| typical/select/element@text1 | 51.8 | = today | +2% | −1% |
| typical/tabs/theme | 737 | = today | −1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/select/element@q3978 | −36% | −44%..−30% | −35% | −36% | −33% | −40% | −41% | 🟢 |
| huge/tabs/preview | −12% | −13%..−11% | −12% | −13% | −12% | −11% | −12% | 🟢 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
