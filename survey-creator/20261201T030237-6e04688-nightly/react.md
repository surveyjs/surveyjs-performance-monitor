# survey-creator · react · 01.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46565568430

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 115 | +1% | −5% | 🟢 **−42%** |
| huge/designer/expand-all | 209 | +1% | 🟢 **−10%** | 🟢 **−35%** |
| huge/designer/object-selector | 1561 | 0% | +1% | 🟢 **−9%** |
| huge/edit/add-question | 140 | −1% | +1% | 🟢 **−29%** |
| huge/edit/property | 87.5 | 0% | −4% | 🟢 **−19%** |
| huge/load/paint | 999 | +1% | 0% | 🟢 **−27%** |
| huge/select/element@q3978 | 369 | 0% | −1% | 🟢 **−16%** |
| huge/tabs/designer | 187 | −1% | +1% | −4% |
| huge/tabs/json | 1171 | −1% | +1% | −1% |
| huge/tabs/logic | 1841 | +1% | 🔴 **+41%** | 🔴 **+25%** |
| huge/tabs/preview | 1124 | +1% | −3% | −6% |
| huge/tabs/roundtrip ᶜ | 11171 | +1% | +21% | +10% |
| huge/tabs/translation | 236 | +1% | +7% | +4% |
| locales/tabs/translation | 403 | 0% | 🔴 **+19%** | 🔴 **+11%** |
| typical/edit/add-question | 99.2 | 0% | +8% | 🟢 **−24%** |
| typical/edit/delete | 87.4 | −1% | −5% | 🟢 **−21%** |
| typical/edit/property | 66.7 | −7% | −4% | 🟢 **−19%** |
| typical/edit/title-type | 65.7 | 0% | −6% | 🟢 **−16%** |
| typical/load/paint | 343 | −1% | +1% | −3% |
| typical/select/element@matrixdynamic1 | 106 | +1% | −6% | −10% |
| typical/select/element@survey | 104 | 0% | 0% | 🟢 **−22%** |
| typical/select/element@text1 | 66.6 | +1% | −1% | −7% |
| typical/tabs/theme | 420 | +1% | −1% | −3% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/expand-all | −10% | −16%..−7% | −10% | −15% | −12% | −13% | −10% | 🟢 |
| huge/tabs/logic | +41% | +36%..+47% | +40% | +42% | +45% | +38% | +42% | 🟢 |
| locales/tabs/translation | +19% | +18%..+22% | +20% | +19% | +20% | +20% | +21% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −42% | −47%..−37% | −46% | −43% | −40% | −42% | −40% | 🟢 |
| huge/designer/expand-all | −35% | −37%..−32% | −35% | −36% | −35% | −36% | −33% | 🟢 |
| huge/designer/object-selector | −9% | −12%..−7% | −9% | −9% | −10% | −8% | −11% | 🟢 |
| huge/edit/add-question | −29% | −32%..−25% | −28% | −29% | −31% | −27% | −29% | 🟢 |
| huge/edit/property | −19% | −27%..−11% | −16% | −21% | −17% | −18% | −25% | 🟢 |
| huge/load/paint | −27% | −29%..−24% | −26% | −29% | −27% | −26% | −26% | 🟢 |
| huge/select/element@q3978 | −16% | −19%..−13% | −15% | −18% | −14% | −17% | −16% | 🟢 |
| huge/tabs/logic | +25% | +22%..+29% | +25% | +26% | +24% | +25% | +27% | 🟢 |
| locales/tabs/translation | +11% | +7%..+16% | +14% | +12% | +11% | +8% | +13% | 🟢 |
| typical/edit/add-question | −24% | −26%..−21% | −24% | −23% | −23% | −24% | −26% | 🟢 |
| typical/edit/delete | −21% | −22%..−18% | −20% | −21% | −21% | −19% | −19% | 🟢 |
| typical/edit/property | −19% | −26%..−14% | −22% | −20% | −23% | −18% | −17% | 🟢 |
| typical/edit/title-type | −16% | −23%..−11% | −16% | −18% | −14% | −15% | −21% | 🟢 |
| typical/select/element@matrixdynamic1 | −10% | −16%..−6% | −9% | −9% | −10% | −13% | −13% | 🔴 |
| typical/select/element@survey | −22% | −23%..−19% | −20% | −22% | −22% | −22% | −21% | 🟢 |

## Counters (information)
- huge/edit/add-question (7D): expressionRuns 73 → 69 (work)
- huge/edit/add-question (30D): expressionRuns 67 → 69 (work)
- huge/edit/property (7D): expressionRuns 594 → 558 (work)
- huge/edit/property (30D): expressionRuns 540 → 558 (work)
- huge/select/element@q3978 (7D): expressionRuns 66 → 62 (work)
- huge/select/element@q3978 (30D): expressionRuns 60 → 62 (work)
- typical/edit/add-question (7D): expressionRuns 73 → 69 (work)
- typical/edit/add-question (30D): expressionRuns 67 → 69 (work)
- typical/edit/delete (7D): expressionRuns 66 → 62 (work)
- typical/edit/delete (30D): expressionRuns 60 → 62 (work)
- typical/edit/property (7D): expressionRuns 576 → 540 (work)
- typical/edit/property (30D): expressionRuns 522 → 540 (work)
- typical/edit/title-type (7D): expressionRuns 256 → 240 (work)
- typical/edit/title-type (30D): expressionRuns 232 → 240 (work)
- typical/select/element@matrixdynamic1 (7D): expressionRuns 48 → 44 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 42 → 44 (work)
- typical/select/element@text1 (7D): expressionRuns 64 → 60 (work)
- typical/select/element@text1 (30D): expressionRuns 58 → 60 (work)

Δ = today / build − 1.
