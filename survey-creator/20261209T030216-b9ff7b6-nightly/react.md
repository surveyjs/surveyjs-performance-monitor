# survey-creator · react · 09.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48217737172

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 132 | 0% | +9% | −1% |
| huge/designer/expand-all | 261 | 0% | +2% | 🟢 **−10%** |
| huge/designer/object-selector | 1510 | +1% | 0% | −1% |
| huge/edit/add-question | 96.8 | 0% | 🟢 **−17%** | 🟢 **−20%** |
| huge/edit/property | 85.5 | 0% | +1% | −5% |
| huge/load/paint | 757 | 0% | 0% | +2% |
| huge/select/element@q3978 | 265 | −1% | 🟢 **−28%** | 🟢 **−38%** |
| huge/tabs/designer | 222 | 0% | −1% | −4% |
| huge/tabs/json | 1256 | 0% | 0% | 0% |
| huge/tabs/logic | 906 | −1% | 🟢 **−30%** | −5% |
| huge/tabs/preview | 1168 | 0% | 0% | 🟢 **−12%** |
| huge/tabs/roundtrip ᶜ | 6771 | +1% | −20% | −8% |
| huge/tabs/translation | 160 | 0% | 0% | 🔴 **+25%** |
| locales/tabs/translation | 229 | −1% | −1% | 🔴 **+20%** |
| typical/edit/add-question | 148 | +1% | −6% | −8% |
| typical/edit/delete | 92.6 | −1% | −2% | −3% |
| typical/edit/property | 52.4 | −1% | −1% | −11% |
| typical/edit/title-type | 64.7 | −1% | +1% | −6% |
| typical/load/paint | 281 | +1% | 0% | +3% |
| typical/select/element@matrixdynamic1 | 102 | +1% | −1% | −2% |
| typical/select/element@survey | 103 | −1% | −1% | −3% |
| typical/select/element@text1 | 64.5 | −1% | +1% | +1% |
| typical/tabs/theme | 423 | 0% | +1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −17% | −20%..−14% | −16% | −19% | −17% | −18% | −15% | 🟢 |
| huge/select/element@q3978 | −28% | −31%..−23% | −29% | −25% | −27% | −27% | −30% | 🟢 |
| huge/tabs/logic | −30% | −33%..−27% | −31% | −30% | −28% | −31% | −32% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/expand-all | −10% | −13%..−6% | −13% | −8% | −10% | −8% | −10% | 🟢 |
| huge/edit/add-question | −20% | −24%..−14% | −18% | −22% | −19% | −15% | −20% | 🟢 |
| huge/select/element@q3978 | −38% | −40%..−34% | −35% | −36% | −39% | −38% | −38% | 🟢 |
| huge/tabs/preview | −12% | −14%..−11% | −12% | −13% | −13% | −12% | −13% | 🟢 |
| huge/tabs/translation | +25% | +7%..+38% | +28% | +24% | +22% | +9% | +26% | 🟢 |
| locales/tabs/translation | +20% | +18%..+22% | +19% | +21% | +21% | +19% | +19% | 🟢 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
