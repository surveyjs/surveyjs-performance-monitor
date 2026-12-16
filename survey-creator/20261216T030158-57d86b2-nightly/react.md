# survey-creator · react · 16.12.2026 03:01 UTC

> not run (worker failed): vue3 huge/designer/object-selector https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49706474939/job/153119594195 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49706474939

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 136 | +1% | −1% | −1% |
| huge/designer/expand-all | 345 | 0% | 0% | −6% |
| huge/designer/object-selector | 1592 | +1% | +1% | 0% |
| huge/edit/add-question | 134 | 0% | −1% | 🟢 **−14%** |
| huge/edit/property | 96.2 | −1% | +3% | −7% |
| huge/load/paint | 736 | 0% | −1% | +4% |
| huge/select/element@q3978 | 273 | +2% | +1% | 🟢 **−37%** |
| huge/tabs/designer | 162 | +5% | −1% | −1% |
| huge/tabs/json | 972 | −1% | −1% | −1% |
| huge/tabs/logic | 1261 | 0% | 0% | 0% |
| huge/tabs/preview | 591 | +3% | −4% | 🟢 **−13%** |
| huge/tabs/roundtrip ᶜ | 9137 | 0% | −2% | −8% |
| huge/tabs/translation | 123 | −2% | 🟢 **−14%** | −8% |
| locales/tabs/translation | 201 | −1% | 🟢 **−23%** | 🟢 **−21%** |
| typical/edit/add-question | 87.6 | 0% | +2% | −4% |
| typical/edit/delete | 86.7 | +1% | 0% | −1% |
| typical/edit/property | 60.6 | −2% | −6% | −15% |
| typical/edit/title-type | 109 | +2% | −1% | −13% |
| typical/load/paint | 286 | −1% | 0% | +3% |
| typical/select/element@matrixdynamic1 | 80 | 0% | +4% | −3% |
| typical/select/element@survey | 107 | −1% | +2% | −1% |
| typical/select/element@text1 | 66.6 | −1% | −2% | +3% |
| typical/tabs/theme | 646 | 0% | −1% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −14% | −21%..−9% | −13% | −12% | −20% | −14% | −16% | 🟢 |
| locales/tabs/translation | −23% | −33%..−15% | −22% | −21% | −31% | −26% | −22% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −14% | −19%..−11% | −14% | −14% | −13% | −15% | −18% | 🟢 |
| huge/select/element@q3978 | −37% | −41%..−32% | −35% | −40% | −36% | −34% | −37% | 🟢 |
| huge/tabs/preview | −13% | −15%..−12% | −13% | −14% | −13% | −13% | −15% | 🟢 |
| locales/tabs/translation | −21% | −26%..−15% | −15% | −22% | −21% | −22% | −21% | 🟢 |
| typical/edit/property | −15% | −21%..−9% | −19% | −15% | −12% | −14% | −16% | 🔴 |
| typical/edit/title-type | −13% | −19%..−5% | −14% | −15% | −15% | −12% | −6% | 🔴 |

## Counters (information)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (7D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
