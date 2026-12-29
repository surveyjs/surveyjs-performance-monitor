# survey-creator · survey-creator-js · 29.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52437647953

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 139 | 0% | −1% | +3% |
| huge/designer/expand-all | 297 | +2% | +1% | +3% |
| huge/designer/object-selector | 1144 | 0% | +5% | +5% |
| huge/edit/add-question | 168 | 0% | 0% | 🟢 **−15%** |
| huge/edit/property | 137 | 0% | +7% | +7% |
| huge/load/paint | 775 | 0% | +5% | +7% |
| huge/select/element@q3978 | 330 | +2% | +1% | 🟢 **−22%** |
| huge/tabs/designer | 162 | +2% | +1% | +2% |
| huge/tabs/json | 1426 | 0% | −1% | −1% |
| huge/tabs/logic | 894 | 0% | −1% | 🟢 **−41%** |
| huge/tabs/preview | 1170 | 0% | +2% | +2% |
| huge/tabs/roundtrip ᶜ | 8357 | +1% | +1% | −24% |
| huge/tabs/translation | 221 | 0% | +1% | 🟢 **−23%** |
| locales/tabs/translation | 168 | −1% | 0% | 🟢 **−32%** |
| typical/edit/add-question | 91.3 | 0% | −1% | −5% |
| typical/edit/delete | 157 | 0% | −1% | +4% |
| typical/edit/property | 83.7 | +1% | +1% | +1% |
| typical/edit/title-type | 83.2 | 0% | +11% | +12% |
| typical/load/paint | 401 | 0% | +1% | +4% |
| typical/select/element@matrixdynamic1 | 67.3 | −1% | +4% | +5% |
| typical/select/element@survey | 80.8 | 0% | +3% | +8% |
| typical/select/element@text1 | 78.4 | 0% | +1% | +3% |
| typical/tabs/theme | 427 | −1% | 0% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/title-type | +11% | +7%..+17% | +14% | +14% | +10% | +13% | +9% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −15% | −18%..−13% | −16% | −14% | −16% | −14% | −17% | 🟢 |
| huge/select/element@q3978 | −22% | −25%..−18% | −19% | −24% | −23% | −21% | −22% | 🟢 |
| huge/tabs/logic | −41% | −42%..−39% | −40% | −41% | −40% | −41% | −41% | 🟢 |
| huge/tabs/translation | −23% | −25%..−21% | −24% | −22% | −23% | −23% | −23% | 🟢 |
| locales/tabs/translation | −32% | −33%..−30% | −32% | −32% | −30% | −31% | −31% | 🟢 |
| typical/edit/title-type | +12% | +7%..+17% | +13% | +12% | +12% | +8% | +14% | 🔴 |

## Counters (information)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
