# survey-creator · survey-creator-js · 14.12.2026 03:02 UTC

> not run (worker failed): react typical/edit/title-type https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49202505944/job/151365643339 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49202505944

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 86.8 | = today | +1% | −5% |
| huge/designer/expand-all | 267 | = today | −1% | −6% |
| huge/designer/object-selector | 1274 | = today | −1% | −2% |
| huge/edit/add-question | 121 | = today | 0% | 🟢 **−22%** |
| huge/edit/property | 156 | = today | +3% | −4% |
| huge/load/paint | 557 | = today | −1% | +4% |
| huge/select/element@q3978 | 279 | = today | −2% | 🟢 **−37%** |
| huge/tabs/designer | 165 | = today | +3% | −1% |
| huge/tabs/json | 1125 | = today | +1% | 0% |
| huge/tabs/logic | 963 | = today | +1% | −1% |
| huge/tabs/preview | 591 | = today | 0% | 🟢 **−13%** |
| huge/tabs/roundtrip ᶜ | 5910 | = today | 0% | −3% |
| huge/tabs/translation | 186 | = today | +3% | 🔴 **+27%** |
| locales/tabs/translation | 279 | = today | 0% | 🔴 **+32%** |
| typical/edit/add-question | 94 | = today | +1% | −6% |
| typical/edit/delete | 95.3 | = today | +2% | −4% |
| typical/edit/property | 57.9 | = today | +1% | −12% |
| typical/edit/title-type | 60.6 | = today | 0% | −8% |
| typical/load/paint | 303 | = today | +3% | −1% |
| typical/select/element@matrixdynamic1 | 78.7 | = today | +1% | −4% |
| typical/select/element@survey | 90.8 | = today | −1% | −3% |
| typical/select/element@text1 | 114 | = today | +1% | −5% |
| typical/tabs/theme | 407 | = today | 0% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −22% | −25%..−20% | −23% | −22% | −21% | −22% | −24% | 🟢 |
| huge/select/element@q3978 | −37% | −38%..−35% | −36% | −38% | −37% | −37% | −37% | 🟢 |
| huge/tabs/preview | −13% | −14%..−10% | −12% | −11% | −12% | −14% | −13% | 🟢 |
| huge/tabs/translation | +27% | +24%..+30% | +26% | +25% | +29% | +28% | +28% | 🟢 |
| locales/tabs/translation | +32% | +16%..+46% | +25% | +31% | +42% | +24% | +33% | 🟢 |
| typical/edit/property | −12% | −19%..−7% | −16% | −15% | −12% | −8% | −14% | 🔴 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
