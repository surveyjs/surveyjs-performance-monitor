# survey-creator · react · 14.12.2026 03:02 UTC

> not run (worker failed): react typical/edit/title-type https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49202505944/job/151365643339 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49202505944

- today — incomplete: 1 unrun (worker failed)
- 7D — incomplete: 1 unrun (worker failed)
- 30D — incomplete: 1 unrun (worker failed)

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 131 | = today | +2% | −2% |
| huge/designer/expand-all | 209 | = today | −1% | 🟢 **−10%** |
| huge/designer/object-selector | 2383 | = today | 0% | 0% |
| huge/edit/add-question | 96.8 | = today | +1% | 🟢 **−17%** |
| huge/edit/property | 83.9 | = today | +1% | −9% |
| huge/load/paint | 670 | = today | 0% | +4% |
| huge/select/element@q3978 | 265 | = today | +1% | 🟢 **−37%** |
| huge/tabs/designer | 151 | = today | −1% | −6% |
| huge/tabs/json | 881 | = today | +1% | −1% |
| huge/tabs/logic | 1649 | = today | 0% | +1% |
| huge/tabs/preview | 695 | = today | −1% | 🟢 **−12%** |
| huge/tabs/roundtrip ᶜ | 7008 | = today | 0% | −4% |
| huge/tabs/translation | 197 | = today | −1% | 🔴 **+11%** |
| locales/tabs/translation | 224 | = today | +1% | 🔴 **+22%** |
| typical/edit/add-question | 133 | = today | 0% | −6% |
| typical/edit/delete | 92.1 | = today | +1% | −2% |
| typical/edit/property | 55 | = today | 0% | −12% |
| typical/edit/title-type | n/a | = today | not run | not run |
| typical/load/paint | 476 | = today | 0% | +1% |
| typical/select/element@matrixdynamic1 | 70.3 | = today | +2% | −2% |
| typical/select/element@survey | 109 | = today | +2% | 0% |
| typical/select/element@text1 | 82.8 | = today | +3% | +1% |
| typical/tabs/theme | 366 | = today | −3% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/designer/expand-all | −10% | −13%..−8% | −12% | −9% | −10% | −11% | −10% | 🟢 |
| huge/edit/add-question | −17% | −22%..−13% | −15% | −17% | −20% | −19% | −16% | 🟢 |
| huge/select/element@q3978 | −37% | −41%..−33% | −36% | −39% | −34% | −37% | −39% | 🟢 |
| huge/tabs/preview | −12% | −18%..−3% | −9% | −10% | −16% | −6% | −11% | 🟢 |
| huge/tabs/translation | +11% | +11%..+13% | +13% | +12% | +12% | +12% | +12% | 🟢 |
| locales/tabs/translation | +22% | +18%..+25% | +24% | +21% | +22% | +19% | +21% | 🟢 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
