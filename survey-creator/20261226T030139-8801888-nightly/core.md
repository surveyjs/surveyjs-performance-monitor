# survey-creator · core · 26.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51887543831

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 141 | 0% | 0% | −6% |
| huge/edit/property | 61.6 | +1% | −2% | −8% |
| huge/load/json | 557 | −1% | +5% | +9% |
| huge/output/dispose ᶜ | 0.65 | −4% | +2% | +2% |
| huge/output/text | 174 | +2% | +1% | −3% |
| huge/select/element@q3978 | 166 | +1% | 0% | −1% |
| huge/tabs/designer | 50.5 | −4% | −2% | +3% |
| huge/tabs/json | 434 | −1% | +1% | −1% |
| huge/tabs/logic | 270 | −2% | −2% | −2% |
| huge/tabs/preview | 852 | 0% | +1% | +1% |
| huge/tabs/roundtrip ᶜ | 5352 | +1% | +2% | −1% |
| huge/tabs/translation | 133 | +4% | +6% | +4% |
| locales/load/json | 240 | +1% | +6% | +7% |
| locales/tabs/translation | 107 | 0% | −1% | −6% |
| typical/edit/add-question | 104 | +3% | −1% | −5% |
| typical/edit/convert@dropdown1 | 77.5 | −1% | +2% | −5% |
| typical/edit/delete | 92.6 | +1% | −1% | −2% |
| typical/edit/property | 21.6 | 0% | −3% | −11% |
| typical/edit/undo-redo | 145 | +1% | +2% | +9% |
| typical/load/json | 246 | −1% | +5% | +6% |
| typical/select/element@checkbox1 | 108 | 0% | 0% | −5% |
| typical/select/element@dropdown1 | 76.2 | −1% | +1% | −1% |
| typical/select/element@matrixdynamic1 | 125 | −1% | +2% | −1% |
| typical/select/element@page1 | 32.5 | +1% | +1% | +7% |
| typical/select/element@panel1 | 38 | 0% | +2% | +4% |
| typical/select/element@paneldynamic1 | 78.2 | 0% | 0% | −4% |
| typical/select/element@survey | 77.7 | +1% | +3% | +5% |
| typical/select/element@text1 | 88.2 | +2% | +3% | −5% |
| typical/tabs/theme | 751 | +1% | 0% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/property | −11% | −20%..−4% | −18% | −11% | −8% | −11% | −13% | 🔴 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/edit/property (30D): expressionRuns 330 → 310 (work)
- huge/load/json (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/load/json (30D): expressionRuns 48 → 52 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/add-question (30D): expressionRuns 73 → 69 (work)
- typical/edit/convert@dropdown1 (30D): expressionRuns 66 → 62 (work)
- typical/edit/delete (30D): expressionRuns 66 → 62 (work)
- typical/edit/property (30D): expressionRuns 320 → 300 (work)
- typical/edit/undo-redo (30D): expressionRuns 72 → 78 (work)
- typical/load/json (30D): expressionRuns 51 → 55 (work)
- typical/select/element@checkbox1 (30D): expressionRuns 66 → 62 (work)
- typical/select/element@dropdown1 (30D): expressionRuns 66 → 62 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/select/element@paneldynamic1 (30D): expressionRuns 64 → 60 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/select/element@text1 (30D): expressionRuns 64 → 60 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
