# survey-creator · survey-creator-js · 16.12.2026 03:01 UTC

> not run (worker failed): vue3 huge/designer/object-selector https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49706474939/job/153119594195 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49706474939

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 110 | 0% | +4% | −2% |
| huge/designer/expand-all | 222 | +1% | +2% | −8% |
| huge/designer/object-selector | 746 | 0% | 0% | −2% |
| huge/edit/add-question | 156 | 0% | −12% | 🟢 **−16%** |
| huge/edit/property | 87.2 | +1% | 0% | −8% |
| huge/load/paint | 713 | 0% | +1% | +4% |
| huge/select/element@q3978 | 331 | −1% | +1% | 🟢 **−36%** |
| huge/tabs/designer | 257 | +2% | +1% | −2% |
| huge/tabs/json | 856 | 0% | −1% | −1% |
| huge/tabs/logic | 945 | 0% | 0% | −2% |
| huge/tabs/preview | 599 | 0% | 0% | 🟢 **−12%** |
| huge/tabs/roundtrip ᶜ | 6031 | +2% | +1% | −7% |
| huge/tabs/translation | 224 | 0% | 🟢 **−26%** | −5% |
| locales/tabs/translation | 171 | 0% | 🟢 **−33%** | 🟢 **−12%** |
| typical/edit/add-question | 90.9 | −1% | 0% | −4% |
| typical/edit/delete | 110 | +1% | −1% | −5% |
| typical/edit/property | 85 | 0% | +3% | 🟢 **−13%** |
| typical/edit/title-type | 59.9 | +1% | +1% | −11% |
| typical/load/paint | 289 | 0% | 0% | +2% |
| typical/select/element@matrixdynamic1 | 69.1 | −2% | +1% | −3% |
| typical/select/element@survey | 126 | +5% | +3% | −8% |
| typical/select/element@text1 | 114 | 0% | +2% | −4% |
| typical/tabs/theme | 649 | +1% | 0% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −26% | −27%..−24% | −27% | −25% | −26% | −25% | −25% | 🟢 |
| locales/tabs/translation | −33% | −34%..−31% | −32% | −34% | −32% | −32% | −33% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −16% | −22%..−9% | −16% | −14% | −11% | −19% | −19% | 🟢 |
| huge/select/element@q3978 | −36% | −39%..−32% | −35% | −35% | −38% | −38% | −34% | 🟢 |
| huge/tabs/preview | −12% | −13%..−11% | −12% | −13% | −12% | −12% | −12% | 🟢 |
| locales/tabs/translation | −12% | −16%..−9% | −14% | −11% | −12% | −15% | −13% | 🟢 |
| typical/edit/property | −13% | −19%..−8% | −17% | −14% | −16% | −10% | −13% | 🟢 |

## Counters (information)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (7D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
