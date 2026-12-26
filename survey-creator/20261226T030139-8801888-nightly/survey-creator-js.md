# survey-creator · survey-creator-js · 26.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51887543831

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 91.7 | +1% | 0% | +7% |
| huge/designer/expand-all | 200 | +4% | 0% | +3% |
| huge/designer/object-selector | 1043 | 0% | +4% | +3% |
| huge/edit/add-question | 104 | −7% | −2% | 🟢 **−19%** |
| huge/edit/property | 128 | −4% | 0% | −3% |
| huge/load/paint | 634 | 0% | +5% | +8% |
| huge/select/element@q3978 | 327 | 0% | +1% | 🟢 **−24%** |
| huge/tabs/designer | 255 | +1% | +2% | 0% |
| huge/tabs/json | 1237 | 0% | −1% | 0% |
| huge/tabs/logic | 1720 | 0% | +1% | 🟢 **−31%** |
| huge/tabs/preview | 597 | +1% | 0% | −2% |
| huge/tabs/roundtrip ᶜ | 9646 | −2% | 0% | −20% |
| huge/tabs/translation | 180 | +4% | +1% | 🟢 **−20%** |
| locales/tabs/translation | 262 | 0% | −2% | 🟢 **−35%** |
| typical/edit/add-question | 85.9 | +2% | −2% | −2% |
| typical/edit/delete | 155 | 0% | −2% | 0% |
| typical/edit/property | 68 | +8% | +4% | −3% |
| typical/edit/title-type | 105 | −1% | +8% | +8% |
| typical/load/paint | 288 | 0% | +3% | +2% |
| typical/select/element@matrixdynamic1 | 73.9 | +2% | 0% | −2% |
| typical/select/element@survey | 82.4 | −4% | +1% | +8% |
| typical/select/element@text1 | 88.3 | −2% | +1% | −3% |
| typical/tabs/theme | 485 | 0% | 0% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −19% | −24%..−12% | −23% | −16% | −17% | −18% | −16% | 🟢 |
| huge/select/element@q3978 | −24% | −25%..−22% | −24% | −24% | −23% | −22% | −23% | 🟢 |
| huge/tabs/logic | −31% | −32%..−29% | −31% | −30% | −31% | −30% | −30% | 🟢 |
| huge/tabs/translation | −20% | −22%..−18% | −21% | −22% | −21% | −19% | −19% | 🟢 |
| locales/tabs/translation | −35% | −35%..−34% | −35% | −35% | −35% | −34% | −34% | 🟢 |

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
