# survey-creator · survey-creator-js · 02.01.2027 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53239289377

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 118 | −2% | +2% | +7% |
| huge/designer/expand-all | 265 | −1% | +2% | +4% |
| huge/designer/object-selector | 949 | +1% | −1% | +5% |
| huge/edit/add-question | 128 | +3% | +2% | 🟢 **−17%** |
| huge/edit/property | 142 | +1% | +1% | +7% |
| huge/load/paint | 610 | +2% | +2% | 🔴 **+12%** |
| huge/select/element@q3978 | 298 | +1% | 0% | 🟢 **−23%** |
| huge/tabs/designer | 177 | −1% | +1% | 0% |
| huge/tabs/json | 1443 | 0% | 0% | −1% |
| huge/tabs/logic | 908 | 0% | +1% | 🟢 **−39%** |
| huge/tabs/preview | 1123 | 0% | −1% | +2% |
| huge/tabs/roundtrip ᶜ | 10010 | 0% | +5% | −18% |
| huge/tabs/translation | 171 | 0% | +1% | 🟢 **−20%** |
| locales/tabs/translation | 156 | 0% | +1% | 🟢 **−32%** |
| typical/edit/add-question | 84.4 | +2% | −3% | −5% |
| typical/edit/delete | 89 | 0% | −1% | +5% |
| typical/edit/property | 57.1 | 0% | +1% | +2% |
| typical/edit/title-type | 65.2 | −2% | +1% | +9% |
| typical/load/paint | 316 | 0% | +2% | −2% |
| typical/select/element@matrixdynamic1 | 114 | 0% | +1% | +3% |
| typical/select/element@survey | 83.9 | +1% | +1% | +7% |
| typical/select/element@text1 | 92.1 | −1% | −1% | +1% |
| typical/tabs/theme | 514 | −2% | −1% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −17% | −25%..−9% | −17% | −22% | −17% | −11% | −18% | 🟢 |
| huge/load/paint | +12% | +5%..+17% | +11% | +9% | +7% | +14% | +14% | 🟢 |
| huge/select/element@q3978 | −23% | −28%..−17% | −20% | −27% | −22% | −23% | −21% | 🟢 |
| huge/tabs/logic | −39% | −40%..−38% | −40% | −40% | −39% | −38% | −39% | 🟢 |
| huge/tabs/translation | −20% | −25%..−14% | −21% | −19% | −23% | −16% | −21% | 🟢 |
| locales/tabs/translation | −32% | −34%..−31% | −34% | −32% | −32% | −33% | −32% | 🟢 |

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
