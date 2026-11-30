# survey-creator · react · 30.11.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46344473543

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 117 | 0% | −7% | 🟢 **−43%** |
| huge/designer/expand-all | 281 | 0% | 🟢 **−9%** | 🟢 **−31%** |
| huge/designer/object-selector | 2404 | 0% | −1% | 🟢 **−13%** |
| huge/edit/add-question | 182 | 0% | +1% | 🟢 **−31%** |
| huge/edit/property | 127 | −1% | −7% | 🟢 **−22%** |
| huge/load/paint | 998 | 0% | +1% | 🟢 **−27%** |
| huge/select/element@q3978 | 366 | −1% | 0% | 🟢 **−14%** |
| huge/tabs/designer | 140 | 0% | +1% | −8% |
| huge/tabs/json | 966 | 0% | +1% | −2% |
| huge/tabs/logic | 1819 | 0% | 🔴 **+41%** | 🔴 **+25%** |
| huge/tabs/preview | 1146 | +1% | −5% | −6% |
| huge/tabs/roundtrip ᶜ | 10240 | −1% | +28% | +14% |
| huge/tabs/translation | 192 | 0% | +7% | +6% |
| locales/tabs/translation | 410 | 0% | 🔴 **+18%** | 🔴 **+14%** |
| typical/edit/add-question | 145 | +1% | +4% | 🟢 **−28%** |
| typical/edit/delete | 87.5 | +2% | −5% | 🟢 **−21%** |
| typical/edit/property | 86.1 | −1% | −5% | −14% |
| typical/edit/title-type | 68.6 | −1% | −6% | 🟢 **−15%** |
| typical/load/paint | 303 | 0% | 0% | 0% |
| typical/select/element@matrixdynamic1 | 107 | +1% | −6% | −10% |
| typical/select/element@survey | 91.4 | +1% | −1% | 🟢 **−24%** |
| typical/select/element@text1 | 101 | +1% | −1% | −3% |
| typical/tabs/theme | 399 | −1% | 0% | −4% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/expand-all | −9% | −12%..−7% | −10% | −8% | −8% | −10% | −10% | 🟢 |
| huge/tabs/logic | +41% | +39%..+42% | +41% | +40% | +42% | +41% | +40% | 🟢 |
| locales/tabs/translation | +18% | +16%..+20% | +18% | +17% | +17% | +19% | +19% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/collapse-all | −43% | −45%..−41% | −43% | −42% | −43% | −44% | −44% | 🟢 |
| huge/designer/expand-all | −31% | −31%..−30% | −31% | −31% | −31% | −31% | −31% | 🟢 |
| huge/designer/object-selector | −13% | −14%..−11% | −14% | −12% | −12% | −13% | −13% | 🟢 |
| huge/edit/add-question | −31% | −34%..−29% | −30% | −33% | −32% | −32% | −32% | 🟢 |
| huge/edit/property | −22% | −26%..−18% | −19% | −23% | −22% | −22% | −24% | 🟢 |
| huge/load/paint | −27% | −27%..−26% | −27% | −27% | −27% | −27% | −27% | 🟢 |
| huge/select/element@q3978 | −14% | −23%..−8% | −19% | −12% | −20% | −13% | −15% | 🟢 |
| huge/tabs/logic | +25% | +22%..+26% | +25% | +24% | +22% | +25% | +25% | 🟢 |
| locales/tabs/translation | +14% | +9%..+18% | +12% | +10% | +14% | +16% | +14% | 🟢 |
| typical/edit/add-question | −28% | −31%..−26% | −29% | −28% | −28% | −26% | −29% | 🟢 |
| typical/edit/delete | −21% | −24%..−19% | −20% | −22% | −20% | −22% | −23% | 🟢 |
| typical/edit/property | −14% | −20%..−4% | −8% | −16% | −9% | −14% | −16% | 🔴 |
| typical/edit/title-type | −15% | −18%..−12% | −16% | −17% | −13% | −14% | −15% | 🟢 |
| typical/select/element@matrixdynamic1 | −10% | −19%..−2% | −10% | −8% | −15% | −6% | −14% | 🔴 |
| typical/select/element@survey | −24% | −28%..−19% | −23% | −21% | −23% | −23% | −28% | 🟢 |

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
