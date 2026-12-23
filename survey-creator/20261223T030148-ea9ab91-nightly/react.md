# survey-creator · react · 23.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51233646468

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 126 | +1% | +1% | −2% |
| huge/designer/expand-all | 279 | −4% | −4% | −7% |
| huge/designer/object-selector | 1429 | 0% | 0% | +1% |
| huge/edit/add-question | 157 | −1% | +1% | 🟢 **−13%** |
| huge/edit/property | 105 | +6% | +4% | −4% |
| huge/load/paint | 650 | −1% | +1% | +2% |
| huge/select/element@q3978 | 266 | 0% | −1% | 🟢 **−28%** |
| huge/tabs/designer | 155 | +3% | +1% | +2% |
| huge/tabs/json | 1245 | 0% | 0% | 0% |
| huge/tabs/logic | 1464 | 0% | −2% | −3% |
| huge/tabs/preview | 616 | 0% | −1% | −4% |
| huge/tabs/roundtrip ᶜ | 8450 | −1% | −4% | −3% |
| huge/tabs/translation | 227 | 0% | −2% | −4% |
| locales/tabs/translation | 135 | 0% | 0% | 🟢 **−23%** |
| typical/edit/add-question | 134 | −1% | 0% | −4% |
| typical/edit/delete | 143 | 0% | +1% | −1% |
| typical/edit/property | 73.4 | +4% | 0% | +5% |
| typical/edit/title-type | 71.4 | +7% | +7% | +4% |
| typical/load/paint | 296 | +2% | +1% | +4% |
| typical/select/element@matrixdynamic1 | 109 | +2% | 0% | −2% |
| typical/select/element@survey | 114 | +4% | +1% | +7% |
| typical/select/element@text1 | 73.2 | +3% | −1% | −2% |
| typical/tabs/theme | 483 | +1% | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −13% | −17%..−10% | −14% | −16% | −12% | −12% | −14% | 🟢 |
| huge/select/element@q3978 | −28% | −33%..−23% | −31% | −29% | −26% | −26% | −29% | 🟢 |
| locales/tabs/translation | −23% | −25%..−22% | −23% | −23% | −23% | −24% | −24% | 🟢 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/edit/property (30D): expressionRuns 594 → 558 (work)
- huge/load/paint (7D): expressionRuns 48 → 52 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/add-question (30D): expressionRuns 73 → 69 (work)
- typical/edit/delete (30D): expressionRuns 66 → 62 (work)
- typical/edit/property (30D): expressionRuns 576 → 540 (work)
- typical/edit/title-type (30D): expressionRuns 256 → 240 (work)
- typical/load/paint (7D): expressionRuns 51 → 55 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/select/element@survey (7D): expressionRuns 48 → 52 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/select/element@text1 (30D): expressionRuns 64 → 60 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
