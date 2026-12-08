# survey-creator · react · 08.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47975550158

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 107 | +1% | +3% | −5% |
| huge/designer/expand-all | 273 | +1% | +3% | −8% |
| huge/designer/object-selector | 1994 | 0% | 0% | −1% |
| huge/edit/add-question | 88.8 | −1% | 🟢 **−23%** | 🟢 **−24%** |
| huge/edit/property | 127 | +1% | −3% | −3% |
| huge/load/paint | 641 | −1% | +1% | +2% |
| huge/select/element@q3978 | 259 | 0% | 🟢 **−30%** | 🟢 **−37%** |
| huge/tabs/designer | 161 | 0% | 0% | −3% |
| huge/tabs/json | 878 | +2% | −1% | −1% |
| huge/tabs/logic | 1508 | −1% | 🟢 **−35%** | −3% |
| huge/tabs/preview | 608 | 0% | 0% | 🟢 **−11%** |
| huge/tabs/roundtrip ᶜ | 8931 | +1% | −20% | −6% |
| huge/tabs/translation | 171 | +1% | +2% | 🔴 **+22%** |
| locales/tabs/translation | 225 | +1% | +1% | 🔴 **+20%** |
| typical/edit/add-question | 87.5 | −1% | −7% | −7% |
| typical/edit/delete | 86.5 | +1% | +2% | −9% |
| typical/edit/property | 53.8 | 0% | +2% | −12% |
| typical/edit/title-type | 64.6 | 0% | 0% | −5% |
| typical/load/paint | 346 | 0% | 0% | +1% |
| typical/select/element@matrixdynamic1 | 69.3 | 0% | +1% | −2% |
| typical/select/element@survey | 72.3 | 0% | +1% | −2% |
| typical/select/element@text1 | 66.1 | −2% | +1% | 0% |
| typical/tabs/theme | 361 | 0% | 0% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −23% | −27%..−21% | −24% | −25% | −26% | −22% | −23% | 🟢 |
| huge/select/element@q3978 | −30% | −31%..−25% | −30% | −29% | −28% | −26% | −27% | 🟢 |
| huge/tabs/logic | −35% | −36%..−35% | −35% | −35% | −35% | −35% | −35% | 🟢 |
| typical/edit/add-question | −7% | −17%..−1% | −5% | −9% | −16% | −9% | −10% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −24% | −27%..−22% | −25% | −23% | −26% | −24% | −25% | 🟢 |
| huge/select/element@q3978 | −37% | −41%..−34% | −37% | −38% | −39% | −36% | −40% | 🟢 |
| huge/tabs/preview | −11% | −13%..−10% | −12% | −11% | −10% | −12% | −11% | 🟢 |
| huge/tabs/translation | +22% | +19%..+25% | +21% | +22% | +23% | +20% | +24% | 🟢 |
| locales/tabs/translation | +20% | +14%..+23% | +20% | +19% | +20% | +15% | +19% | 🟢 |

## Counters (information)
- typical/tabs/theme (7D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
