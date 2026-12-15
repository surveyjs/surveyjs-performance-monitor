# survey-creator · survey-creator-js · 15.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49451710475

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 112 | +1% | 0% | 0% |
| huge/designer/expand-all | 225 | +3% | 0% | −10% |
| huge/designer/object-selector | 767 | 0% | +1% | −2% |
| huge/edit/add-question | 143 | 0% | −2% | 🟢 **−17%** |
| huge/edit/property | 83.9 | +2% | +2% | −8% |
| huge/load/paint | 557 | 0% | −2% | +4% |
| huge/select/element@q3978 | 326 | +1% | +3% | 🟢 **−38%** |
| huge/tabs/designer | 263 | +1% | 0% | −2% |
| huge/tabs/json | 835 | +1% | +1% | 0% |
| huge/tabs/logic | 945 | 0% | 0% | −2% |
| huge/tabs/preview | 1132 | 0% | +1% | 🟢 **−12%** |
| huge/tabs/roundtrip ᶜ | 5809 | +1% | −1% | −6% |
| huge/tabs/translation | 133 | 🟢 **−26%** | 🟢 **−25%** | −6% |
| locales/tabs/translation | 162 | 🟢 **−33%** | 🟢 **−32%** | 🟢 **−13%** |
| typical/edit/add-question | 107 | −1% | +3% | −6% |
| typical/edit/delete | 116 | 0% | +2% | −4% |
| typical/edit/property | 55 | +2% | +1% | −11% |
| typical/edit/title-type | 59.6 | 0% | +2% | −10% |
| typical/load/paint | 355 | 0% | 0% | 0% |
| typical/select/element@matrixdynamic1 | 76.9 | +1% | +1% | −1% |
| typical/select/element@survey | 78.1 | −2% | −1% | +3% |
| typical/select/element@text1 | 77.8 | +4% | +2% | +1% |
| typical/tabs/theme | 416 | +1% | +1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −26% | −34%..−20% | −24% | −33% | −27% | −26% | −25% | 🟢 |
| locales/tabs/translation | −33% | −35%..−32% | −35% | −33% | −33% | −33% | −34% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −25% | −35%..−15% | −30% | −23% | −27% | −28% | −18% | 🟢 |
| locales/tabs/translation | −32% | −36%..−30% | −35% | −34% | −32% | −31% | −32% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −17% | −19%..−15% | −18% | −16% | −19% | −16% | −17% | 🟢 |
| huge/select/element@q3978 | −38% | −40%..−34% | −39% | −37% | −37% | −35% | −38% | 🟢 |
| huge/tabs/preview | −12% | −12%..−12% | −12% | −12% | −12% | −12% | −12% | 🟢 |
| locales/tabs/translation | −13% | −15%..−11% | −14% | −13% | −12% | −12% | −14% | 🟢 |
| typical/edit/property | −11% | −28%..+3% | −15% | −4% | −19% | −22% | −8% | 🔴 |

## Counters (information)
- huge/tabs/translation (1D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (1D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (7D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
