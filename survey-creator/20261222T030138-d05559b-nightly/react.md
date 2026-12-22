# survey-creator · react · 22.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50959265997

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 91.5 | −2% | −1% | −2% |
| huge/designer/expand-all | 207 | 0% | 0% | 🟢 **−11%** |
| huge/designer/object-selector | 2835 | −1% | 0% | 0% |
| huge/edit/add-question | 150 | −2% | −1% | 🟢 **−13%** |
| huge/edit/property | 110 | −6% | −3% | +1% |
| huge/load/paint | 1058 | 0% | −1% | +1% |
| huge/select/element@q3978 | 324 | −4% | +2% | 🟢 **−23%** |
| huge/tabs/designer | 161 | +2% | +3% | +1% |
| huge/tabs/json | 873 | +1% | −1% | −1% |
| huge/tabs/logic | 1021 | −5% | 0% | −2% |
| huge/tabs/preview | 619 | −1% | 0% | −4% |
| huge/tabs/roundtrip ᶜ | 5369 | 0% | −1% | −6% |
| huge/tabs/translation | 174 | −4% | −2% | 🟢 **−10%** |
| locales/tabs/translation | 159 | −1% | −1% | 🟢 **−13%** |
| typical/edit/add-question | 91 | +1% | −1% | −7% |
| typical/edit/delete | 88.6 | −3% | +1% | −3% |
| typical/edit/property | 59.3 | +1% | −4% | −3% |
| typical/edit/title-type | 62.6 | −1% | 0% | −3% |
| typical/load/paint | 297 | +3% | +4% | −2% |
| typical/select/element@matrixdynamic1 | 73.4 | +1% | +4% | −3% |
| typical/select/element@survey | 86.1 | 0% | +2% | +2% |
| typical/select/element@text1 | 76.6 | 0% | −1% | −1% |
| typical/tabs/theme | 485 | +1% | +1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/expand-all | −11% | −13%..−8% | −11% | −12% | −11% | −12% | −9% | 🟢 |
| huge/edit/add-question | −13% | −17%..−10% | −13% | −14% | −12% | −16% | −12% | 🟢 |
| huge/select/element@q3978 | −23% | −24%..−21% | −23% | −23% | −21% | −23% | −23% | 🟢 |
| huge/tabs/translation | −10% | −12%..−7% | −9% | −11% | −8% | −9% | −11% | 🟢 |
| locales/tabs/translation | −13% | −16%..−10% | −14% | −13% | −12% | −11% | −15% | 🟢 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/edit/property (30D): expressionRuns 594 → 558 (work)
- huge/load/paint (7D): expressionRuns 48 → 52 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/add-question (30D): expressionRuns 73 → 69 (work)
- typical/edit/delete (30D): expressionRuns 66 → 62 (work)
- typical/edit/property (30D): expressionRuns 576 → 540 (work)
- typical/edit/title-type (30D): expressionRuns 256 → 240 (work)
- typical/load/paint (7D): expressionRuns 51 → 55 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/select/element@survey (7D): expressionRuns 48 → 52 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/select/element@text1 (30D): expressionRuns 64 → 60 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
