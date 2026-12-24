# survey-creator · react · 24.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51496618265

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 124 | +2% | +1% | −1% |
| huge/designer/expand-all | 222 | 0% | −3% | −9% |
| huge/designer/object-selector | 2148 | 0% | −1% | 0% |
| huge/edit/add-question | 129 | −2% | +1% | 🟢 **−18%** |
| huge/edit/property | 103 | −1% | +1% | −6% |
| huge/load/paint | 544 | +1% | +1% | +2% |
| huge/select/element@q3978 | 270 | −3% | +2% | 🟢 **−26%** |
| huge/tabs/designer | 156 | −1% | 0% | +1% |
| huge/tabs/json | 1506 | 0% | 0% | +1% |
| huge/tabs/logic | 1174 | 0% | −2% | −4% |
| huge/tabs/preview | 817 | 0% | 0% | −3% |
| huge/tabs/roundtrip ᶜ | 5597 | +1% | 0% | −4% |
| huge/tabs/translation | 177 | +1% | +1% | −9% |
| locales/tabs/translation | 201 | −1% | −1% | 🟢 **−22%** |
| typical/edit/add-question | 133 | −1% | +1% | 0% |
| typical/edit/delete | 105 | +2% | +1% | −3% |
| typical/edit/property | 46.4 | 0% | −1% | −7% |
| typical/edit/title-type | 115 | +2% | +9% | +4% |
| typical/load/paint | 352 | 0% | +1% | +4% |
| typical/select/element@matrixdynamic1 | 65.4 | +2% | +1% | −3% |
| typical/select/element@survey | 73.6 | +1% | +3% | +3% |
| typical/select/element@text1 | 82.7 | +2% | −1% | +1% |
| typical/tabs/theme | 531 | 0% | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −18% | −24%..−12% | −18% | −22% | −14% | −17% | −20% | 🟢 |
| huge/select/element@q3978 | −26% | −34%..−18% | −24% | −24% | −22% | −31% | −30% | 🟢 |
| huge/tabs/translation | −9% | −20%..+1% | −12% | −1% | −11% | −15% | −10% | 🔴 |
| locales/tabs/translation | −22% | −25%..−19% | −24% | −22% | −23% | −21% | −21% | 🟢 |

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
