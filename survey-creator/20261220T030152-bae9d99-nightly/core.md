# survey-creator · core · 20.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50573367520

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 105 | +1% | +1% | −3% |
| huge/edit/property | 46.7 | 0% | +1% | −6% |
| huge/load/json | 535 | −1% | +1% | +4% |
| huge/output/dispose ᶜ | 0.7 | 0% | +7% | 0% |
| huge/output/text | 132 | +1% | −3% | −2% |
| huge/select/element@q3978 | 165 | +1% | 0% | −2% |
| huge/tabs/designer | 79.4 | −1% | +1% | +3% |
| huge/tabs/json | 349 | +1% | 0% | +1% |
| huge/tabs/logic | 311 | −1% | −1% | +1% |
| huge/tabs/preview | 817 | 0% | 0% | −1% |
| huge/tabs/roundtrip ᶜ | 4687 | 0% | +1% | −1% |
| huge/tabs/translation | 98 | 0% | −5% | −4% |
| locales/load/json | 252 | −1% | +1% | +3% |
| locales/tabs/translation | 112 | 0% | −1% | +1% |
| typical/edit/add-question | 63.8 | +1% | −2% | −5% |
| typical/edit/convert@dropdown1 | 78.5 | −1% | −3% | −3% |
| typical/edit/delete | 88 | −2% | +2% | −1% |
| typical/edit/property | 20.6 | −1% | +4% | −14% |
| typical/edit/undo-redo | 92.9 | −1% | +5% | +3% |
| typical/load/json | 157 | −1% | +1% | +2% |
| typical/select/element@checkbox1 | 73.4 | 0% | 0% | −3% |
| typical/select/element@dropdown1 | 79 | −1% | +4% | −3% |
| typical/select/element@matrixdynamic1 | 84.6 | +2% | +3% | −1% |
| typical/select/element@page1 | 32.2 | +1% | +3% | +4% |
| typical/select/element@panel1 | 55.4 | 0% | +2% | +3% |
| typical/select/element@paneldynamic1 | 90.2 | +1% | −1% | −4% |
| typical/select/element@survey | 87.8 | 0% | −1% | +3% |
| typical/select/element@text1 | 56.9 | −2% | +1% | −5% |
| typical/tabs/theme | 832 | 0% | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/property | −14% | −26%..+4% | −12% | −22% | −8% | −16% | −3% | 🔴 |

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
