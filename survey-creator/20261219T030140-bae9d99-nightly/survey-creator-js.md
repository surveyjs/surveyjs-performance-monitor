# survey-creator · survey-creator-js · 19.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50435078368

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 136 | 0% | +2% | −1% |
| huge/designer/expand-all | 238 | 0% | 0% | 🟢 **−10%** |
| huge/designer/object-selector | 767 | +1% | +2% | 0% |
| huge/edit/add-question | 155 | −1% | +1% | 🟢 **−18%** |
| huge/edit/property | 119 | +1% | 0% | −13% |
| huge/load/paint | 737 | +1% | +1% | +3% |
| huge/select/element@q3978 | 283 | −2% | −2% | 🟢 **−24%** |
| huge/tabs/designer | 168 | 0% | −1% | −2% |
| huge/tabs/json | 1418 | 0% | +1% | +1% |
| huge/tabs/logic | 1502 | −2% | −2% | −5% |
| huge/tabs/preview | 954 | 0% | 0% | −2% |
| huge/tabs/roundtrip ᶜ | 8445 | +2% | +3% | −7% |
| huge/tabs/translation | 130 | 0% | 🟢 **−25%** | −4% |
| locales/tabs/translation | 160 | 0% | 🟢 **−33%** | 🟢 **−13%** |
| typical/edit/add-question | 79.3 | +1% | +2% | −6% |
| typical/edit/delete | 97 | −2% | −1% | +1% |
| typical/edit/property | 53.9 | +1% | +1% | −16% |
| typical/edit/title-type | 48.5 | 0% | +3% | −6% |
| typical/load/paint | 291 | 0% | 0% | −3% |
| typical/select/element@matrixdynamic1 | 114 | +2% | +1% | −6% |
| typical/select/element@survey | 95.5 | +1% | +2% | +1% |
| typical/select/element@text1 | 73.1 | −2% | 0% | −3% |
| typical/tabs/theme | 503 | 0% | 0% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −25% | −29%..−22% | −23% | −27% | −27% | −25% | −24% | 🟢 |
| locales/tabs/translation | −33% | −35%..−30% | −32% | −31% | −34% | −34% | −32% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/expand-all | −10% | −15%..−3% | −11% | −5% | −10% | −8% | −11% | 🟢 |
| huge/edit/add-question | −18% | −22%..−12% | −19% | −13% | −18% | −18% | −19% | 🟢 |
| huge/edit/property | −13% | −24%..+2% | −16% | −15% | −12% | −16% | 0% | 🔴 |
| huge/select/element@q3978 | −24% | −31%..−20% | −25% | −27% | −29% | −22% | −25% | 🟢 |
| locales/tabs/translation | −13% | −15%..−12% | −13% | −14% | −15% | −13% | −14% | 🟢 |
| typical/edit/property | −16% | −20%..−10% | −18% | −16% | −11% | −16% | −14% | 🔴 |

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
