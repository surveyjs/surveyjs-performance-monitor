# survey-creator · core · 24.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51496618265

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 145 | 0% | −1% | −7% |
| huge/edit/property | 51.7 | +5% | −1% | −4% |
| huge/load/json | 807 | 0% | +1% | +2% |
| huge/output/dispose ᶜ | 0.68 | +1% | +2% | +1% |
| huge/output/text | 105 | 0% | +3% | −3% |
| huge/select/element@q3978 | 134 | 0% | 0% | −1% |
| huge/tabs/designer | 67.2 | 0% | −1% | +3% |
| huge/tabs/json | 421 | −1% | +1% | 0% |
| huge/tabs/logic | 306 | +2% | +2% | 0% |
| huge/tabs/preview | 1352 | −1% | −2% | −3% |
| huge/tabs/roundtrip ᶜ | 4399 | −1% | −1% | −3% |
| huge/tabs/translation | 112 | 0% | +1% | −3% |
| locales/load/json | 217 | −3% | +2% | +3% |
| locales/tabs/translation | 92.2 | +1% | +3% | −4% |
| typical/edit/add-question | 74.6 | −3% | −4% | −4% |
| typical/edit/convert@dropdown1 | 83.4 | −1% | −1% | −4% |
| typical/edit/delete | 146 | −1% | −1% | −1% |
| typical/edit/property | 22.1 | +1% | −5% | −10% |
| typical/edit/undo-redo | 75 | −4% | +2% | +7% |
| typical/load/json | 247 | −2% | +4% | +5% |
| typical/select/element@checkbox1 | 88.7 | −1% | +3% | −5% |
| typical/select/element@dropdown1 | 96.3 | −2% | +6% | −3% |
| typical/select/element@matrixdynamic1 | 73.8 | 0% | +1% | −2% |
| typical/select/element@page1 | 46.7 | −1% | +1% | +8% |
| typical/select/element@panel1 | 54.5 | −1% | −2% | +1% |
| typical/select/element@paneldynamic1 | 76.1 | +1% | −2% | −4% |
| typical/select/element@survey | 97.8 | −6% | −5% | +3% |
| typical/select/element@text1 | 64.9 | +1% | −2% | −1% |
| typical/tabs/theme | 744 | 0% | +1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters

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
