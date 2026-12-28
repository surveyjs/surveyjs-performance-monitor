# survey-creator · react · 28.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52213718917

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 71.2 | +5% | −1% | +3% |
| huge/designer/expand-all | 255 | −1% | +2% | +4% |
| huge/designer/object-selector | 1759 | −1% | −1% | +1% |
| huge/edit/add-question | 153 | +1% | −1% | 🟢 **−14%** |
| huge/edit/property | 104 | 0% | −5% | +2% |
| huge/load/paint | 773 | 0% | +8% | +8% |
| huge/select/element@q3978 | 286 | −1% | 0% | 🟢 **−27%** |
| huge/tabs/designer | 159 | +2% | −2% | 0% |
| huge/tabs/json | 1246 | +1% | −1% | −1% |
| huge/tabs/logic | 1027 | +1% | −1% | 🟢 **−30%** |
| huge/tabs/preview | 615 | +1% | +1% | +1% |
| huge/tabs/roundtrip ᶜ | 9080 | 0% | +1% | −18% |
| huge/tabs/translation | 176 | −1% | +3% | 🟢 **−12%** |
| locales/tabs/translation | 139 | 0% | +2% | 🟢 **−21%** |
| typical/edit/add-question | 85.3 | −1% | −1% | −5% |
| typical/edit/delete | 131 | 0% | −1% | +3% |
| typical/edit/property | 91.2 | −4% | +1% | +2% |
| typical/edit/title-type | 94.2 | +1% | +6% | +16% |
| typical/load/paint | 370 | +2% | +1% | +6% |
| typical/select/element@matrixdynamic1 | 109 | +3% | +2% | +4% |
| typical/select/element@survey | 115 | 0% | −1% | +8% |
| typical/select/element@text1 | 99.6 | +1% | −1% | −1% |
| typical/tabs/theme | 411 | 0% | +1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/property | −5% | −23%..+5% | −9% | −4% | −3% | −19% | −14% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −14% | −18%..−11% | −13% | −14% | −13% | −14% | −17% | 🟢 |
| huge/select/element@q3978 | −27% | −29%..−24% | −28% | −29% | −26% | −27% | −26% | 🟢 |
| huge/tabs/logic | −30% | −35%..−25% | −32% | −29% | −33% | −29% | −27% | 🟢 |
| huge/tabs/translation | −12% | −18%..−7% | −13% | −8% | −14% | −13% | −15% | 🟢 |
| locales/tabs/translation | −21% | −22%..−21% | −22% | −21% | −21% | −21% | −21% | 🟢 |
| typical/edit/title-type | +16% | −3%..+49% | +39% | +8% | +25% | +21% | +10% | 🔴 |

## Counters (information)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
