# survey-creator · react · 10.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48461204760

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 114 | +1% | +7% | −4% |
| huge/designer/expand-all | 225 | 0% | 0% | −8% |
| huge/designer/object-selector | 2338 | 0% | 0% | 0% |
| huge/edit/add-question | 101 | −3% | 🟢 **−20%** | 🟢 **−22%** |
| huge/edit/property | 143 | −1% | +2% | −5% |
| huge/load/paint | 541 | −1% | 0% | +2% |
| huge/select/element@q3978 | 314 | −2% | 🟢 **−25%** | 🟢 **−38%** |
| huge/tabs/designer | 213 | +1% | −1% | −2% |
| huge/tabs/json | 1092 | 0% | −1% | −1% |
| huge/tabs/logic | 1247 | 0% | 🟢 **−31%** | 0% |
| huge/tabs/preview | 1146 | 0% | 0% | 🟢 **−11%** |
| huge/tabs/roundtrip ᶜ | 5624 | 0% | −24% | −6% |
| huge/tabs/translation | 205 | −1% | −1% | +11% |
| locales/tabs/translation | 231 | 0% | 0% | 🔴 **+22%** |
| typical/edit/add-question | 109 | 0% | −6% | −5% |
| typical/edit/delete | 89.6 | 0% | −1% | −3% |
| typical/edit/property | 54 | 0% | +2% | −9% |
| typical/edit/title-type | 107 | 0% | −2% | −8% |
| typical/load/paint | 485 | 0% | +2% | +1% |
| typical/select/element@matrixdynamic1 | 79.1 | 0% | 0% | −1% |
| typical/select/element@survey | 73.6 | −1% | +1% | +1% |
| typical/select/element@text1 | 70.7 | +1% | +1% | +2% |
| typical/tabs/theme | 541 | −1% | +1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −20% | −22%..−14% | −17% | −16% | −18% | −19% | −20% | 🟢 |
| huge/select/element@q3978 | −25% | −29%..−20% | −24% | −22% | −28% | −25% | −25% | 🟢 |
| huge/tabs/logic | −31% | −32%..−29% | −31% | −32% | −31% | −30% | −32% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −22% | −31%..−10% | −23% | −27% | −18% | −23% | −13% | 🟢 |
| huge/select/element@q3978 | −38% | −41%..−35% | −39% | −39% | −37% | −36% | −39% | 🟢 |
| huge/tabs/preview | −11% | −15%..−3% | −11% | −4% | −10% | −10% | −11% | 🟢 |
| locales/tabs/translation | +22% | +19%..+25% | +21% | +20% | +22% | +22% | +24% | 🟢 |
| typical/edit/title-type | −8% | −18%..−2% | −9% | −6% | −14% | −7% | −14% | 🔴 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
