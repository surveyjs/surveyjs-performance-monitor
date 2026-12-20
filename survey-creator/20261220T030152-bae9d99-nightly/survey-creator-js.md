# survey-creator · survey-creator-js · 20.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50573367520

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 138 | +1% | +1% | −2% |
| huge/designer/expand-all | 205 | +1% | +3% | −6% |
| huge/designer/object-selector | 787 | +1% | 0% | 0% |
| huge/edit/add-question | 108 | 0% | +1% | 🟢 **−19%** |
| huge/edit/property | 142 | +3% | −2% | −4% |
| huge/load/paint | 589 | +3% | +2% | +2% |
| huge/select/element@q3978 | 325 | +1% | −2% | 🟢 **−24%** |
| huge/tabs/designer | 167 | +3% | −2% | −1% |
| huge/tabs/json | 827 | 0% | 0% | 0% |
| huge/tabs/logic | 882 | +1% | −3% | −5% |
| huge/tabs/preview | 591 | −1% | +2% | −3% |
| huge/tabs/roundtrip ᶜ | 9168 | +3% | +5% | −8% |
| huge/tabs/translation | 172 | 0% | 🟢 **−26%** | −5% |
| locales/tabs/translation | 158 | −1% | 🟢 **−33%** | 🟢 **−12%** |
| typical/edit/add-question | 135 | −1% | +2% | −3% |
| typical/edit/delete | 99.1 | +1% | −1% | −4% |
| typical/edit/property | 68.8 | +3% | −14% | −12% |
| typical/edit/title-type | 53.6 | 0% | +2% | −4% |
| typical/load/paint | 387 | −1% | +2% | +1% |
| typical/select/element@matrixdynamic1 | 116 | +2% | 0% | −6% |
| typical/select/element@survey | 79.2 | +1% | +3% | +7% |
| typical/select/element@text1 | 70 | −1% | −4% | −3% |
| typical/tabs/theme | 668 | 0% | +1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −26% | −27%..−26% | −27% | −26% | −27% | −26% | −26% | 🟢 |
| locales/tabs/translation | −33% | −35%..−31% | −32% | −32% | −33% | −34% | −32% | 🟢 |
| typical/edit/property | −14% | −32%..+16% | −4% | −7% | −28% | −13% | −1% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −19% | −21%..−16% | −18% | −20% | −17% | −20% | −18% | 🟢 |
| huge/select/element@q3978 | −24% | −26%..−22% | −24% | −24% | −23% | −25% | −23% | 🟢 |
| locales/tabs/translation | −12% | −16%..−9% | −14% | −11% | −14% | −11% | −11% | 🟢 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/edit/property (30D): expressionRuns 594 → 558 (work)
- huge/load/paint (7D): expressionRuns 48 → 52 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (7D): surveysCreated 3 → 2 (work)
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
