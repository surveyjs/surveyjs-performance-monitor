# survey-creator · core · 08.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47975550158

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 130 | +2% | −1% | −7% |
| huge/edit/property | 61.4 | 0% | 0% | −2% |
| huge/load/json | 553 | 0% | +1% | +1% |
| huge/output/dispose ᶜ | 0.68 | −1% | +1% | +1% |
| huge/output/text | 134 | −1% | 0% | 🟢 **−12%** |
| huge/select/element@q3978 | 130 | +1% | −1% | 🟢 **−43%** |
| huge/tabs/designer | 53.7 | −2% | +3% | −4% |
| huge/tabs/json | 482 | +1% | −1% | −4% |
| huge/tabs/logic | 298 | +1% | −2% | −2% |
| huge/tabs/preview | 759 | +1% | +1% | 🟢 **−15%** |
| huge/tabs/roundtrip ᶜ | 6378 | +1% | 0% | −6% |
| huge/tabs/translation | 165 | +1% | −1% | +3% |
| locales/load/json | 251 | 0% | +1% | +1% |
| locales/tabs/translation | 96 | 0% | +5% | +3% |
| typical/edit/add-question | 68.4 | 0% | −1% | −5% |
| typical/edit/convert@dropdown1 | 110 | 0% | +2% | −4% |
| typical/edit/delete | 91.2 | +1% | +2% | −3% |
| typical/edit/property | 34.1 | +2% | +1% | −1% |
| typical/edit/undo-redo | 88.9 | +1% | −1% | −2% |
| typical/load/json | 174 | +1% | +3% | +1% |
| typical/select/element@checkbox1 | 105 | 0% | +1% | −3% |
| typical/select/element@dropdown1 | 76.7 | −1% | +2% | −3% |
| typical/select/element@matrixdynamic1 | 82.4 | +1% | 0% | −2% |
| typical/select/element@page1 | 46 | +1% | 0% | +1% |
| typical/select/element@panel1 | 38.6 | 0% | 0% | −1% |
| typical/select/element@paneldynamic1 | 80.3 | +1% | −2% | −3% |
| typical/select/element@survey | 81 | +1% | +3% | −3% |
| typical/select/element@text1 | 90.3 | −1% | −2% | −6% |
| typical/tabs/theme | 845 | −1% | 0% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/output/text | −12% | −14%..−9% | −14% | −11% | −12% | −12% | −11% | 🟢 |
| huge/select/element@q3978 | −43% | −45%..−40% | −43% | −42% | −40% | −43% | −43% | 🟢 |
| huge/tabs/preview | −15% | −22%..−5% | −17% | −17% | −13% | −7% | −14% | 🟢 |

## Counters (information)
- typical/select/element@paneldynamic1 (30D): expressionRuns 58 → 60 (work)
- typical/tabs/theme (7D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
