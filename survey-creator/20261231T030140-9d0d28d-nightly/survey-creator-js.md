# survey-creator · survey-creator-js · 31.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52890648173

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 145 | 0% | +3% | +11% |
| huge/designer/expand-all | 220 | −1% | +6% | +4% |
| huge/designer/object-selector | 824 | −2% | +7% | +5% |
| huge/edit/add-question | 150 | 0% | 0% | 🟢 **−11%** |
| huge/edit/property | 87.9 | 0% | +2% | 0% |
| huge/load/paint | 905 | 0% | +5% | +9% |
| huge/select/element@q3978 | 329 | −1% | +3% | 🟢 **−22%** |
| huge/tabs/designer | 163 | +1% | −1% | −1% |
| huge/tabs/json | 1001 | −1% | −1% | 0% |
| huge/tabs/logic | 1348 | −1% | +2% | 🟢 **−30%** |
| huge/tabs/preview | 605 | 0% | +1% | +3% |
| huge/tabs/roundtrip ᶜ | 5919 | +1% | +1% | −23% |
| huge/tabs/translation | 240 | 0% | +4% | 🟢 **−21%** |
| locales/tabs/translation | 215 | +2% | +1% | 🟢 **−32%** |
| typical/edit/add-question | 103 | +1% | −2% | −6% |
| typical/edit/delete | 156 | −1% | +3% | +4% |
| typical/edit/property | 85 | +6% | +1% | +2% |
| typical/edit/title-type | 76.3 | +4% | +4% | +13% |
| typical/load/paint | 298 | −2% | +1% | +2% |
| typical/select/element@matrixdynamic1 | 88.3 | +1% | +1% | +4% |
| typical/select/element@survey | 76.4 | −1% | +2% | +5% |
| typical/select/element@text1 | 73.3 | 0% | −2% | +3% |
| typical/tabs/theme | 662 | +1% | +1% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −11% | −15%..−8% | −10% | −13% | −13% | −12% | −10% | 🟢 |
| huge/select/element@q3978 | −22% | −27%..−15% | −19% | −18% | −23% | −22% | −24% | 🟢 |
| huge/tabs/logic | −30% | −32%..−29% | −29% | −31% | −31% | −30% | −30% | 🟢 |
| huge/tabs/translation | −21% | −24%..−19% | −22% | −21% | −23% | −20% | −23% | 🟢 |
| locales/tabs/translation | −32% | −34%..−30% | −31% | −32% | −32% | −31% | −33% | 🟢 |
| typical/edit/title-type | +13% | +8%..+19% | +17% | +14% | +10% | +14% | +11% | 🔴 |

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

Δ = today / build − 1.
