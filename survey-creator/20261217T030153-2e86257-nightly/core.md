# survey-creator · core · 17.12.2026 03:01 UTC

> not run (worker failed): survey-creator-js huge/designer/collapse-all https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49964121621/job/154009393505 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49964121621

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 142 | +1% | +3% | +1% |
| huge/edit/property | 55.7 | 0% | −1% | −1% |
| huge/load/json | 537 | 0% | 0% | +5% |
| huge/output/dispose ᶜ | 0.98 | +2% | −6% | +3% |
| huge/output/text | 134 | 0% | 0% | −8% |
| huge/select/element@q3978 | 137 | −1% | +1% | 🟢 **−40%** |
| huge/tabs/designer | 54.7 | +4% | 0% | −8% |
| huge/tabs/json | 350 | 0% | 0% | −5% |
| huge/tabs/logic | 296 | 0% | −2% | +2% |
| huge/tabs/preview | 1160 | 0% | −1% | −8% |
| huge/tabs/roundtrip ᶜ | 5311 | 0% | 0% | −6% |
| huge/tabs/translation | 159 | −1% | 0% | −1% |
| locales/load/json | 412 | 0% | +1% | +4% |
| locales/tabs/translation | 153 | 0% | +1% | +4% |
| typical/edit/add-question | 102 | −1% | +1% | +4% |
| typical/edit/convert@dropdown1 | 82.5 | +1% | +2% | −2% |
| typical/edit/delete | 108 | +1% | +2% | 0% |
| typical/edit/property | 34.1 | 0% | +5% | 0% |
| typical/edit/undo-redo | 81 | 0% | +5% | +1% |
| typical/load/json | 173 | +1% | +3% | +4% |
| typical/select/element@checkbox1 | 91.3 | −9% | +7% | −2% |
| typical/select/element@dropdown1 | 111 | −2% | +2% | +1% |
| typical/select/element@matrixdynamic1 | 122 | −2% | +2% | −4% |
| typical/select/element@page1 | 26.9 | +1% | +3% | +1% |
| typical/select/element@panel1 | 37 | −4% | +1% | +1% |
| typical/select/element@paneldynamic1 | 88 | 0% | +1% | −5% |
| typical/select/element@survey | 78.7 | +1% | +1% | +3% |
| typical/select/element@text1 | 91 | +1% | 0% | −2% |
| typical/tabs/theme | 1055 | −2% | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/select/element@q3978 | −40% | −43%..−37% | −41% | −38% | −39% | −41% | −41% | 🟢 |

## Counters (information)
- huge/load/json (1D): expressionRuns 48 → 52 (work)
- huge/load/json (7D): expressionRuns 48 → 52 (work)
- huge/load/json (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/load/json (1D): expressionRuns 48 → 52 (work)
- locales/load/json (7D): expressionRuns 48 → 52 (work)
- locales/load/json (30D): expressionRuns 48 → 52 (work)
- locales/tabs/translation (7D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/undo-redo (1D): expressionRuns 72 → 78 (work)
- typical/edit/undo-redo (7D): expressionRuns 72 → 78 (work)
- typical/edit/undo-redo (30D): expressionRuns 72 → 78 (work)
- typical/load/json (1D): expressionRuns 51 → 55 (work)
- typical/load/json (7D): expressionRuns 51 → 55 (work)
- typical/load/json (30D): expressionRuns 51 → 55 (work)
- typical/select/element@survey (1D): expressionRuns 48 → 52 (work)
- typical/select/element@survey (7D): expressionRuns 48 → 52 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
