# survey-creator · core · 29.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52437647953

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 107 | 0% | +1% | +2% |
| huge/edit/property | 34.4 | +1% | +3% | +1% |
| huge/load/json | 937 | 0% | +4% | +7% |
| huge/output/dispose ᶜ | 1.19 | +6% | +12% | +13% |
| huge/output/text | 168 | 0% | −2% | 0% |
| huge/select/element@q3978 | 137 | 0% | +2% | +3% |
| huge/tabs/designer | 62 | 0% | +1% | +2% |
| huge/tabs/json | 637 | 0% | 0% | +2% |
| huge/tabs/logic | 274 | +5% | +1% | +2% |
| huge/tabs/preview | 1055 | −1% | +1% | +4% |
| huge/tabs/roundtrip ᶜ | 4164 | −2% | +2% | +3% |
| huge/tabs/translation | 105 | 0% | +5% | +3% |
| locales/load/json | 405 | −2% | +4% | +7% |
| locales/tabs/translation | 94.2 | +3% | +3% | +1% |
| typical/edit/add-question | 99.4 | +1% | −1% | +2% |
| typical/edit/convert@dropdown1 | 94.3 | +1% | +2% | +3% |
| typical/edit/delete | 92.8 | +1% | +2% | +4% |
| typical/edit/property | 22.9 | +1% | 0% | +5% |
| typical/edit/undo-redo | 104 | +1% | +4% | +11% |
| typical/load/json | 249 | +2% | +6% | +8% |
| typical/select/element@checkbox1 | 69.3 | +2% | −1% | +6% |
| typical/select/element@dropdown1 | 122 | +1% | +5% | +7% |
| typical/select/element@matrixdynamic1 | 86.5 | +2% | +1% | +4% |
| typical/select/element@page1 | 33.2 | 0% | +5% | +5% |
| typical/select/element@panel1 | 37.3 | +2% | +1% | +11% |
| typical/select/element@paneldynamic1 | 78.6 | +2% | +1% | +2% |
| typical/select/element@survey | 119 | 0% | 0% | +3% |
| typical/select/element@text1 | 67.2 | 0% | +2% | +3% |
| typical/tabs/theme | 744 | 0% | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/undo-redo | +11% | −4%..+33% | +23% | +10% | +11% | +20% | +1% | 🔴 |
| typical/select/element@panel1 | +11% | 0%..+24% | +20% | +12% | +12% | +9% | +4% | 🔴 |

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
