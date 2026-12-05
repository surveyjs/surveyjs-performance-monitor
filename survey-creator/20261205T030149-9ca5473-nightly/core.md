# survey-creator · core · 05.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47470902750

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 92.1 | +4% | −2% | −3% |
| huge/edit/property | 56 | 0% | +1% | +2% |
| huge/load/json | 539 | −1% | 0% | +5% |
| huge/output/dispose ᶜ | 0.87 | +4% | +1% | +1% |
| huge/output/text | 116 | 0% | 0% | −8% |
| huge/select/element@q3978 | 116 | +1% | +2% | 🟢 **−38%** |
| huge/tabs/designer | 60.5 | −1% | +1% | +3% |
| huge/tabs/json | 624 | 0% | 0% | −3% |
| huge/tabs/logic | 312 | +2% | 0% | +4% |
| huge/tabs/preview | 820 | 0% | 0% | 🟢 **−12%** |
| huge/tabs/roundtrip ᶜ | 5693 | 0% | +1% | −8% |
| huge/tabs/translation | 118 | 0% | +1% | −2% |
| locales/load/json | 241 | 0% | 0% | +8% |
| locales/tabs/translation | 155 | −2% | +1% | +6% |
| typical/edit/add-question | 101 | +1% | +2% | 0% |
| typical/edit/convert@dropdown1 | 110 | −1% | 0% | −1% |
| typical/edit/delete | 139 | −1% | +1% | 0% |
| typical/edit/property | 23.6 | +2% | +2% | −6% |
| typical/edit/undo-redo | 133 | +3% | +2% | 0% |
| typical/load/json | 153 | 0% | +1% | +2% |
| typical/select/element@checkbox1 | 71.2 | 0% | +2% | 0% |
| typical/select/element@dropdown1 | 76.2 | −1% | +1% | 0% |
| typical/select/element@matrixdynamic1 | 83.7 | 0% | +1% | −1% |
| typical/select/element@page1 | 36.7 | −1% | 0% | +5% |
| typical/select/element@panel1 | 36.7 | 0% | +1% | −1% |
| typical/select/element@paneldynamic1 | 79.5 | +1% | +1% | 0% |
| typical/select/element@survey | 82.8 | −1% | +1% | +1% |
| typical/select/element@text1 | 70.5 | +1% | 0% | 0% |
| typical/tabs/theme | 728 | 0% | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/select/element@q3978 | −38% | −42%..−35% | −37% | −37% | −37% | −40% | −41% | 🟢 |
| huge/tabs/preview | −12% | −13%..−11% | −12% | −13% | −13% | −11% | −13% | 🟢 |

## Counters (information)
- typical/select/element@paneldynamic1 (30D): expressionRuns 58 → 60 (work)
- typical/tabs/theme (7D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
