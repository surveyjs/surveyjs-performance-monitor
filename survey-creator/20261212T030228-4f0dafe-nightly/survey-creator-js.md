# survey-creator · survey-creator-js · 12.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48922741199

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 82.9 | +3% | 0% | −5% |
| huge/designer/expand-all | 225 | 0% | −1% | −8% |
| huge/designer/object-selector | 726 | −1% | −1% | −3% |
| huge/edit/add-question | 108 | +2% | +1% | 🟢 **−21%** |
| huge/edit/property | 85 | 0% | 0% | −10% |
| huge/load/paint | 553 | 0% | −1% | +4% |
| huge/select/element@q3978 | 293 | +4% | 0% | 🟢 **−38%** |
| huge/tabs/designer | 201 | 0% | 0% | −3% |
| huge/tabs/json | 835 | 0% | 0% | 0% |
| huge/tabs/logic | 1016 | +1% | +2% | −1% |
| huge/tabs/preview | 1186 | 0% | 0% | 🟢 **−12%** |
| huge/tabs/roundtrip ᶜ | 5863 | 0% | 0% | −3% |
| huge/tabs/translation | 306 | +1% | +2% | 🔴 **+28%** |
| locales/tabs/translation | 423 | 0% | 0% | 🔴 **+30%** |
| typical/edit/add-question | 139 | +1% | 0% | −6% |
| typical/edit/delete | 143 | +1% | +2% | −4% |
| typical/edit/property | 56.8 | +1% | −1% | −11% |
| typical/edit/title-type | 57.7 | 0% | 0% | −14% |
| typical/load/paint | 513 | −1% | +1% | −1% |
| typical/select/element@matrixdynamic1 | 77.2 | +2% | +1% | −2% |
| typical/select/element@survey | 79.7 | 0% | +2% | +3% |
| typical/select/element@text1 | 74.9 | 0% | −1% | −1% |
| typical/tabs/theme | 412 | +1% | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −21% | −24%..−19% | −20% | −23% | −22% | −22% | −21% | 🟢 |
| huge/edit/property | −10% | −15%..−5% | −11% | −8% | −11% | −13% | −7% | 🔴 |
| huge/select/element@q3978 | −38% | −41%..−36% | −40% | −37% | −40% | −39% | −38% | 🟢 |
| huge/tabs/preview | −12% | −13%..−10% | −11% | −12% | −12% | −13% | −11% | 🟢 |
| huge/tabs/translation | +28% | +26%..+31% | +30% | +29% | +28% | +26% | +29% | 🟢 |
| locales/tabs/translation | +30% | +27%..+32% | +30% | +30% | +28% | +30% | +30% | 🟢 |
| typical/edit/title-type | −14% | −20%..−6% | −17% | −16% | −10% | −14% | −10% | 🔴 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
