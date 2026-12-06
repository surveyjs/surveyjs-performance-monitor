# survey-creator · core · 06.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47601164236

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 128 | = today | +1% | −2% |
| huge/edit/property | 47.8 | = today | +4% | −3% |
| huge/load/json | 813 | = today | +3% | 0% |
| huge/output/dispose ᶜ | 0.86 | = today | −3% | 0% |
| huge/output/text | 117 | = today | 0% | 🟢 **−12%** |
| huge/select/element@q3978 | 168 | = today | 0% | 🟢 **−40%** |
| huge/tabs/designer | 61.3 | = today | 0% | −6% |
| huge/tabs/json | 373 | = today | +1% | −2% |
| huge/tabs/logic | 445 | = today | −2% | −6% |
| huge/tabs/preview | 756 | = today | +1% | 🟢 **−12%** |
| huge/tabs/roundtrip ᶜ | 5788 | = today | 0% | −10% |
| huge/tabs/translation | 117 | = today | +1% | +4% |
| locales/load/json | 404 | = today | +1% | 0% |
| locales/tabs/translation | 90.4 | = today | −4% | +4% |
| typical/edit/add-question | 95.5 | = today | +1% | 0% |
| typical/edit/convert@dropdown1 | 83 | = today | +3% | −5% |
| typical/edit/delete | 96.6 | = today | +1% | −3% |
| typical/edit/property | 23.7 | = today | −5% | −5% |
| typical/edit/undo-redo | 97 | = today | +1% | −3% |
| typical/load/json | 158 | = today | +1% | −1% |
| typical/select/element@checkbox1 | 71.3 | = today | +1% | −1% |
| typical/select/element@dropdown1 | 108 | = today | +2% | −1% |
| typical/select/element@matrixdynamic1 | 80.1 | = today | +3% | −3% |
| typical/select/element@page1 | 47.2 | = today | 0% | +1% |
| typical/select/element@panel1 | 52.3 | = today | +2% | −1% |
| typical/select/element@paneldynamic1 | 69.5 | = today | +1% | −5% |
| typical/select/element@survey | 115 | = today | 0% | 0% |
| typical/select/element@text1 | 64.7 | = today | +1% | −2% |
| typical/tabs/theme | 756 | = today | +1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/output/text | −12% | −20%..−4% | −8% | −17% | −10% | −13% | −15% | 🟢 |
| huge/select/element@q3978 | −40% | −44%..−35% | −43% | −39% | −40% | −40% | −37% | 🟢 |
| huge/tabs/preview | −12% | −17%..−7% | −12% | −10% | −16% | −12% | −11% | 🟢 |

## Counters (information)
- typical/select/element@paneldynamic1 (30D): expressionRuns 58 → 60 (work)
- typical/tabs/theme (7D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
