# survey-creator · survey-creator-js · 24.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51496618265

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 105 | +2% | +1% | +2% |
| huge/designer/expand-all | 273 | 0% | +1% | −7% |
| huge/designer/object-selector | 778 | 0% | +1% | +2% |
| huge/edit/add-question | 87.9 | +2% | 0% | 🟢 **−20%** |
| huge/edit/property | 139 | −4% | −4% | −5% |
| huge/load/paint | 909 | +1% | +1% | +2% |
| huge/select/element@q3978 | 322 | 0% | +2% | 🟢 **−25%** |
| huge/tabs/designer | 259 | +4% | −2% | +1% |
| huge/tabs/json | 1438 | 0% | 0% | 0% |
| huge/tabs/logic | 1283 | 0% | −2% | −3% |
| huge/tabs/preview | 596 | 0% | 0% | −2% |
| huge/tabs/roundtrip ᶜ | 5780 | −1% | −1% | −3% |
| huge/tabs/translation | 239 | +1% | −1% | −3% |
| locales/tabs/translation | 298 | −1% | −2% | 🟢 **−13%** |
| typical/edit/add-question | 94.6 | +2% | −2% | −1% |
| typical/edit/delete | 158 | 0% | −1% | −2% |
| typical/edit/property | 63.7 | +2% | 0% | −7% |
| typical/edit/title-type | 88.8 | −5% | +10% | +1% |
| typical/load/paint | 498 | 0% | +1% | +3% |
| typical/select/element@matrixdynamic1 | 90.5 | 0% | −1% | −2% |
| typical/select/element@survey | 81.3 | −3% | 0% | +6% |
| typical/select/element@text1 | 85.4 | 0% | +3% | −2% |
| typical/tabs/theme | 371 | −1% | −1% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −20% | −22%..−16% | −18% | −19% | −18% | −20% | −21% | 🟢 |
| huge/select/element@q3978 | −25% | −27%..−22% | −25% | −24% | −23% | −25% | −27% | 🟢 |
| locales/tabs/translation | −13% | −14%..−12% | −14% | −13% | −13% | −14% | −14% | 🟢 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/edit/property (30D): expressionRuns 594 → 558 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/add-question (30D): expressionRuns 73 → 69 (work)
- typical/edit/delete (30D): expressionRuns 66 → 62 (work)
- typical/edit/property (30D): expressionRuns 576 → 540 (work)
- typical/edit/title-type (30D): expressionRuns 256 → 240 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/select/element@text1 (30D): expressionRuns 64 → 60 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
