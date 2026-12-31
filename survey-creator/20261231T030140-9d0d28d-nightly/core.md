# survey-creator · core · 31.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52890648173

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 96.5 | +1% | +3% | +1% |
| huge/edit/property | 45.1 | +3% | +2% | +1% |
| huge/load/json | 928 | +1% | +5% | +7% |
| huge/output/dispose ᶜ | 1.18 | −3% | 0% | +3% |
| huge/output/text | 134 | +2% | −1% | +1% |
| huge/select/element@q3978 | 131 | 0% | +2% | +6% |
| huge/tabs/designer | 58.5 | 0% | −1% | +1% |
| huge/tabs/json | 381 | +1% | 0% | −1% |
| huge/tabs/logic | 312 | −1% | +4% | +5% |
| huge/tabs/preview | 1395 | −1% | +2% | +5% |
| huge/tabs/roundtrip ᶜ | 3790 | 0% | +2% | +5% |
| huge/tabs/translation | 132 | +2% | +4% | +4% |
| locales/load/json | 214 | +1% | +4% | +9% |
| locales/tabs/translation | 90.1 | +1% | +1% | +1% |
| typical/edit/add-question | 87.4 | +1% | +1% | +1% |
| typical/edit/convert@dropdown1 | 116 | 0% | +1% | +3% |
| typical/edit/delete | 87.1 | +1% | +3% | +2% |
| typical/edit/property | 21.2 | +3% | +2% | +8% |
| typical/edit/undo-redo | 95.7 | +1% | +4% | +8% |
| typical/load/json | 256 | +1% | +2% | +8% |
| typical/select/element@checkbox1 | 75.9 | +1% | +1% | +7% |
| typical/select/element@dropdown1 | 115 | +1% | +1% | +6% |
| typical/select/element@matrixdynamic1 | 73 | +1% | +1% | +4% |
| typical/select/element@page1 | 37.6 | +1% | 0% | +9% |
| typical/select/element@panel1 | 37.9 | −4% | +2% | −2% |
| typical/select/element@paneldynamic1 | 85.3 | +1% | +1% | +5% |
| typical/select/element@survey | 118 | +1% | −1% | +2% |
| typical/select/element@text1 | 66.8 | 0% | −1% | +4% |
| typical/tabs/theme | 834 | −1% | +1% | +1% |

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
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
