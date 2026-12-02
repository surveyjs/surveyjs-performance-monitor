# survey-creator · react · 02.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46799615900

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 115 | +3% | −7% | 🟢 **−45%** |
| huge/designer/expand-all | 200 | 0% | 🟢 **−10%** | 🟢 **−31%** |
| huge/designer/object-selector | 1587 | 0% | 0% | 🟢 **−10%** |
| huge/edit/add-question | 132 | +2% | +4% | 🟢 **−30%** |
| huge/edit/property | 123 | +3% | −6% | 🟢 **−20%** |
| huge/load/paint | 513 | +1% | 0% | 🟢 **−32%** |
| huge/select/element@q3978 | 368 | +1% | 0% | 🟢 **−16%** |
| huge/tabs/designer | 168 | −1% | +1% | −4% |
| huge/tabs/json | 1149 | 0% | 0% | −1% |
| huge/tabs/logic | 2393 | 0% | 🔴 **+41%** | 🔴 **+26%** |
| huge/tabs/preview | 603 | +2% | −2% | −7% |
| huge/tabs/roundtrip ᶜ | 7362 | +1% | +25% | +14% |
| huge/tabs/translation | 175 | 0% | 🔴 **+22%** | 🔴 **+17%** |
| locales/tabs/translation | 221 | −1% | +17% | 🔴 **+15%** |
| typical/edit/add-question | 100 | −1% | +6% | 🟢 **−23%** |
| typical/edit/delete | 104 | −1% | −7% | 🟢 **−19%** |
| typical/edit/property | 54.4 | −1% | −8% | −17% |
| typical/edit/title-type | 116 | +2% | −5% | 🟢 **−15%** |
| typical/load/paint | 280 | +1% | 0% | −4% |
| typical/select/element@matrixdynamic1 | 107 | 0% | −5% | 🟢 **−11%** |
| typical/select/element@survey | 72.6 | +1% | +2% | 🟢 **−22%** |
| typical/select/element@text1 | 68.6 | +1% | −3% | −7% |
| typical/tabs/theme | 421 | 0% | −1% | −3% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/expand-all | −10% | −12%..−7% | −11% | −10% | −10% | −8% | −10% | 🟢 |
| huge/tabs/logic | +41% | +38%..+45% | +43% | +42% | +39% | +42% | +43% | 🟢 |
| huge/tabs/translation | +22% | +16%..+28% | +23% | +25% | +23% | +19% | +18% | 🟢 |
| locales/tabs/translation | +17% | −2%..+33% | +20% | +17% | +17% | 0% | +18% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −45% | −51%..−36% | −40% | −49% | −43% | −42% | −47% | 🟢 |
| huge/designer/expand-all | −31% | −33%..−30% | −32% | −32% | −32% | −30% | −32% | 🟢 |
| huge/designer/object-selector | −10% | −13%..−8% | −10% | −11% | −10% | −12% | −10% | 🟢 |
| huge/edit/add-question | −30% | −33%..−27% | −29% | −30% | −31% | −28% | −32% | 🟢 |
| huge/edit/property | −20% | −27%..−14% | −20% | −23% | −23% | −15% | −21% | 🟢 |
| huge/load/paint | −32% | −33%..−30% | −32% | −32% | −32% | −31% | −31% | 🟢 |
| huge/select/element@q3978 | −16% | −18%..−15% | −17% | −15% | −17% | −17% | −16% | 🟢 |
| huge/tabs/logic | +26% | +22%..+30% | +25% | +26% | +29% | +24% | +26% | 🟢 |
| huge/tabs/translation | +17% | +15%..+20% | +20% | +18% | +16% | +17% | +18% | 🟢 |
| locales/tabs/translation | +15% | +12%..+16% | +15% | +15% | +15% | +13% | +14% | 🟢 |
| typical/edit/add-question | −23% | −26%..−22% | −23% | −24% | −24% | −24% | −25% | 🟢 |
| typical/edit/delete | −19% | −21%..−17% | −17% | −19% | −19% | −20% | −20% | 🟢 |
| typical/edit/property | −17% | −25%..−6% | −8% | −18% | −21% | −16% | −15% | 🔴 |
| typical/edit/title-type | −15% | −19%..−12% | −16% | −18% | −13% | −15% | −16% | 🟢 |
| typical/select/element@matrixdynamic1 | −11% | −15%..−8% | −9% | −11% | −13% | −13% | −12% | 🟢 |
| typical/select/element@survey | −22% | −25%..−19% | −23% | −22% | −23% | −20% | −20% | 🟢 |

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
- typical/tabs/theme (1D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (7D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
