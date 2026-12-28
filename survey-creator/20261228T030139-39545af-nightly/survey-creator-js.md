# survey-creator · survey-creator-js · 28.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52213718917

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 111 | +1% | −1% | +6% |
| huge/designer/expand-all | 310 | 0% | +1% | +2% |
| huge/designer/object-selector | 1289 | 0% | +5% | +6% |
| huge/edit/add-question | 125 | +1% | +1% | 🟢 **−22%** |
| huge/edit/property | 89.7 | −1% | 0% | +2% |
| huge/load/paint | 591 | 0% | +5% | +7% |
| huge/select/element@q3978 | 320 | 0% | 0% | 🟢 **−23%** |
| huge/tabs/designer | 250 | 0% | −1% | +2% |
| huge/tabs/json | 1453 | 0% | −1% | −1% |
| huge/tabs/logic | 1723 | +2% | 0% | 🟢 **−32%** |
| huge/tabs/preview | 729 | −1% | +2% | +3% |
| huge/tabs/roundtrip ᶜ | 6218 | +3% | +1% | −17% |
| huge/tabs/translation | 143 | 0% | +2% | 🟢 **−22%** |
| locales/tabs/translation | 181 | −1% | −4% | 🟢 **−34%** |
| typical/edit/add-question | 85.2 | −3% | −1% | −5% |
| typical/edit/delete | 121 | +2% | +2% | +4% |
| typical/edit/property | 65.1 | 0% | −4% | 0% |
| typical/edit/title-type | 79.9 | 0% | +8% | +15% |
| typical/load/paint | 322 | +1% | 0% | +4% |
| typical/select/element@matrixdynamic1 | 113 | −1% | 0% | +2% |
| typical/select/element@survey | 76.6 | +1% | +1% | +6% |
| typical/select/element@text1 | 88.4 | −1% | +1% | +2% |
| typical/tabs/theme | 637 | 0% | +1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −22% | −30%..−13% | −23% | −26% | −17% | −18% | −24% | 🟢 |
| huge/select/element@q3978 | −23% | −28%..−19% | −22% | −27% | −26% | −22% | −22% | 🟢 |
| huge/tabs/logic | −32% | −33%..−31% | −32% | −31% | −31% | −32% | −32% | 🟢 |
| huge/tabs/translation | −22% | −24%..−20% | −23% | −23% | −21% | −20% | −23% | 🟢 |
| locales/tabs/translation | −34% | −35%..−32% | −34% | −35% | −34% | −33% | −33% | 🟢 |
| typical/edit/title-type | +15% | −1%..+37% | +10% | +14% | +16% | +11% | +34% | 🔴 |

## Counters (information)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
