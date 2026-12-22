# survey-creator · core · 22.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50959265997

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 107 | −1% | −1% | −4% |
| huge/edit/property | 42.7 | +1% | −1% | −3% |
| huge/load/json | 787 | 0% | −1% | +2% |
| huge/output/dispose ᶜ | 0.94 | −1% | +7% | −4% |
| huge/output/text | 111 | +1% | −2% | 0% |
| huge/select/element@q3978 | 111 | −2% | +3% | +1% |
| huge/tabs/designer | 59.7 | +2% | +2% | −1% |
| huge/tabs/json | 349 | +1% | 0% | −1% |
| huge/tabs/logic | 293 | +1% | +1% | 0% |
| huge/tabs/preview | 1366 | +1% | −1% | −4% |
| huge/tabs/roundtrip ᶜ | 3579 | +1% | +1% | 0% |
| huge/tabs/translation | 161 | −1% | −2% | 0% |
| locales/load/json | 217 | −1% | +2% | +4% |
| locales/tabs/translation | 158 | +1% | +1% | −3% |
| typical/edit/add-question | 76.6 | +4% | 0% | −1% |
| typical/edit/convert@dropdown1 | 82.2 | +1% | 0% | −5% |
| typical/edit/delete | 90.9 | −2% | −3% | −2% |
| typical/edit/property | 24.9 | +1% | +2% | −7% |
| typical/edit/undo-redo | 104 | 0% | +1% | +7% |
| typical/load/json | 137 | −1% | +3% | +2% |
| typical/select/element@checkbox1 | 73.6 | −1% | +1% | −4% |
| typical/select/element@dropdown1 | 86.9 | 0% | +1% | −1% |
| typical/select/element@matrixdynamic1 | 118 | −2% | −2% | −2% |
| typical/select/element@page1 | 33.2 | 0% | −3% | +3% |
| typical/select/element@panel1 | 51 | −4% | −3% | 0% |
| typical/select/element@paneldynamic1 | 117 | +1% | 0% | −5% |
| typical/select/element@survey | 102 | −1% | +2% | +3% |
| typical/select/element@text1 | 70.6 | −1% | +1% | −5% |
| typical/tabs/theme | 742 | 0% | −1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/edit/property (30D): expressionRuns 330 → 310 (work)
- huge/load/json (7D): expressionRuns 48 → 52 (work)
- huge/load/json (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/load/json (7D): expressionRuns 48 → 52 (work)
- locales/load/json (30D): expressionRuns 48 → 52 (work)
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
