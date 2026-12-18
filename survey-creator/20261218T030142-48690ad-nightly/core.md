# survey-creator · core · 18.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50213910499

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 137 | 0% | +2% | −4% |
| huge/edit/property | 61.3 | −1% | +1% | −5% |
| huge/load/json | 635 | −1% | 0% | +4% |
| huge/output/dispose ᶜ | 1 | 0% | +7% | +9% |
| huge/output/text | 120 | 0% | 0% | −9% |
| huge/select/element@q3978 | 110 | +3% | +4% | 🟢 **−39%** |
| huge/tabs/designer | 67.2 | +1% | +2% | −3% |
| huge/tabs/json | 391 | 0% | +1% | −4% |
| huge/tabs/logic | 305 | +1% | 0% | +2% |
| huge/tabs/preview | 758 | −1% | 0% | −2% |
| huge/tabs/roundtrip ᶜ | 3833 | 0% | +2% | −2% |
| huge/tabs/translation | 110 | −1% | −4% | −3% |
| locales/load/json | 249 | −1% | +2% | +4% |
| locales/tabs/translation | 137 | −2% | +1% | +1% |
| typical/edit/add-question | 66.1 | −2% | +1% | −6% |
| typical/edit/convert@dropdown1 | 113 | +1% | 0% | −5% |
| typical/edit/delete | 120 | 0% | +1% | −1% |
| typical/edit/property | 25 | −1% | −1% | −1% |
| typical/edit/undo-redo | 134 | 0% | +2% | +4% |
| typical/load/json | 154 | +1% | 0% | +2% |
| typical/select/element@checkbox1 | 73.2 | +1% | +2% | −5% |
| typical/select/element@dropdown1 | 78.2 | −2% | 0% | −5% |
| typical/select/element@matrixdynamic1 | 119 | 0% | −2% | −5% |
| typical/select/element@page1 | 32.9 | +2% | +1% | +2% |
| typical/select/element@panel1 | 35.2 | 0% | +3% | +3% |
| typical/select/element@paneldynamic1 | 99.7 | 0% | −2% | −6% |
| typical/select/element@survey | 78.5 | +1% | +4% | +4% |
| typical/select/element@text1 | 57.6 | 0% | +4% | −4% |
| typical/tabs/theme | 1028 | +1% | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/select/element@q3978 | −39% | −40%..−36% | −38% | −37% | −37% | −39% | −38% | 🟢 |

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
