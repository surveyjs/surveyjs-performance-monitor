# survey-creator · core · 04.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47256137820

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 154 | 0% | −3% | −8% |
| huge/edit/property | 45.7 | +3% | +1% | −2% |
| huge/load/json | 528 | +1% | +1% | +6% |
| huge/output/dispose ᶜ | 0.67 | −3% | −1% | +3% |
| huge/output/text | 116 | +1% | −1% | −10% |
| huge/select/element@q3978 | 116 | +1% | −1% | 🟢 **−38%** |
| huge/tabs/designer | 67.1 | −1% | +1% | −2% |
| huge/tabs/json | 606 | 0% | +1% | −3% |
| huge/tabs/logic | 442 | +1% | +1% | −1% |
| huge/tabs/preview | 796 | +1% | 0% | 🟢 **−12%** |
| huge/tabs/roundtrip ᶜ | 5690 | −1% | +1% | −7% |
| huge/tabs/translation | 115 | −1% | 0% | −1% |
| locales/load/json | 403 | +1% | 0% | +6% |
| locales/tabs/translation | 154 | +1% | +1% | +6% |
| typical/edit/add-question | 71.1 | +1% | +1% | +1% |
| typical/edit/convert@dropdown1 | 76.9 | 0% | +2% | 0% |
| typical/edit/delete | 142 | +1% | +1% | −1% |
| typical/edit/property | 22.3 | −1% | +4% | 0% |
| typical/edit/undo-redo | 89.8 | 0% | +2% | −2% |
| typical/load/json | 174 | +2% | +1% | +2% |
| typical/select/element@checkbox1 | 122 | −2% | −1% | +1% |
| typical/select/element@dropdown1 | 115 | −1% | +1% | +1% |
| typical/select/element@matrixdynamic1 | 120 | +1% | 0% | +1% |
| typical/select/element@page1 | 28 | +1% | +2% | +6% |
| typical/select/element@panel1 | 40 | +2% | +3% | +2% |
| typical/select/element@paneldynamic1 | 83 | +2% | +1% | 0% |
| typical/select/element@survey | 82.2 | −1% | +2% | −1% |
| typical/select/element@text1 | 91.1 | +2% | −1% | 0% |
| typical/tabs/theme | 734 | 0% | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/output/text | −10% | −17%..−2% | −12% | −4% | −13% | −12% | −8% | 🔴 |
| huge/select/element@q3978 | −38% | −40%..−37% | −37% | −38% | −39% | −40% | −38% | 🟢 |
| huge/tabs/preview | −12% | −15%..−8% | −11% | −12% | −12% | −13% | −9% | 🟢 |

## Counters (information)
- typical/select/element@paneldynamic1 (30D): expressionRuns 58 → 60 (work)
- typical/tabs/theme (7D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
