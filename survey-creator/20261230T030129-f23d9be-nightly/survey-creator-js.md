# survey-creator · survey-creator-js · 30.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52667490071

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 155 | build failed | +5% | +10% |
| huge/designer/expand-all | 266 | build failed | +3% | +4% |
| huge/designer/object-selector | 731 | build failed | +7% | +6% |
| huge/edit/add-question | 123 | build failed | +3% | 🟢 **−19%** |
| huge/edit/property | 117 | build failed | −2% | +4% |
| huge/load/paint | 618 | build failed | +7% | +6% |
| huge/select/element@q3978 | 269 | build failed | +1% | 🟢 **−28%** |
| huge/tabs/designer | 183 | build failed | +5% | 0% |
| huge/tabs/json | 1202 | build failed | −1% | 0% |
| huge/tabs/logic | 995 | build failed | +1% | 🟢 **−30%** |
| huge/tabs/preview | 1142 | build failed | +2% | +2% |
| huge/tabs/roundtrip ᶜ | 6067 | build failed | +1% | −19% |
| huge/tabs/translation | 186 | build failed | +3% | 🟢 **−23%** |
| locales/tabs/translation | 292 | build failed | +1% | 🟢 **−32%** |
| typical/edit/add-question | 138 | build failed | −2% | −5% |
| typical/edit/delete | 160 | build failed | +2% | +4% |
| typical/edit/property | 53.7 | build failed | −2% | +2% |
| typical/edit/title-type | 85.9 | build failed | +5% | +10% |
| typical/load/paint | 417 | build failed | −1% | +2% |
| typical/select/element@matrixdynamic1 | 77.8 | build failed | −1% | +3% |
| typical/select/element@survey | 78.8 | build failed | −3% | +9% |
| typical/select/element@text1 | 87.7 | build failed | −2% | 0% |
| typical/tabs/theme | 427 | build failed | +1% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −19% | −24%..−13% | −22% | −16% | −17% | −19% | −19% | 🟢 |
| huge/select/element@q3978 | −28% | −31%..−23% | −26% | −25% | −27% | −28% | −30% | 🟢 |
| huge/tabs/logic | −30% | −34%..−27% | −32% | −28% | −30% | −32% | −31% | 🟢 |
| huge/tabs/translation | −23% | −25%..−19% | −23% | −22% | −20% | −21% | −23% | 🟢 |
| locales/tabs/translation | −32% | −34%..−31% | −32% | −33% | −32% | −32% | −34% | 🟢 |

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
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

## 1D: the build job failed

Δ = today / build − 1.
