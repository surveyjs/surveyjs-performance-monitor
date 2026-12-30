# survey-creator · core · 30.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52667490071

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 150 | build failed | +2% | +4% |
| huge/edit/property | 56.2 | build failed | −1% | +3% |
| huge/load/json | 910 | build failed | +3% | +7% |
| huge/output/dispose ᶜ | 0.77 | build failed | 0% | −1% |
| huge/output/text | 110 | build failed | +4% | +1% |
| huge/select/element@q3978 | 168 | build failed | +2% | +3% |
| huge/tabs/designer | 67.6 | build failed | 0% | +3% |
| huge/tabs/json | 490 | build failed | 0% | −1% |
| huge/tabs/logic | 494 | build failed | −1% | +5% |
| huge/tabs/preview | 829 | build failed | +2% | +3% |
| huge/tabs/roundtrip ᶜ | 5705 | build failed | +2% | +3% |
| huge/tabs/translation | 118 | build failed | +3% | +3% |
| locales/load/json | 258 | build failed | +2% | +10% |
| locales/tabs/translation | 141 | build failed | +2% | +6% |
| typical/edit/add-question | 73.7 | build failed | −3% | −2% |
| typical/edit/convert@dropdown1 | 94 | build failed | −1% | +5% |
| typical/edit/delete | 151 | build failed | +2% | +5% |
| typical/edit/property | 21.2 | build failed | +1% | −1% |
| typical/edit/undo-redo | 149 | build failed | −4% | +6% |
| typical/load/json | 256 | build failed | +2% | 🔴 **+10%** |
| typical/select/element@checkbox1 | 114 | build failed | 0% | +3% |
| typical/select/element@dropdown1 | 119 | build failed | +3% | +4% |
| typical/select/element@matrixdynamic1 | 74.1 | build failed | +2% | +3% |
| typical/select/element@page1 | 39 | build failed | −1% | +4% |
| typical/select/element@panel1 | 54.7 | build failed | +6% | 0% |
| typical/select/element@paneldynamic1 | 87.4 | build failed | +1% | +15% |
| typical/select/element@survey | 116 | build failed | −4% | +2% |
| typical/select/element@text1 | 61.7 | build failed | −1% | +4% |
| typical/tabs/theme | 1105 | build failed | −1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/load/json | +10% | +6%..+15% | +12% | +13% | +10% | +7% | +10% | 🟢 |
| typical/select/element@paneldynamic1 | +15% | −3%..+32% | +14% | +20% | 0% | +18% | +16% | 🔴 |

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

## 1D: the build job failed

Δ = today / build − 1.
