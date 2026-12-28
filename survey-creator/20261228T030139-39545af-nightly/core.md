# survey-creator · core · 28.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52213718917

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 93.2 | 0% | +5% | +1% |
| huge/edit/property | 54.7 | 0% | 0% | +3% |
| huge/load/json | 563 | 0% | +4% | +1% |
| huge/output/dispose ᶜ | 0.95 | 0% | +10% | +1% |
| huge/output/text | 135 | +2% | −2% | 0% |
| huge/select/element@q3978 | 133 | 0% | −1% | +2% |
| huge/tabs/designer | 70.2 | +1% | +1% | −2% |
| huge/tabs/json | 362 | 0% | +1% | +1% |
| huge/tabs/logic | 289 | 0% | −1% | +1% |
| huge/tabs/preview | 829 | −1% | +3% | +6% |
| huge/tabs/roundtrip ᶜ | 4780 | +1% | +2% | 0% |
| huge/tabs/translation | 143 | +5% | +3% | +7% |
| locales/load/json | 254 | 0% | +5% | +8% |
| locales/tabs/translation | 145 | +3% | +2% | +6% |
| typical/edit/add-question | 64.4 | 0% | −2% | +5% |
| typical/edit/convert@dropdown1 | 84.2 | 0% | 0% | +3% |
| typical/edit/delete | 95.2 | −4% | 0% | +4% |
| typical/edit/property | 21 | −1% | +1% | +2% |
| typical/edit/undo-redo | 104 | +1% | +3% | +7% |
| typical/load/json | 158 | −1% | +1% | +6% |
| typical/select/element@checkbox1 | 78.9 | −1% | +2% | +4% |
| typical/select/element@dropdown1 | 77.8 | −1% | 0% | +4% |
| typical/select/element@matrixdynamic1 | 123 | −1% | +1% | 0% |
| typical/select/element@page1 | 47.6 | −1% | +2% | +6% |
| typical/select/element@panel1 | 57.6 | +2% | −1% | +4% |
| typical/select/element@paneldynamic1 | 64.6 | −2% | −1% | 0% |
| typical/select/element@survey | 117 | +2% | +1% | +1% |
| typical/select/element@text1 | 93.3 | +1% | +2% | +4% |
| typical/tabs/theme | 611 | 0% | +1% | +3% |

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
