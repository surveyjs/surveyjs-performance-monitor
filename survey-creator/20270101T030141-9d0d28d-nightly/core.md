# survey-creator · core · 01.01.2027 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53079441753

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 104 | = today | +3% | +4% |
| huge/edit/property | 36.9 | = today | 0% | +3% |
| huge/load/json | 842 | = today | 0% | +6% |
| huge/output/dispose ᶜ | 0.94 | = today | +2% | +1% |
| huge/output/text | 171 | = today | −1% | 0% |
| huge/select/element@q3978 | 138 | = today | +1% | +5% |
| huge/tabs/designer | 59.6 | = today | −1% | +2% |
| huge/tabs/json | 464 | = today | 0% | −1% |
| huge/tabs/logic | 294 | = today | +5% | +2% |
| huge/tabs/preview | 836 | = today | +1% | +3% |
| huge/tabs/roundtrip ᶜ | 7623 | = today | +1% | +1% |
| huge/tabs/translation | 161 | = today | +6% | +4% |
| locales/load/json | 401 | = today | 0% | +7% |
| locales/tabs/translation | 90.7 | = today | +1% | 0% |
| typical/edit/add-question | 66.5 | = today | +3% | −2% |
| typical/edit/convert@dropdown1 | 86.7 | = today | +1% | +3% |
| typical/edit/delete | 116 | = today | +3% | +4% |
| typical/edit/property | 22.6 | = today | +5% | +6% |
| typical/edit/undo-redo | 145 | = today | +4% | +5% |
| typical/load/json | 182 | = today | +1% | +5% |
| typical/select/element@checkbox1 | 111 | = today | +1% | +3% |
| typical/select/element@dropdown1 | 92.7 | = today | 0% | +6% |
| typical/select/element@matrixdynamic1 | 74.4 | = today | +1% | +4% |
| typical/select/element@page1 | 37.6 | = today | −2% | +9% |
| typical/select/element@panel1 | 41 | = today | +1% | +4% |
| typical/select/element@paneldynamic1 | 120 | = today | +2% | +2% |
| typical/select/element@survey | 89 | = today | −1% | +1% |
| typical/select/element@text1 | 63.4 | = today | −1% | +5% |
| typical/tabs/theme | 756 | = today | −1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters

## Counters (information)
- huge/edit/add-question (7D): surveysCreated 2 → 1 (work)
- huge/edit/add-question (30D): surveysCreated 2 → 1 (work)
- huge/load/json (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/load/json (30D): expressionRuns 48 → 52 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/add-question (7D): surveysCreated 2 → 1 (work)
- typical/edit/add-question (30D): surveysCreated 2 → 1 (work)
- typical/edit/undo-redo (30D): expressionRuns 72 → 78 (work)
- typical/load/json (30D): expressionRuns 51 → 55 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)

Δ = today / build − 1.
