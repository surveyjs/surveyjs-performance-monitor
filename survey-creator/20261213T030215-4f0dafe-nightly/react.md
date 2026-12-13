# survey-creator · react · 13.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49059409288

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 99.7 | = today | +1% | −1% |
| huge/designer/expand-all | 270 | = today | +1% | −8% |
| huge/designer/object-selector | 2061 | = today | +1% | 0% |
| huge/edit/add-question | 105 | = today | +1% | 🟢 **−19%** |
| huge/edit/property | 88.3 | = today | 0% | −8% |
| huge/load/paint | 538 | = today | −1% | +2% |
| huge/select/element@q3978 | 287 | = today | −1% | 🟢 **−39%** |
| huge/tabs/designer | 172 | = today | −2% | −2% |
| huge/tabs/json | 1522 | = today | +1% | 0% |
| huge/tabs/logic | 1021 | = today | −1% | +3% |
| huge/tabs/preview | 1153 | = today | 0% | 🟢 **−11%** |
| huge/tabs/roundtrip ᶜ | 5540 | = today | 0% | −7% |
| huge/tabs/translation | 165 | = today | +3% | +10% |
| locales/tabs/translation | 316 | = today | +1% | +4% |
| typical/edit/add-question | 110 | = today | −1% | 0% |
| typical/edit/delete | 83 | = today | +1% | −3% |
| typical/edit/property | 54.6 | = today | −3% | −11% |
| typical/edit/title-type | 51.9 | = today | +2% | −15% |
| typical/load/paint | 345 | = today | 0% | +4% |
| typical/select/element@matrixdynamic1 | 83.8 | = today | 0% | −1% |
| typical/select/element@survey | 72.1 | = today | 0% | −1% |
| typical/select/element@text1 | 107 | = today | −1% | −1% |
| typical/tabs/theme | 449 | = today | +3% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −19% | −23%..−14% | −17% | −17% | −19% | −22% | −18% | 🟢 |
| huge/select/element@q3978 | −39% | −41%..−35% | −38% | −41% | −37% | −38% | −38% | 🟢 |
| huge/tabs/preview | −11% | −11%..−10% | −11% | −11% | −10% | −11% | −11% | 🟢 |
| huge/tabs/translation | +10% | −3%..+33% | +14% | +7% | +29% | +9% | +10% | 🔴 |
| typical/edit/title-type | −15% | −20%..−9% | −10% | −14% | −16% | −17% | −14% | 🔴 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
