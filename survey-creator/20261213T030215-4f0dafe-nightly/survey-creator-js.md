# survey-creator · survey-creator-js · 13.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49059409288

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 137 | = today | 0% | −1% |
| huge/designer/expand-all | 232 | = today | 0% | −7% |
| huge/designer/object-selector | 771 | = today | +1% | −1% |
| huge/edit/add-question | 108 | = today | 0% | 🟢 **−21%** |
| huge/edit/property | 93 | = today | −1% | −9% |
| huge/load/paint | 789 | = today | +1% | +3% |
| huge/select/element@q3978 | 322 | = today | +3% | 🟢 **−37%** |
| huge/tabs/designer | 248 | = today | 0% | −3% |
| huge/tabs/json | 848 | = today | 0% | −1% |
| huge/tabs/logic | 940 | = today | 0% | −1% |
| huge/tabs/preview | 829 | = today | +1% | 🟢 **−10%** |
| huge/tabs/roundtrip ᶜ | 9586 | = today | +1% | −7% |
| huge/tabs/translation | 183 | = today | +3% | 🔴 **+31%** |
| locales/tabs/translation | 287 | = today | +1% | 🔴 **+34%** |
| typical/edit/add-question | 91.4 | = today | 0% | −4% |
| typical/edit/delete | 127 | = today | +3% | −6% |
| typical/edit/property | 80.1 | = today | −5% | −10% |
| typical/edit/title-type | 84.9 | = today | −1% | −15% |
| typical/load/paint | 289 | = today | +2% | +1% |
| typical/select/element@matrixdynamic1 | 85.1 | = today | 0% | −6% |
| typical/select/element@survey | 123 | = today | +1% | −2% |
| typical/select/element@text1 | 124 | = today | 0% | −2% |
| typical/tabs/theme | 423 | = today | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −21% | −28%..−12% | −23% | −14% | −22% | −22% | −19% | 🟢 |
| huge/edit/property | −9% | −15%..−5% | −10% | −11% | −12% | −6% | −9% | 🔴 |
| huge/select/element@q3978 | −37% | −39%..−35% | −37% | −36% | −38% | −37% | −37% | 🟢 |
| huge/tabs/preview | −10% | −14%..−7% | −9% | −11% | −13% | −11% | −9% | 🟢 |
| huge/tabs/translation | +31% | +24%..+39% | +32% | +31% | +37% | +28% | +29% | 🟢 |
| locales/tabs/translation | +34% | +27%..+44% | +40% | +32% | +30% | +35% | +38% | 🟢 |
| typical/edit/property | −10% | −16%..−6% | −11% | −15% | −10% | −8% | −12% | 🔴 |
| typical/edit/title-type | −15% | −29%..−2% | −23% | −20% | −7% | −13% | −21% | 🔴 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
