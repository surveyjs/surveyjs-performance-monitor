# survey-creator · core · 19.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50435078368

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 131 | 0% | +1% | −4% |
| huge/edit/property | 43.2 | +2% | +2% | +3% |
| huge/load/json | 625 | −1% | −1% | +2% |
| huge/output/dispose ᶜ | 0.81 | −1% | −5% | −6% |
| huge/output/text | 111 | −1% | +2% | 0% |
| huge/select/element@q3978 | 105 | +1% | 0% | −3% |
| huge/tabs/designer | 76.2 | 0% | −1% | +1% |
| huge/tabs/json | 506 | −3% | 0% | +1% |
| huge/tabs/logic | 303 | −1% | +1% | 0% |
| huge/tabs/preview | 747 | +1% | +1% | −3% |
| huge/tabs/roundtrip ᶜ | 3777 | 0% | 0% | +1% |
| huge/tabs/translation | 124 | 0% | −2% | −2% |
| locales/load/json | 290 | +1% | +3% | +5% |
| locales/tabs/translation | 159 | 0% | −7% | +3% |
| typical/edit/add-question | 70.7 | +2% | 0% | −3% |
| typical/edit/convert@dropdown1 | 75.7 | 0% | +2% | −4% |
| typical/edit/delete | 112 | +1% | +1% | 0% |
| typical/edit/property | 26.9 | −3% | −1% | −5% |
| typical/edit/undo-redo | 116 | 0% | +6% | +3% |
| typical/load/json | 188 | 0% | +2% | +2% |
| typical/select/element@checkbox1 | 63.9 | 0% | +3% | −1% |
| typical/select/element@dropdown1 | 80.3 | −1% | +1% | −5% |
| typical/select/element@matrixdynamic1 | 104 | +2% | 0% | −1% |
| typical/select/element@page1 | 46.6 | 0% | 0% | +5% |
| typical/select/element@panel1 | 30.8 | +2% | +4% | +3% |
| typical/select/element@paneldynamic1 | 107 | −1% | 0% | −6% |
| typical/select/element@survey | 119 | −1% | −2% | 0% |
| typical/select/element@text1 | 63.1 | +3% | +2% | −5% |
| typical/tabs/theme | 1040 | 0% | 0% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/edit/property (30D): expressionRuns 330 → 310 (work)
- huge/load/json (7D): expressionRuns 48 → 52 (work)
- huge/load/json (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/load/json (7D): expressionRuns 48 → 52 (work)
- locales/load/json (30D): expressionRuns 48 → 52 (work)
- locales/tabs/translation (7D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/add-question (30D): expressionRuns 73 → 69 (work)
- typical/edit/convert@dropdown1 (30D): expressionRuns 66 → 62 (work)
- typical/edit/delete (30D): expressionRuns 66 → 62 (work)
- typical/edit/property (30D): expressionRuns 320 → 300 (work)
- typical/edit/undo-redo (7D): expressionRuns 72 → 78 (work)
- typical/edit/undo-redo (30D): expressionRuns 72 → 78 (work)
- typical/load/json (7D): expressionRuns 51 → 55 (work)
- typical/load/json (30D): expressionRuns 51 → 55 (work)
- typical/select/element@checkbox1 (30D): expressionRuns 66 → 62 (work)
- typical/select/element@dropdown1 (30D): expressionRuns 66 → 62 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/select/element@paneldynamic1 (30D): expressionRuns 64 → 60 (work)
- typical/select/element@survey (7D): expressionRuns 48 → 52 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/select/element@text1 (30D): expressionRuns 64 → 60 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
