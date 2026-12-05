# survey-creator · react · 05.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47470902750

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 134 | +1% | +7% | 🟢 **−39%** |
| huge/designer/expand-all | 202 | −1% | +2% | 🟢 **−32%** |
| huge/designer/object-selector | 1568 | +1% | −1% | 🟢 **−11%** |
| huge/edit/add-question | 110 | +1% | 🟢 **−18%** | 🟢 **−55%** |
| huge/edit/property | 108 | −5% | +12% | −14% |
| huge/load/paint | 541 | 0% | +2% | +2% |
| huge/select/element@q3978 | 317 | 0% | 🟢 **−23%** | 🟢 **−41%** |
| huge/tabs/designer | 145 | −1% | 0% | −3% |
| huge/tabs/json | 828 | 0% | 0% | −1% |
| huge/tabs/logic | 889 | +1% | 🟢 **−39%** | 🟢 **−11%** |
| huge/tabs/preview | 611 | 0% | +2% | 🟢 **−10%** |
| huge/tabs/roundtrip ᶜ | 5207 | +1% | −19% | −12% |
| huge/tabs/translation | 179 | −1% | +2% | +16% |
| locales/tabs/translation | 290 | +1% | +1% | +5% |
| typical/edit/add-question | 104 | +2% | −7% | 🟢 **−33%** |
| typical/edit/delete | 108 | 0% | 0% | 🟢 **−24%** |
| typical/edit/property | 54 | −1% | −1% | −16% |
| typical/edit/title-type | 84.5 | −3% | −6% | −24% |
| typical/load/paint | 453 | 0% | +1% | −1% |
| typical/select/element@matrixdynamic1 | 75.9 | +1% | −1% | 🟢 **−13%** |
| typical/select/element@survey | 93.3 | −1% | +3% | 🟢 **−21%** |
| typical/select/element@text1 | 67.4 | 0% | 0% | −11% |
| typical/tabs/theme | 423 | 0% | 0% | −3% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −18% | −25%..−12% | −13% | −20% | −19% | −20% | −20% | 🟢 |
| huge/edit/property | +12% | −4%..+35% | +31% | +14% | +9% | +8% | +10% | 🔴 |
| huge/select/element@q3978 | −23% | −26%..−20% | −24% | −25% | −23% | −23% | −21% | 🟢 |
| huge/tabs/logic | −39% | −40%..−37% | −38% | −38% | −39% | −38% | −39% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −39% | −42%..−35% | −40% | −37% | −40% | −37% | −41% | 🟢 |
| huge/designer/expand-all | −32% | −34%..−30% | −33% | −32% | −31% | −32% | −31% | 🟢 |
| huge/designer/object-selector | −11% | −13%..−9% | −10% | −12% | −10% | −10% | −12% | 🟢 |
| huge/edit/add-question | −55% | −57%..−53% | −55% | −53% | −55% | −55% | −55% | 🟢 |
| huge/edit/property | −14% | −18%..−6% | −8% | −13% | −12% | −14% | −16% | 🔴 |
| huge/select/element@q3978 | −41% | −43%..−39% | −42% | −41% | −40% | −40% | −41% | 🟢 |
| huge/tabs/logic | −11% | −13%..−10% | −12% | −11% | −11% | −10% | −11% | 🟢 |
| huge/tabs/preview | −10% | −12%..−7% | −11% | −11% | −8% | −10% | −9% | 🟢 |
| huge/tabs/translation | +16% | −2%..+31% | 0% | +21% | +14% | +16% | +17% | 🔴 |
| typical/edit/add-question | −33% | −36%..−27% | −31% | −31% | −29% | −31% | −35% | 🟢 |
| typical/edit/delete | −24% | −30%..−18% | −23% | −26% | −27% | −19% | −26% | 🟢 |
| typical/edit/property | −16% | −23%..−9% | −15% | −12% | −21% | −17% | −14% | 🔴 |
| typical/edit/title-type | −24% | −38%..0% | −20% | −33% | −26% | −20% | −8% | 🔴 |
| typical/select/element@matrixdynamic1 | −13% | −16%..−11% | −14% | −12% | −12% | −14% | −14% | 🟢 |
| typical/select/element@survey | −21% | −27%..−12% | −21% | −23% | −23% | −14% | −20% | 🟢 |
| typical/select/element@text1 | −11% | −13%..−8% | −10% | −11% | −9% | −11% | −12% | 🔴 |

## Counters (information)
- typical/tabs/theme (7D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
