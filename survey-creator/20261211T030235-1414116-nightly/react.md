# survey-creator · react · 11.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48702772391

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 112 | +2% | +5% | −4% |
| huge/designer/expand-all | 227 | 0% | −1% | −8% |
| huge/designer/object-selector | 1659 | +1% | +2% | +1% |
| huge/edit/add-question | 155 | 0% | +1% | 🟢 **−18%** |
| huge/edit/property | 147 | +1% | +2% | −2% |
| huge/load/paint | 1051 | +1% | 0% | +3% |
| huge/select/element@q3978 | 269 | +3% | 0% | 🟢 **−36%** |
| huge/tabs/designer | 227 | +1% | +1% | −3% |
| huge/tabs/json | 1150 | 0% | 0% | −1% |
| huge/tabs/logic | 865 | 0% | −7% | 0% |
| huge/tabs/preview | 1039 | 0% | 0% | 🟢 **−10%** |
| huge/tabs/roundtrip ᶜ | 5480 | 0% | 0% | −6% |
| huge/tabs/translation | 285 | +1% | 0% | 🔴 **+25%** |
| locales/tabs/translation | 250 | −6% | −13% | +3% |
| typical/edit/add-question | 109 | +2% | +1% | +1% |
| typical/edit/delete | 99 | −1% | +1% | −3% |
| typical/edit/property | 62.3 | −2% | +1% | −11% |
| typical/edit/title-type | 112 | +7% | −3% | −11% |
| typical/load/paint | 296 | −4% | +3% | +3% |
| typical/select/element@matrixdynamic1 | 69.8 | 0% | −1% | 0% |
| typical/select/element@survey | 111 | +1% | +3% | +2% |
| typical/select/element@text1 | 68 | −1% | +1% | 0% |
| typical/tabs/theme | 500 | −1% | −2% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| locales/tabs/translation | −6% | −24%..+9% | −15% | −15% | −2% | +1% | −14% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −18% | −21%..−14% | −18% | −20% | −16% | −19% | −16% | 🟢 |
| huge/select/element@q3978 | −36% | −38%..−33% | −34% | −37% | −35% | −37% | −36% | 🟢 |
| huge/tabs/preview | −10% | −12%..−9% | −11% | −10% | −10% | −11% | −11% | 🟢 |
| huge/tabs/translation | +25% | +10%..+35% | +23% | +24% | +25% | +25% | +12% | 🟢 |

## Counters (information)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
