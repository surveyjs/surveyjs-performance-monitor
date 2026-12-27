# survey-creator · react · 27.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52047881365

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 87.6 | +2% | 0% | +3% |
| huge/designer/expand-all | 208 | +2% | +2% | +2% |
| huge/designer/object-selector | 1640 | −2% | +2% | +2% |
| huge/edit/add-question | 160 | +1% | −4% | 🟢 **−15%** |
| huge/edit/property | 107 | −4% | −2% | +3% |
| huge/load/paint | 1087 | 0% | +7% | +9% |
| huge/select/element@q3978 | 320 | +2% | −1% | 🟢 **−24%** |
| huge/tabs/designer | 231 | 0% | 0% | +3% |
| huge/tabs/json | 1362 | 0% | 0% | −1% |
| huge/tabs/logic | 868 | 0% | 0% | 🟢 **−32%** |
| huge/tabs/preview | 847 | −1% | +1% | +2% |
| huge/tabs/roundtrip ᶜ | 6814 | 0% | +1% | −20% |
| huge/tabs/translation | 237 | −1% | +6% | 🟢 **−19%** |
| locales/tabs/translation | 279 | −2% | +6% | 🟢 **−33%** |
| typical/edit/add-question | 92.9 | +1% | −1% | −6% |
| typical/edit/delete | 90.3 | 0% | −1% | −1% |
| typical/edit/property | 82.1 | −3% | +3% | +3% |
| typical/edit/title-type | 119 | +1% | +7% | +14% |
| typical/load/paint | 465 | +1% | +2% | +2% |
| typical/select/element@matrixdynamic1 | 70.8 | +1% | +1% | +3% |
| typical/select/element@survey | 112 | 0% | 0% | +6% |
| typical/select/element@text1 | 68.9 | 0% | 0% | +5% |
| typical/tabs/theme | 419 | 0% | 0% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −15% | −21%..−8% | −20% | −14% | −14% | −16% | −12% | 🟢 |
| huge/select/element@q3978 | −24% | −25%..−21% | −22% | −24% | −23% | −24% | −24% | 🟢 |
| huge/tabs/logic | −32% | −33%..−31% | −32% | −33% | −32% | −32% | −32% | 🟢 |
| huge/tabs/translation | −19% | −20%..−17% | −19% | −18% | −20% | −17% | −19% | 🟢 |
| locales/tabs/translation | −33% | −34%..−30% | −33% | −33% | −32% | −33% | −31% | 🟢 |
| typical/edit/title-type | +14% | +6%..+19% | +17% | +13% | +12% | +8% | +12% | 🔴 |

## Counters (information)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
