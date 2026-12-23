# survey-creator · survey-creator-js · 23.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51233646468

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 141 | +1% | +1% | −1% |
| huge/designer/expand-all | 264 | 0% | +2% | −3% |
| huge/designer/object-selector | 842 | +1% | +2% | +1% |
| huge/edit/add-question | 166 | +1% | +1% | 🟢 **−11%** |
| huge/edit/property | 77.3 | +5% | +7% | −8% |
| huge/load/paint | 987 | +1% | +2% | +5% |
| huge/select/element@q3978 | 262 | 0% | +1% | 🟢 **−28%** |
| huge/tabs/designer | 214 | +1% | −1% | +2% |
| huge/tabs/json | 1018 | −1% | 0% | 0% |
| huge/tabs/logic | 912 | 0% | −2% | −4% |
| huge/tabs/preview | 673 | 0% | 0% | −3% |
| huge/tabs/roundtrip ᶜ | 5724 | 0% | −2% | −6% |
| huge/tabs/translation | 134 | +1% | −1% | −7% |
| locales/tabs/translation | 299 | +1% | −1% | 🟢 **−13%** |
| typical/edit/add-question | 105 | 0% | +1% | 0% |
| typical/edit/delete | 117 | +1% | +3% | −3% |
| typical/edit/property | 56.5 | 0% | +1% | −7% |
| typical/edit/title-type | 98.4 | +9% | +4% | +6% |
| typical/load/paint | 366 | +3% | +3% | +3% |
| typical/select/element@matrixdynamic1 | 86.3 | +1% | +1% | −3% |
| typical/select/element@survey | 81.9 | +2% | +3% | +7% |
| typical/select/element@text1 | 88 | +4% | +2% | −3% |
| typical/tabs/theme | 442 | 0% | −1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −11% | −15%..−5% | −12% | −11% | −11% | −6% | −13% | 🟢 |
| huge/edit/property | −8% | −29%..+11% | −3% | −1% | −11% | −18% | −23% | 🔴 |
| huge/select/element@q3978 | −28% | −33%..−22% | −24% | −28% | −27% | −26% | −32% | 🟢 |
| locales/tabs/translation | −13% | −17%..−9% | −11% | −12% | −15% | −15% | −13% | 🟢 |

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
