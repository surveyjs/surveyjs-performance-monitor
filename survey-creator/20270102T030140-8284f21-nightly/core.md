# survey-creator · core · 02.01.2027 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53239289377

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 123 | −1% | +7% | +5% |
| huge/edit/property | 54.5 | 0% | +1% | +1% |
| huge/load/json | 946 | +1% | 0% | +5% |
| huge/output/dispose ᶜ | 0.74 | +1% | +3% | +4% |
| huge/output/text | 115 | −1% | −2% | +2% |
| huge/select/element@q3978 | 117 | +2% | +1% | +4% |
| huge/tabs/designer | 60.1 | +2% | −3% | +1% |
| huge/tabs/json | 430 | +2% | 0% | +3% |
| huge/tabs/logic | 469 | +3% | +3% | +3% |
| huge/tabs/preview | 844 | +1% | −1% | +3% |
| huge/tabs/roundtrip ᶜ | 3909 | 0% | +1% | +3% |
| huge/tabs/translation | 170 | 0% | +3% | +4% |
| locales/load/json | 409 | −1% | 0% | +7% |
| locales/tabs/translation | 93.8 | +1% | 0% | 0% |
| typical/edit/add-question | 97.7 | +1% | −4% | 0% |
| typical/edit/convert@dropdown1 | 116 | 0% | +2% | +3% |
| typical/edit/delete | 95.5 | +1% | +1% | +7% |
| typical/edit/property | 21.5 | +4% | +1% | +3% |
| typical/edit/undo-redo | 145 | +1% | +1% | +8% |
| typical/load/json | 162 | −1% | +2% | +7% |
| typical/select/element@checkbox1 | 84.3 | 0% | +1% | +3% |
| typical/select/element@dropdown1 | 115 | 0% | −1% | +5% |
| typical/select/element@matrixdynamic1 | 75.7 | +2% | −3% | −1% |
| typical/select/element@page1 | 33.7 | +2% | 0% | +3% |
| typical/select/element@panel1 | 54.1 | +2% | −1% | 0% |
| typical/select/element@paneldynamic1 | 67.7 | 0% | +3% | +1% |
| typical/select/element@survey | 81.4 | +2% | +2% | +7% |
| typical/select/element@text1 | 94.5 | −1% | +1% | +4% |
| typical/tabs/theme | 1050 | 0% | +1% | 0% |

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
