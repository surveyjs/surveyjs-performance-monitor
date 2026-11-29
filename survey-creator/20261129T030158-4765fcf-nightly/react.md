# survey-creator · react · 29.11.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46218464827

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 122 | = today | −6% | 🟢 **−43%** |
| huge/designer/expand-all | 192 | = today | 🟢 **−11%** | 🟢 **−31%** |
| huge/designer/object-selector | 2499 | = today | 0% | 🟢 **−13%** |
| huge/edit/add-question | 135 | = today | +3% | 🟢 **−29%** |
| huge/edit/property | 121 | = today | −8% | 🟢 **−20%** |
| huge/load/paint | 543 | = today | 0% | 🟢 **−32%** |
| huge/select/element@q3978 | 367 | = today | 0% | 🟢 **−17%** |
| huge/tabs/designer | 154 | = today | −1% | −4% |
| huge/tabs/json | 920 | = today | 0% | −2% |
| huge/tabs/logic | 1607 | = today | 🔴 **+38%** | 🔴 **+25%** |
| huge/tabs/preview | 1150 | = today | −3% | −6% |
| huge/tabs/roundtrip ᶜ | 7353 | = today | +25% | +14% |
| huge/tabs/translation | 156 | = today | +8% | +6% |
| locales/tabs/translation | 313 | = today | −1% | −6% |
| typical/edit/add-question | 95.1 | = today | +4% | 🟢 **−24%** |
| typical/edit/delete | 79.7 | = today | −5% | 🟢 **−22%** |
| typical/edit/property | 55.7 | = today | −9% | −17% |
| typical/edit/title-type | 114 | = today | −5% | 🟢 **−17%** |
| typical/load/paint | 487 | = today | 0% | −3% |
| typical/select/element@matrixdynamic1 | 99.6 | = today | −7% | 🟢 **−11%** |
| typical/select/element@survey | 71.7 | = today | −1% | 🟢 **−22%** |
| typical/select/element@text1 | 66.2 | = today | −4% | −9% |
| typical/tabs/theme | 512 | = today | +1% | −5% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/expand-all | −11% | −14%..−8% | −12% | −10% | −10% | −13% | −10% | 🟢 |
| huge/tabs/logic | +38% | +33%..+45% | +37% | +43% | +36% | +39% | +41% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −43% | −44%..−41% | −42% | −42% | −43% | −44% | −42% | 🟢 |
| huge/designer/expand-all | −31% | −33%..−29% | −30% | −31% | −29% | −31% | −32% | 🟢 |
| huge/designer/object-selector | −13% | −14%..−12% | −13% | −13% | −13% | −13% | −13% | 🟢 |
| huge/edit/add-question | −29% | −32%..−26% | −31% | −30% | −29% | −29% | −27% | 🟢 |
| huge/edit/property | −20% | −30%..−12% | −22% | −18% | −25% | −16% | −25% | 🟢 |
| huge/load/paint | −32% | −34%..−30% | −33% | −32% | −33% | −31% | −31% | 🟢 |
| huge/select/element@q3978 | −17% | −22%..−13% | −16% | −19% | −21% | −17% | −16% | 🟢 |
| huge/tabs/logic | +25% | +21%..+27% | +25% | +26% | +22% | +23% | +25% | 🟢 |
| typical/edit/add-question | −24% | −27%..−21% | −25% | −25% | −23% | −25% | −22% | 🟢 |
| typical/edit/delete | −22% | −25%..−18% | −21% | −19% | −23% | −24% | −21% | 🟢 |
| typical/edit/property | −17% | −26%..−10% | −23% | −21% | −17% | −14% | −15% | 🔴 |
| typical/edit/title-type | −17% | −22%..−12% | −20% | −16% | −15% | −15% | −18% | 🟢 |
| typical/select/element@matrixdynamic1 | −11% | −13%..−9% | −12% | −11% | −9% | −11% | −11% | 🟢 |
| typical/select/element@survey | −22% | −25%..−20% | −24% | −22% | −22% | −21% | −23% | 🟢 |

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
