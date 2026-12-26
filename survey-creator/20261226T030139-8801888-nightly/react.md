# survey-creator · react · 26.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51887543831

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 107 | +1% | 0% | +2% |
| huge/designer/expand-all | 312 | −2% | 0% | +2% |
| huge/designer/object-selector | 1457 | +1% | +2% | +1% |
| huge/edit/add-question | 153 | +1% | −4% | 🟢 **−13%** |
| huge/edit/property | 127 | −5% | −1% | −10% |
| huge/load/paint | 570 | −2% | +5% | +8% |
| huge/select/element@q3978 | 322 | −2% | 0% | 🟢 **−24%** |
| huge/tabs/designer | 153 | 0% | −1% | 0% |
| huge/tabs/json | 1318 | 0% | 0% | 0% |
| huge/tabs/logic | 912 | 0% | −1% | 🟢 **−31%** |
| huge/tabs/preview | 1187 | 0% | +2% | −2% |
| huge/tabs/roundtrip ᶜ | 7274 | −1% | +1% | −17% |
| huge/tabs/translation | 160 | +4% | +3% | 🟢 **−9%** |
| locales/tabs/translation | 244 | +2% | +1% | 🟢 **−23%** |
| typical/edit/add-question | 116 | 0% | −2% | −3% |
| typical/edit/delete | 82.8 | 0% | −2% | −2% |
| typical/edit/property | 108 | −6% | +2% | −6% |
| typical/edit/title-type | 65.1 | +3% | +12% | +13% |
| typical/load/paint | 381 | +3% | +1% | +3% |
| typical/select/element@matrixdynamic1 | 107 | −1% | +3% | −3% |
| typical/select/element@survey | 86.5 | +2% | −1% | +3% |
| typical/select/element@text1 | 75.7 | 0% | −4% | −2% |
| typical/tabs/theme | 505 | 0% | 0% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −13% | −20%..−7% | −14% | −18% | −13% | −12% | −11% | 🟢 |
| huge/select/element@q3978 | −24% | −30%..−19% | −23% | −24% | −29% | −24% | −24% | 🟢 |
| huge/tabs/logic | −31% | −35%..−25% | −33% | −30% | −29% | −32% | −27% | 🟢 |
| huge/tabs/translation | −9% | −13%..−7% | −11% | −9% | −11% | −11% | −8% | 🟢 |
| locales/tabs/translation | −23% | −24%..−22% | −23% | −23% | −24% | −23% | −24% | 🟢 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/edit/property (30D): expressionRuns 594 → 558 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/add-question (30D): expressionRuns 73 → 69 (work)
- typical/edit/delete (30D): expressionRuns 66 → 62 (work)
- typical/edit/property (30D): expressionRuns 576 → 540 (work)
- typical/edit/title-type (30D): expressionRuns 256 → 240 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/select/element@text1 (30D): expressionRuns 64 → 60 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
