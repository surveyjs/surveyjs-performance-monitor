# survey-creator · react · 04.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47256137820

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 87.6 | +3% | +1% | 🟢 **−45%** |
| huge/designer/expand-all | 204 | +4% | +1% | 🟢 **−32%** |
| huge/designer/object-selector | 1615 | +1% | −1% | 🟢 **−10%** |
| huge/edit/add-question | 151 | 🟢 **−15%** | 🟢 **−15%** | 🟢 **−55%** |
| huge/edit/property | 85.4 | +1% | +2% | 🟢 **−14%** |
| huge/load/paint | 849 | 0% | +1% | +1% |
| huge/select/element@q3978 | 288 | 🟢 **−26%** | 🟢 **−26%** | 🟢 **−39%** |
| huge/tabs/designer | 154 | +3% | +2% | −6% |
| huge/tabs/json | 887 | −2% | −4% | −2% |
| huge/tabs/logic | 1663 | 🟢 **−30%** | 🟢 **−30%** | 🟢 **−11%** |
| huge/tabs/preview | 1145 | +1% | +2% | 🟢 **−9%** |
| huge/tabs/roundtrip ᶜ | 5201 | −20% | −19% | −14% |
| huge/tabs/translation | 162 | 0% | −3% | 🔴 **+15%** |
| locales/tabs/translation | 233 | −2% | 0% | 🟢 **−9%** |
| typical/edit/add-question | 103 | −5% | −5% | 🟢 **−32%** |
| typical/edit/delete | 86.1 | 0% | −1% | 🟢 **−20%** |
| typical/edit/property | 54.5 | +3% | +4% | 🟢 **−16%** |
| typical/edit/title-type | 73 | −1% | +8% | −23% |
| typical/load/paint | 337 | 0% | 0% | −1% |
| typical/select/element@matrixdynamic1 | 68.9 | −1% | +1% | −11% |
| typical/select/element@survey | 72.7 | 0% | 0% | 🟢 **−22%** |
| typical/select/element@text1 | 67 | +2% | 0% | −12% |
| typical/tabs/theme | 653 | 0% | +1% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −15% | −19%..−10% | −16% | −15% | −16% | −11% | −16% | 🟢 |
| huge/select/element@q3978 | −26% | −31%..−20% | −27% | −29% | −22% | −25% | −26% | 🟢 |
| huge/tabs/logic | −30% | −32%..−30% | −31% | −31% | −31% | −30% | −30% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −15% | −19%..−12% | −17% | −15% | −15% | −17% | −13% | 🟢 |
| huge/select/element@q3978 | −26% | −29%..−22% | −26% | −24% | −26% | −24% | −28% | 🟢 |
| huge/tabs/logic | −30% | −31%..−28% | −29% | −29% | −29% | −31% | −30% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −45% | −49%..−40% | −43% | −43% | −43% | −48% | −46% | 🟢 |
| huge/designer/expand-all | −32% | −37%..−25% | −32% | −34% | −31% | −26% | −30% | 🟢 |
| huge/designer/object-selector | −10% | −12%..−8% | −10% | −12% | −10% | −8% | −10% | 🟢 |
| huge/edit/add-question | −55% | −57%..−51% | −55% | −56% | −53% | −54% | −53% | 🟢 |
| huge/edit/property | −14% | −17%..−9% | −12% | −10% | −15% | −15% | −12% | 🟢 |
| huge/select/element@q3978 | −39% | −43%..−34% | −40% | −41% | −35% | −39% | −39% | 🟢 |
| huge/tabs/logic | −11% | −14%..−9% | −12% | −14% | −11% | −12% | −10% | 🟢 |
| huge/tabs/preview | −9% | −13%..−6% | −9% | −9% | −9% | −9% | −12% | 🟢 |
| huge/tabs/translation | +15% | +11%..+21% | +18% | +16% | +17% | +15% | +12% | 🟢 |
| locales/tabs/translation | −9% | −15%..−3% | −10% | −8% | −10% | −13% | −5% | 🟢 |
| typical/edit/add-question | −32% | −35%..−29% | −34% | −31% | −31% | −32% | −33% | 🟢 |
| typical/edit/delete | −20% | −24%..−18% | −22% | −21% | −20% | −23% | −19% | 🟢 |
| typical/edit/property | −16% | −19%..−14% | −15% | −15% | −17% | −18% | −16% | 🟢 |
| typical/edit/title-type | −23% | −39%..−1% | −13% | −32% | −24% | −27% | −12% | 🔴 |
| typical/select/element@survey | −22% | −24%..−19% | −22% | −23% | −21% | −20% | −21% | 🟢 |
| typical/select/element@text1 | −12% | −15%..−9% | −13% | −14% | −12% | −13% | −10% | 🔴 |

## Counters (information)
- typical/tabs/theme (7D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
