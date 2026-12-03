# survey-creator · react · 03.12.2026 03:03 UTC

> cancelled: 1 scenario not measured · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47024637996

- today — incomplete: 1 unrun (cancelled)
- 1D — incomplete: 1 unrun (cancelled)
- 7D — incomplete: 1 unrun (cancelled)
- 30D — incomplete: 1 unrun (cancelled)

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 94.4 | +3% | −3% | 🟢 **−43%** |
| huge/designer/expand-all | 309 | 0% | −1% | 🟢 **−31%** |
| huge/designer/object-selector | 1588 | +1% | +1% | 🟢 **−10%** |
| huge/edit/add-question | 130 | −1% | +2% | 🟢 **−44%** |
| huge/edit/property | 134 | +2% | −7% | −10% |
| huge/load/paint | 550 | +1% | 0% | +1% |
| huge/select/element@q3978 | 387 | −3% | 0% | 🟢 **−21%** |
| huge/tabs/designer | 153 | −1% | +2% | −5% |
| huge/tabs/json | n/a | not run | not run | not run |
| huge/tabs/logic | 1457 | 0% | 0% | 🔴 **+43%** |
| huge/tabs/preview | 843 | 0% | −2% | −8% |
| huge/tabs/roundtrip ᶜ | 10619 | 0% | −1% | +12% |
| huge/tabs/translation | 178 | 0% | 0% | 🔴 **+17%** |
| locales/tabs/translation | 313 | 0% | +1% | −8% |
| typical/edit/add-question | 96.8 | 0% | +5% | 🟢 **−26%** |
| typical/edit/delete | 85.7 | −3% | −4% | 🟢 **−22%** |
| typical/edit/property | 61.1 | +3% | −8% | −18% |
| typical/edit/title-type | 71.8 | +5% | −4% | −21% |
| typical/load/paint | 471 | 0% | −1% | −3% |
| typical/select/element@matrixdynamic1 | 102 | −2% | −7% | 🟢 **−11%** |
| typical/select/element@survey | 88.7 | 0% | −3% | 🟢 **−21%** |
| typical/select/element@text1 | 76.3 | −1% | −2% | −10% |
| typical/tabs/theme | 501 | −1% | −1% | −2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −43% | −47%..−40% | −46% | −43% | −42% | −43% | −44% | 🟢 |
| huge/designer/expand-all | −31% | −32%..−28% | −31% | −29% | −30% | −31% | −31% | 🟢 |
| huge/designer/object-selector | −10% | −11%..−8% | −10% | −9% | −9% | −10% | −10% | 🟢 |
| huge/edit/add-question | −44% | −46%..−43% | −46% | −44% | −44% | −46% | −44% | 🟢 |
| huge/edit/property | −10% | −21%..−3% | −12% | −4% | −13% | −15% | −15% | 🔴 |
| huge/select/element@q3978 | −21% | −23%..−19% | −21% | −20% | −21% | −21% | −22% | 🟢 |
| huge/tabs/logic | +43% | +41%..+47% | +43% | +44% | +44% | +42% | +46% | 🟢 |
| huge/tabs/translation | +17% | +14%..+20% | +16% | +17% | +19% | +17% | +17% | 🟢 |
| typical/edit/add-question | −26% | −31%..−18% | −27% | −25% | −24% | −19% | −27% | 🟢 |
| typical/edit/delete | −22% | −25%..−18% | −24% | −24% | −22% | −22% | −19% | 🟢 |
| typical/edit/property | −18% | −27%..−7% | −11% | −20% | −21% | −23% | −14% | 🔴 |
| typical/edit/title-type | −21% | −33%..−9% | −16% | −27% | −14% | −24% | −26% | 🔴 |
| typical/select/element@matrixdynamic1 | −11% | −15%..−8% | −11% | −10% | −11% | −11% | −15% | 🟢 |
| typical/select/element@survey | −21% | −25%..−16% | −25% | −20% | −21% | −20% | −19% | 🟢 |
| typical/select/element@text1 | −10% | −15%..−6% | −10% | −10% | −11% | −14% | −9% | 🔴 |

## Counters (information)
- huge/edit/add-question (7D): expressionRuns 73 → 69 (work)
- huge/edit/property (7D): expressionRuns 594 → 558 (work)
- huge/select/element@q3978 (7D): expressionRuns 66 → 62 (work)
- typical/edit/add-question (7D): expressionRuns 73 → 69 (work)
- typical/edit/delete (7D): expressionRuns 66 → 62 (work)
- typical/edit/property (7D): expressionRuns 576 → 540 (work)
- typical/edit/title-type (7D): expressionRuns 256 → 240 (work)
- typical/select/element@matrixdynamic1 (7D): expressionRuns 48 → 44 (work)
- typical/select/element@text1 (7D): expressionRuns 64 → 60 (work)
- typical/tabs/theme (7D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
