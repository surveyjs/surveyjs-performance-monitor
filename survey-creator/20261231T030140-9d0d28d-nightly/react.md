# survey-creator · react · 31.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52890648173

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 106 | +1% | +2% | +6% |
| huge/designer/expand-all | 317 | 0% | +2% | +5% |
| huge/designer/object-selector | 2472 | +1% | +5% | +5% |
| huge/edit/add-question | 108 | +1% | +2% | 🟢 **−16%** |
| huge/edit/property | 138 | +2% | 0% | +5% |
| huge/load/paint | 1125 | −1% | +6% | +8% |
| huge/select/element@q3978 | 285 | −2% | +1% | 🟢 **−26%** |
| huge/tabs/designer | 199 | +1% | −1% | +1% |
| huge/tabs/json | 864 | 0% | −1% | 0% |
| huge/tabs/logic | 903 | 0% | +3% | 🟢 **−39%** |
| huge/tabs/preview | 603 | −1% | +1% | +2% |
| huge/tabs/roundtrip ᶜ | 8938 | 0% | +2% | −19% |
| huge/tabs/translation | 136 | −1% | +2% | 🟢 **−20%** |
| locales/tabs/translation | 274 | +7% | 0% | 🟢 **−27%** |
| typical/edit/add-question | 92 | +2% | −3% | −7% |
| typical/edit/delete | 137 | +1% | +3% | +5% |
| typical/edit/property | 73.1 | +1% | −5% | +10% |
| typical/edit/title-type | 84.6 | +2% | +3% | +7% |
| typical/load/paint | 351 | −1% | −1% | +2% |
| typical/select/element@matrixdynamic1 | 81.4 | +3% | +3% | +5% |
| typical/select/element@survey | 86.7 | +3% | +2% | +5% |
| typical/select/element@text1 | 74 | +2% | −2% | −2% |
| typical/tabs/theme | 492 | +1% | +2% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −16% | −20%..−13% | −15% | −18% | −18% | −16% | −16% | 🟢 |
| huge/select/element@q3978 | −26% | −29%..−19% | −24% | −26% | −22% | −21% | −27% | 🟢 |
| huge/tabs/logic | −39% | −40%..−37% | −38% | −38% | −39% | −38% | −38% | 🟢 |
| huge/tabs/translation | −20% | −25%..−16% | −24% | −21% | −21% | −18% | −20% | 🟢 |
| locales/tabs/translation | −27% | −33%..−23% | −26% | −32% | −28% | −26% | −27% | 🟢 |

## Counters (information)
- huge/edit/add-question (7D): surveysCreated 2 → 1 (work)
- huge/edit/add-question (30D): surveysCreated 2 → 1 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/add-question (7D): surveysCreated 2 → 1 (work)
- typical/edit/add-question (30D): surveysCreated 2 → 1 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
