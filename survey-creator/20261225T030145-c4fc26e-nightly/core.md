# survey-creator · core · 25.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51713689395

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 106 | 0% | −1% | −5% |
| huge/edit/property | 63.3 | +2% | 0% | −4% |
| huge/load/json | 813 | +3% | +5% | +7% |
| huge/output/dispose ᶜ | 0.94 | +4% | +9% | +6% |
| huge/output/text | 120 | +1% | 0% | +1% |
| huge/select/element@q3978 | 114 | +2% | +2% | 0% |
| huge/tabs/designer | 55.6 | +1% | −3% | +1% |
| huge/tabs/json | 370 | +1% | +2% | +1% |
| huge/tabs/logic | 438 | −1% | 0% | 0% |
| huge/tabs/preview | 837 | +2% | +2% | −1% |
| huge/tabs/roundtrip ᶜ | 4572 | +2% | +2% | +1% |
| huge/tabs/translation | 127 | 0% | +4% | −2% |
| locales/load/json | 266 | +4% | +4% | +6% |
| locales/tabs/translation | 88.9 | −1% | +3% | −3% |
| typical/edit/add-question | 70.2 | −1% | +3% | −2% |
| typical/edit/convert@dropdown1 | 83.3 | +2% | 0% | 0% |
| typical/edit/delete | 109 | +2% | +2% | 0% |
| typical/edit/property | 34.1 | +1% | +2% | −9% |
| typical/edit/undo-redo | 102 | 0% | +3% | +6% |
| typical/load/json | 141 | +2% | +4% | +8% |
| typical/select/element@checkbox1 | 111 | +1% | 0% | −4% |
| typical/select/element@dropdown1 | 98.3 | +1% | +1% | −2% |
| typical/select/element@matrixdynamic1 | 83 | −1% | −1% | −2% |
| typical/select/element@page1 | 34.3 | +1% | +3% | +3% |
| typical/select/element@panel1 | 40.7 | +1% | 0% | +4% |
| typical/select/element@paneldynamic1 | 88.9 | +1% | 0% | −3% |
| typical/select/element@survey | 117 | 0% | −3% | +3% |
| typical/select/element@text1 | 71.4 | +1% | −1% | −4% |
| typical/tabs/theme | 743 | 0% | 0% | 0% |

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
