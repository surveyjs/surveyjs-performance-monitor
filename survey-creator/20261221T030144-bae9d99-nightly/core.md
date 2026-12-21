# survey-creator · core · 21.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50718220823

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 114 | −1% | +5% | −4% |
| huge/edit/property | 44 | −2% | 0% | −5% |
| huge/load/json | 655 | 0% | +1% | +1% |
| huge/output/dispose ᶜ | 0.68 | +1% | 0% | −3% |
| huge/output/text | 176 | +1% | 0% | −1% |
| huge/select/element@q3978 | 114 | 0% | +1% | −4% |
| huge/tabs/designer | 60.3 | +2% | +4% | 0% |
| huge/tabs/json | 360 | −3% | 0% | +8% |
| huge/tabs/logic | 368 | −1% | +1% | 0% |
| huge/tabs/preview | 772 | −1% | 0% | −2% |
| huge/tabs/roundtrip ᶜ | 3716 | −1% | 0% | −2% |
| huge/tabs/translation | 124 | +1% | 0% | −2% |
| locales/load/json | 244 | +1% | +2% | +4% |
| locales/tabs/translation | 92.5 | −3% | −3% | −3% |
| typical/edit/add-question | 65.8 | 0% | +2% | −4% |
| typical/edit/convert@dropdown1 | 75.5 | 0% | −1% | −4% |
| typical/edit/delete | 142 | 0% | +1% | 0% |
| typical/edit/property | 33.8 | +1% | +1% | −9% |
| typical/edit/undo-redo | 110 | 0% | +5% | +10% |
| typical/load/json | 156 | 0% | +2% | +4% |
| typical/select/element@checkbox1 | 84.7 | +1% | +2% | −3% |
| typical/select/element@dropdown1 | 114 | −1% | +1% | −2% |
| typical/select/element@matrixdynamic1 | 131 | −1% | −2% | −3% |
| typical/select/element@page1 | 32 | −1% | −2% | +1% |
| typical/select/element@panel1 | 38.1 | 0% | +3% | +2% |
| typical/select/element@paneldynamic1 | 89.5 | 0% | +3% | −6% |
| typical/select/element@survey | 79.4 | −1% | +2% | +3% |
| typical/select/element@text1 | 70.5 | −1% | +1% | −5% |
| typical/tabs/theme | 739 | +1% | −1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/property | −9% | −15%..−5% | −11% | −9% | −8% | −9% | −14% | 🔴 |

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
