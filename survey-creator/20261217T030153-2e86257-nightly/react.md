# survey-creator · react · 17.12.2026 03:01 UTC

> not run (worker failed): survey-creator-js huge/designer/collapse-all https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49964121621/job/154009393505 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49964121621

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 114 | +1% | −1% | −3% |
| huge/designer/expand-all | 205 | +3% | −1% | −6% |
| huge/designer/object-selector | 2371 | 0% | +1% | 0% |
| huge/edit/add-question | 139 | +2% | 0% | 🟢 **−14%** |
| huge/edit/property | 81.6 | +1% | −1% | −7% |
| huge/load/paint | 778 | −1% | −3% | +3% |
| huge/select/element@q3978 | 271 | +2% | +3% | 🟢 **−36%** |
| huge/tabs/designer | 154 | +3% | −1% | −1% |
| huge/tabs/json | 1507 | 0% | 0% | 0% |
| huge/tabs/logic | 1286 | +1% | 0% | +1% |
| huge/tabs/preview | 847 | 0% | 0% | −8% |
| huge/tabs/roundtrip ᶜ | 8086 | 0% | 0% | −4% |
| huge/tabs/translation | 162 | 0% | 🟢 **−16%** | −7% |
| locales/tabs/translation | 186 | 0% | 🟢 **−24%** | 🟢 **−22%** |
| typical/edit/add-question | 146 | 0% | +1% | −7% |
| typical/edit/delete | 134 | +1% | +3% | 0% |
| typical/edit/property | 93.2 | +2% | 0% | −10% |
| typical/edit/title-type | 57.1 | −1% | +3% | −12% |
| typical/load/paint | 281 | +1% | +1% | +2% |
| typical/select/element@matrixdynamic1 | 70.1 | −1% | 0% | 0% |
| typical/select/element@survey | 110 | +2% | +1% | +2% |
| typical/select/element@text1 | 76.8 | 0% | +1% | 0% |
| typical/tabs/theme | 419 | +1% | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −16% | −27%..−6% | −14% | −25% | −14% | −18% | −13% | 🟢 |
| locales/tabs/translation | −24% | −28%..−20% | −26% | −24% | −27% | −21% | −25% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −14% | −20%..−8% | −17% | −10% | −18% | −13% | −13% | 🟢 |
| huge/select/element@q3978 | −36% | −42%..−31% | −38% | −33% | −39% | −34% | −37% | 🟢 |
| locales/tabs/translation | −22% | −28%..−15% | −22% | −25% | −19% | −24% | −18% | 🟢 |
| typical/edit/property | −10% | −30%..+17% | +12% | −19% | −13% | −12% | −11% | 🔴 |
| typical/edit/title-type | −12% | −18%..−10% | −17% | −13% | −13% | −13% | −12% | 🔴 |

## Counters (information)
- huge/load/paint (1D): expressionRuns 48 → 52 (work)
- huge/load/paint (7D): expressionRuns 48 → 52 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (7D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (1D): expressionRuns 51 → 55 (work)
- typical/load/paint (7D): expressionRuns 51 → 55 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@survey (1D): expressionRuns 48 → 52 (work)
- typical/select/element@survey (7D): expressionRuns 48 → 52 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
