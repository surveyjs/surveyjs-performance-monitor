# survey-creator · react · 12.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48922741199

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 108 | +1% | +1% | −4% |
| huge/designer/expand-all | 233 | −2% | −1% | −6% |
| huge/designer/object-selector | 1512 | −1% | −1% | −1% |
| huge/edit/add-question | 109 | +1% | +1% | 🟢 **−22%** |
| huge/edit/property | 126 | +2% | +3% | −7% |
| huge/load/paint | 1006 | −1% | −1% | +3% |
| huge/select/element@q3978 | 266 | +1% | +1% | 🟢 **−37%** |
| huge/tabs/designer | 222 | +1% | 0% | −3% |
| huge/tabs/json | 872 | +1% | 0% | −1% |
| huge/tabs/logic | 1228 | 0% | 0% | +1% |
| huge/tabs/preview | 1154 | 0% | 0% | 🟢 **−11%** |
| huge/tabs/roundtrip ᶜ | 8115 | +1% | −1% | −5% |
| huge/tabs/translation | 176 | +1% | 0% | 🔴 **+25%** |
| locales/tabs/translation | 309 | 0% | 0% | +2% |
| typical/edit/add-question | 90.2 | +2% | +4% | −6% |
| typical/edit/delete | 138 | 0% | +1% | −3% |
| typical/edit/property | 67 | +1% | 0% | −14% |
| typical/edit/title-type | 69.4 | −5% | +1% | −10% |
| typical/load/paint | 304 | 0% | 0% | +2% |
| typical/select/element@matrixdynamic1 | 64.5 | −1% | +3% | +1% |
| typical/select/element@survey | 114 | −3% | −1% | −1% |
| typical/select/element@text1 | 66.7 | −1% | +2% | 0% |
| typical/tabs/theme | 641 | 0% | 0% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −22% | −26%..−18% | −20% | −23% | −24% | −22% | −20% | 🟢 |
| huge/select/element@q3978 | −37% | −40%..−35% | −39% | −38% | −36% | −36% | −38% | 🟢 |
| huge/tabs/preview | −11% | −11%..−10% | −11% | −10% | −10% | −10% | −11% | 🟢 |
| huge/tabs/translation | +25% | +18%..+33% | +26% | +21% | +26% | +31% | +22% | 🟢 |
| typical/edit/property | −14% | −27%..−3% | −12% | −22% | −14% | −9% | −21% | 🔴 |
| typical/edit/title-type | −10% | −24%..+3% | −17% | −10% | −18% | −2% | −9% | 🔴 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
