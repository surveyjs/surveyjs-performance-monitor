# survey-creator · react · 06.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47601164236

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 92.8 | = today | +5% | −2% |
| huge/designer/expand-all | 216 | = today | +2% | 🟢 **−9%** |
| huge/designer/object-selector | 1613 | = today | 0% | 0% |
| huge/edit/add-question | 92.7 | = today | 🟢 **−27%** | 🟢 **−26%** |
| huge/edit/property | 110 | = today | +3% | −12% |
| huge/load/paint | 554 | = today | +2% | +2% |
| huge/select/element@q3978 | 317 | = today | 🟢 **−25%** | 🟢 **−37%** |
| huge/tabs/designer | 239 | = today | +1% | −1% |
| huge/tabs/json | 1501 | = today | 0% | −1% |
| huge/tabs/logic | 1432 | = today | 🟢 **−35%** | −2% |
| huge/tabs/preview | 869 | = today | 0% | 🟢 **−10%** |
| huge/tabs/roundtrip ᶜ | 5271 | = today | −19% | −6% |
| huge/tabs/translation | 165 | = today | +2% | 🔴 **+24%** |
| locales/tabs/translation | 404 | = today | 0% | 🔴 **+19%** |
| typical/edit/add-question | 89.9 | = today | −7% | −2% |
| typical/edit/delete | 133 | = today | +1% | −3% |
| typical/edit/property | 92.5 | = today | +1% | −10% |
| typical/edit/title-type | 65.4 | = today | +1% | −11% |
| typical/load/paint | 353 | = today | +1% | 0% |
| typical/select/element@matrixdynamic1 | 62.3 | = today | +2% | −4% |
| typical/select/element@survey | 70.7 | = today | +1% | −3% |
| typical/select/element@text1 | 89.1 | = today | +1% | −3% |
| typical/tabs/theme | 663 | = today | +1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −27% | −35%..−19% | −23% | −29% | −26% | −33% | −25% | 🟢 |
| huge/select/element@q3978 | −25% | −31%..−16% | −28% | −25% | −23% | −25% | −18% | 🟢 |
| huge/tabs/logic | −35% | −37%..−34% | −34% | −36% | −35% | −36% | −35% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/expand-all | −9% | −12%..−7% | −10% | −9% | −8% | −11% | −9% | 🟢 |
| huge/edit/add-question | −26% | −36%..−13% | −22% | −27% | −24% | −21% | −34% | 🟢 |
| huge/edit/property | −12% | −21%..−1% | −16% | −3% | −14% | −13% | −13% | 🔴 |
| huge/select/element@q3978 | −37% | −40%..−33% | −36% | −36% | −38% | −39% | −35% | 🟢 |
| huge/tabs/preview | −10% | −12%..−8% | −11% | −10% | −10% | −9% | −11% | 🟢 |
| huge/tabs/translation | +24% | +19%..+28% | +22% | +23% | +27% | +25% | +22% | 🟢 |
| locales/tabs/translation | +19% | +16%..+20% | +19% | +19% | +17% | +19% | +19% | 🟢 |
| typical/edit/property | −10% | −17%..−2% | −13% | −3% | −10% | −10% | −11% | 🔴 |

## Counters (information)
- typical/tabs/theme (7D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
