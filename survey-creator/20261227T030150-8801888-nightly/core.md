# survey-creator · core · 27.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52047881365

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 110 | +2% | +2% | +4% |
| huge/edit/property | 46.6 | −1% | +1% | −3% |
| huge/load/json | 913 | 0% | +2% | +6% |
| huge/output/dispose ᶜ | 0.89 | −3% | +4% | +2% |
| huge/output/text | 168 | −2% | 0% | −2% |
| huge/select/element@q3978 | 168 | 0% | +1% | +4% |
| huge/tabs/designer | 56.7 | 0% | −2% | +5% |
| huge/tabs/json | 604 | 0% | +1% | +3% |
| huge/tabs/logic | 460 | −1% | −3% | −2% |
| huge/tabs/preview | 1389 | −1% | +2% | +5% |
| huge/tabs/roundtrip ᶜ | 5701 | 0% | +2% | +3% |
| huge/tabs/translation | 118 | +1% | +4% | +3% |
| locales/load/json | 422 | 0% | +4% | +8% |
| locales/tabs/translation | 86.2 | −1% | −3% | +4% |
| typical/edit/add-question | 68.9 | +4% | +1% | +1% |
| typical/edit/convert@dropdown1 | 78.1 | 0% | 0% | +5% |
| typical/edit/delete | 142 | +2% | 0% | +3% |
| typical/edit/property | 32.4 | +2% | −2% | +1% |
| typical/edit/undo-redo | 97.9 | 0% | +1% | +9% |
| typical/load/json | 244 | −1% | +5% | +8% |
| typical/select/element@checkbox1 | 108 | −1% | 0% | +1% |
| typical/select/element@dropdown1 | 115 | −1% | +1% | +3% |
| typical/select/element@matrixdynamic1 | 122 | +3% | +1% | −1% |
| typical/select/element@page1 | 34.3 | −1% | +2% | +5% |
| typical/select/element@panel1 | 53.4 | −1% | +2% | +2% |
| typical/select/element@paneldynamic1 | 126 | +1% | 0% | +1% |
| typical/select/element@survey | 113 | 0% | 0% | 0% |
| typical/select/element@text1 | 73 | 0% | +1% | +2% |
| typical/tabs/theme | 845 | 0% | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters

## Counters (information)
- huge/load/json (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/load/json (30D): expressionRuns 48 → 52 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/undo-redo (30D): expressionRuns 72 → 78 (work)
- typical/load/json (30D): expressionRuns 51 → 55 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
