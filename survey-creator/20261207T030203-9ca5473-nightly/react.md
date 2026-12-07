# survey-creator · react · 07.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47739523623

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 92.4 | = today | +2% | 0% |
| huge/designer/expand-all | 282 | = today | +2% | −7% |
| huge/designer/object-selector | 1616 | = today | 0% | 0% |
| huge/edit/add-question | 109 | = today | 🟢 **−20%** | 🟢 **−22%** |
| huge/edit/property | 81.5 | = today | 0% | −5% |
| huge/load/paint | 624 | = today | +2% | +1% |
| huge/select/element@q3978 | 259 | = today | 🟢 **−26%** | 🟢 **−39%** |
| huge/tabs/designer | 153 | = today | −3% | −1% |
| huge/tabs/json | 886 | = today | 0% | −2% |
| huge/tabs/logic | 922 | = today | 🟢 **−38%** | −2% |
| huge/tabs/preview | 620 | = today | +1% | −10% |
| huge/tabs/roundtrip ᶜ | 5446 | = today | −24% | −7% |
| huge/tabs/translation | 247 | = today | 0% | +9% |
| locales/tabs/translation | 334 | = today | −2% | +3% |
| typical/edit/add-question | 90.5 | = today | −9% | −7% |
| typical/edit/delete | 85.3 | = today | 0% | −5% |
| typical/edit/property | 63.5 | = today | +3% | −11% |
| typical/edit/title-type | 107 | = today | −8% | −6% |
| typical/load/paint | 302 | = today | +1% | +1% |
| typical/select/element@matrixdynamic1 | 101 | = today | 0% | −5% |
| typical/select/element@survey | 111 | = today | +2% | −3% |
| typical/select/element@text1 | 99.9 | = today | +2% | −2% |
| typical/tabs/theme | 549 | = today | +1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −20% | −26%..−14% | −16% | −18% | −23% | −21% | −22% | 🟢 |
| huge/select/element@q3978 | −26% | −34%..−20% | −26% | −29% | −30% | −29% | −22% | 🟢 |
| huge/tabs/logic | −38% | −40%..−35% | −38% | −36% | −39% | −37% | −37% | 🟢 |
| typical/edit/add-question | −9% | −17%..−3% | −11% | −12% | −6% | −8% | −15% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −22% | −26%..−16% | −22% | −24% | −21% | −17% | −23% | 🟢 |
| huge/select/element@q3978 | −39% | −43%..−33% | −39% | −38% | −40% | −40% | −35% | 🟢 |
| huge/tabs/preview | −10% | −22%..+1% | −11% | −11% | −9% | −4% | −19% | 🔴 |

## Counters (information)
- typical/tabs/theme (7D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
