# survey-creator · react · 15.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49451710475

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 105 | 0% | −1% | −3% |
| huge/designer/expand-all | 297 | −1% | 0% | −7% |
| huge/designer/object-selector | 2314 | +1% | +1% | 0% |
| huge/edit/add-question | 105 | 0% | −1% | 🟢 **−19%** |
| huge/edit/property | 87.2 | +3% | +3% | −8% |
| huge/load/paint | 527 | +1% | 0% | +1% |
| huge/select/element@q3978 | 270 | 0% | +1% | 🟢 **−37%** |
| huge/tabs/designer | 141 | −2% | −1% | −1% |
| huge/tabs/json | 867 | −1% | 0% | −1% |
| huge/tabs/logic | 879 | +1% | 0% | 0% |
| huge/tabs/preview | 587 | +1% | 0% | 🟢 **−13%** |
| huge/tabs/roundtrip ᶜ | 5453 | +2% | 0% | −4% |
| huge/tabs/translation | 133 | 🟢 **−23%** | 🟢 **−26%** | −7% |
| locales/tabs/translation | 168 | 🟢 **−28%** | 🟢 **−28%** | 🟢 **−13%** |
| typical/edit/add-question | 89 | 0% | +1% | −2% |
| typical/edit/delete | 146 | +4% | +1% | −2% |
| typical/edit/property | 55.3 | +1% | −2% | −12% |
| typical/edit/title-type | 64 | +2% | +1% | −8% |
| typical/load/paint | 352 | 0% | −1% | +4% |
| typical/select/element@matrixdynamic1 | 67.5 | +1% | +3% | −4% |
| typical/select/element@survey | 84.2 | 0% | +2% | −3% |
| typical/select/element@text1 | 94 | 0% | 0% | 0% |
| typical/tabs/theme | 665 | 0% | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −23% | −27%..−19% | −21% | −21% | −23% | −26% | −24% | 🟢 |
| locales/tabs/translation | −28% | −31%..−24% | −25% | −29% | −28% | −30% | −27% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −26% | −28%..−21% | −25% | −23% | −25% | −28% | −25% | 🟢 |
| locales/tabs/translation | −28% | −30%..−27% | −29% | −28% | −28% | −29% | −28% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −19% | −25%..−12% | −18% | −13% | −20% | −20% | −21% | 🟢 |
| huge/select/element@q3978 | −37% | −39%..−35% | −38% | −36% | −36% | −37% | −37% | 🟢 |
| huge/tabs/preview | −13% | −16%..−9% | −11% | −13% | −13% | −10% | −15% | 🟢 |
| locales/tabs/translation | −13% | −15%..−9% | −10% | −13% | −14% | −13% | −12% | 🟢 |

## Counters (information)
- huge/tabs/translation (1D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (1D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (7D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
