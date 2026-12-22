# survey-creator · survey-creator-js · 22.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50959265997

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 79.3 | +1% | 0% | −2% |
| huge/designer/expand-all | 266 | 0% | +1% | −8% |
| huge/designer/object-selector | 769 | 0% | −1% | +2% |
| huge/edit/add-question | 95.2 | −2% | +5% | −12% |
| huge/edit/property | 99.5 | +3% | −2% | −1% |
| huge/load/paint | 540 | +1% | −1% | +3% |
| huge/select/element@q3978 | 268 | −1% | +1% | 🟢 **−26%** |
| huge/tabs/designer | 217 | −1% | 0% | 0% |
| huge/tabs/json | 1476 | 0% | −1% | 0% |
| huge/tabs/logic | 936 | +1% | −3% | −4% |
| huge/tabs/preview | 687 | −1% | +1% | −4% |
| huge/tabs/roundtrip ᶜ | 7393 | −2% | −3% | −2% |
| huge/tabs/translation | 131 | 0% | 0% | −7% |
| locales/tabs/translation | 309 | +2% | +2% | 🟢 **−11%** |
| typical/edit/add-question | 111 | 0% | +1% | 0% |
| typical/edit/delete | 95.2 | −3% | 0% | 0% |
| typical/edit/property | 57.7 | +1% | +2% | −8% |
| typical/edit/title-type | 57.4 | 0% | +1% | −5% |
| typical/load/paint | 294 | 0% | +1% | +2% |
| typical/select/element@matrixdynamic1 | 114 | −2% | 0% | −4% |
| typical/select/element@survey | 123 | 0% | +3% | +4% |
| typical/select/element@text1 | 74 | −1% | 0% | −2% |
| typical/tabs/theme | 402 | +1% | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −12% | −27%..+1% | −18% | −13% | −4% | −13% | −23% | 🔴 |
| huge/select/element@q3978 | −26% | −29%..−23% | −27% | −24% | −25% | −27% | −27% | 🟢 |
| locales/tabs/translation | −11% | −14%..−9% | −11% | −13% | −12% | −10% | −12% | 🟢 |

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
