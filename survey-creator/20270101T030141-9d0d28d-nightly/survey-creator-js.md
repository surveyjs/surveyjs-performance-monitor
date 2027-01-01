# survey-creator · survey-creator-js · 01.01.2027 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53079441753

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 95.7 | = today | +3% | +9% |
| huge/designer/expand-all | 208 | = today | +2% | +6% |
| huge/designer/object-selector | 870 | = today | −2% | +4% |
| huge/edit/add-question | 164 | = today | −1% | −12% |
| huge/edit/property | 88.2 | = today | +2% | +3% |
| huge/load/paint | 794 | = today | 0% | +7% |
| huge/select/element@q3978 | 270 | = today | 0% | 🟢 **−26%** |
| huge/tabs/designer | 175 | = today | +1% | 0% |
| huge/tabs/json | 839 | = today | 0% | 0% |
| huge/tabs/logic | 964 | = today | +2% | 🟢 **−39%** |
| huge/tabs/preview | 1157 | = today | −1% | +2% |
| huge/tabs/roundtrip ᶜ | 5848 | = today | −2% | −17% |
| huge/tabs/translation | 140 | = today | +4% | 🟢 **−20%** |
| locales/tabs/translation | 271 | = today | +2% | 🟢 **−32%** |
| typical/edit/add-question | 140 | = today | −1% | −5% |
| typical/edit/delete | 124 | = today | +2% | +4% |
| typical/edit/property | 82.5 | = today | +2% | +5% |
| typical/edit/title-type | 110 | = today | 0% | +10% |
| typical/load/paint | 354 | = today | −4% | +3% |
| typical/select/element@matrixdynamic1 | 117 | = today | +2% | +5% |
| typical/select/element@survey | 96.1 | = today | +1% | +6% |
| typical/select/element@text1 | 76.2 | = today | −1% | +3% |
| typical/tabs/theme | 436 | = today | +2% | +3% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −12% | −18%..−4% | −11% | −11% | −13% | −16% | −6% | 🔴 |
| huge/select/element@q3978 | −26% | −29%..−23% | −26% | −27% | −26% | −24% | −28% | 🟢 |
| huge/tabs/logic | −39% | −43%..−35% | −37% | −38% | −38% | −39% | −42% | 🟢 |
| huge/tabs/translation | −20% | −23%..−17% | −22% | −19% | −20% | −19% | −19% | 🟢 |
| locales/tabs/translation | −32% | −33%..−31% | −32% | −31% | −32% | −32% | −32% | 🟢 |
| typical/edit/title-type | +10% | +3%..+21% | +8% | +12% | +19% | +9% | +8% | 🔴 |

## Counters (information)
- huge/edit/add-question (7D): surveysCreated 2 → 1 (work)
- huge/edit/add-question (30D): surveysCreated 2 → 1 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/add-question (7D): surveysCreated 2 → 1 (work)
- typical/edit/add-question (30D): surveysCreated 2 → 1 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)

Δ = today / build − 1.
