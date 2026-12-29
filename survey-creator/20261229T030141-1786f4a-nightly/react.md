# survey-creator · react · 29.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52437647953

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 106 | +2% | −1% | +3% |
| huge/designer/expand-all | 283 | 0% | +1% | +3% |
| huge/designer/object-selector | 1997 | −1% | +2% | +2% |
| huge/edit/add-question | 152 | 0% | +1% | 🟢 **−16%** |
| huge/edit/property | 88.1 | +1% | +1% | +2% |
| huge/load/paint | 1061 | −2% | +5% | +9% |
| huge/select/element@q3978 | 300 | −1% | −1% | 🟢 **−24%** |
| huge/tabs/designer | 226 | 0% | 0% | +2% |
| huge/tabs/json | 843 | 0% | 0% | 0% |
| huge/tabs/logic | 898 | −1% | +1% | 🟢 **−39%** |
| huge/tabs/preview | 612 | 0% | −1% | +1% |
| huge/tabs/roundtrip ᶜ | 7175 | +1% | +2% | −19% |
| huge/tabs/translation | 139 | −1% | +5% | 🟢 **−19%** |
| locales/tabs/translation | 188 | −1% | +2% | 🟢 **−23%** |
| typical/edit/add-question | 79.4 | +1% | +3% | −8% |
| typical/edit/delete | 76.3 | 0% | −1% | +6% |
| typical/edit/property | 75.9 | −10% | −5% | +2% |
| typical/edit/title-type | 86.6 | −1% | +6% | +13% |
| typical/load/paint | 300 | +1% | +2% | +3% |
| typical/select/element@matrixdynamic1 | 70.7 | −2% | +1% | +4% |
| typical/select/element@survey | 88.1 | −1% | +3% | +3% |
| typical/select/element@text1 | 63.9 | 0% | 0% | +2% |
| typical/tabs/theme | 443 | −4% | 0% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −16% | −22%..−9% | −19% | −17% | −15% | −11% | −18% | 🟢 |
| huge/select/element@q3978 | −24% | −27%..−21% | −25% | −24% | −25% | −22% | −25% | 🟢 |
| huge/tabs/logic | −39% | −40%..−38% | −39% | −39% | −39% | −38% | −39% | 🟢 |
| huge/tabs/translation | −19% | −22%..−17% | −19% | −18% | −20% | −21% | −20% | 🟢 |
| locales/tabs/translation | −23% | −36%..−13% | −23% | −23% | −22% | −22% | −34% | 🟢 |
| typical/edit/title-type | +13% | +4%..+19% | +14% | +8% | +10% | +16% | +9% | 🔴 |

## Counters (information)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
