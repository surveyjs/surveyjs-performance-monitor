# survey-creator · react · 25.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51713689395

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 116 | −1% | −2% | −1% |
| huge/designer/expand-all | 246 | 0% | −2% | −8% |
| huge/designer/object-selector | 2497 | +5% | +4% | +4% |
| huge/edit/add-question | 148 | +1% | 0% | 🟢 **−14%** |
| huge/edit/property | 123 | 0% | +1% | −3% |
| huge/load/paint | 704 | +6% | +7% | +13% |
| huge/select/element@q3978 | 321 | −3% | +2% | 🟢 **−22%** |
| huge/tabs/designer | 162 | 0% | +1% | 0% |
| huge/tabs/json | 1440 | 0% | 0% | 0% |
| huge/tabs/logic | 1481 | 0% | −2% | −3% |
| huge/tabs/preview | 835 | +2% | +2% | −2% |
| huge/tabs/roundtrip ᶜ | 8005 | +1% | 0% | −3% |
| huge/tabs/translation | 128 | 0% | −1% | 🟢 **−9%** |
| locales/tabs/translation | 297 | +1% | +1% | 🟢 **−14%** |
| typical/edit/add-question | 142 | −3% | −1% | −1% |
| typical/edit/delete | 78.5 | −1% | +3% | −4% |
| typical/edit/property | 57.7 | −1% | +1% | −5% |
| typical/edit/title-type | 118 | +4% | +6% | +6% |
| typical/load/paint | 373 | +2% | +2% | +5% |
| typical/select/element@matrixdynamic1 | 72.3 | +3% | +1% | −3% |
| typical/select/element@survey | 76 | 0% | +5% | +5% |
| typical/select/element@text1 | 81.9 | −4% | −3% | −5% |
| typical/tabs/theme | 649 | 0% | +1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −14% | −17%..−11% | −16% | −14% | −14% | −12% | −15% | 🟢 |
| huge/load/paint | +13% | −6%..+32% | +15% | +11% | −3% | +21% | +13% | 🔴 |
| huge/select/element@q3978 | −22% | −27%..−20% | −21% | −24% | −24% | −25% | −23% | 🟢 |
| huge/tabs/translation | −9% | −14%..−6% | −8% | −10% | −12% | −9% | −12% | 🟢 |
| locales/tabs/translation | −14% | −22%..−10% | −15% | −21% | −15% | −14% | −15% | 🟢 |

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
