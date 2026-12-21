# survey-creator · survey-creator-js · 21.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50718220823

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 99.8 | −1% | +1% | −1% |
| huge/designer/expand-all | 209 | 0% | 0% | −8% |
| huge/designer/object-selector | 1042 | +1% | −1% | +1% |
| huge/edit/add-question | 104 | −1% | +2% | 🟢 **−16%** |
| huge/edit/property | 86.3 | +1% | 0% | −4% |
| huge/load/paint | 768 | −2% | +1% | +2% |
| huge/select/element@q3978 | 323 | +5% | +2% | 🟢 **−24%** |
| huge/tabs/designer | 162 | +2% | 0% | +1% |
| huge/tabs/json | 1160 | +2% | +1% | −1% |
| huge/tabs/logic | 1731 | 0% | −2% | −3% |
| huge/tabs/preview | 727 | +1% | +1% | −2% |
| huge/tabs/roundtrip ᶜ | 5624 | +1% | +1% | −4% |
| huge/tabs/translation | 176 | 0% | 🟢 **−26%** | −6% |
| locales/tabs/translation | 294 | 0% | 🟢 **−32%** | 🟢 **−13%** |
| typical/edit/add-question | 143 | 0% | +3% | −2% |
| typical/edit/delete | 123 | +2% | +1% | −3% |
| typical/edit/property | 72.4 | −1% | +3% | −10% |
| typical/edit/title-type | 88.3 | 0% | +2% | −3% |
| typical/load/paint | 330 | +1% | 0% | +2% |
| typical/select/element@matrixdynamic1 | 113 | 0% | +3% | −4% |
| typical/select/element@survey | 97.4 | −4% | +4% | +3% |
| typical/select/element@text1 | 70.7 | −1% | 0% | −4% |
| typical/tabs/theme | 375 | −2% | −1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −26% | −28%..−23% | −26% | −26% | −26% | −24% | −25% | 🟢 |
| locales/tabs/translation | −32% | −35%..−29% | −34% | −31% | −31% | −32% | −30% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −16% | −19%..−14% | −19% | −16% | −16% | −17% | −16% | 🟢 |
| huge/select/element@q3978 | −24% | −25%..−23% | −25% | −24% | −23% | −23% | −24% | 🟢 |
| locales/tabs/translation | −13% | −18%..−10% | −13% | −13% | −17% | −14% | −13% | 🟢 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/edit/property (30D): expressionRuns 594 → 558 (work)
- huge/load/paint (7D): expressionRuns 48 → 52 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (7D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/add-question (30D): expressionRuns 73 → 69 (work)
- typical/edit/delete (30D): expressionRuns 66 → 62 (work)
- typical/edit/property (30D): expressionRuns 576 → 540 (work)
- typical/edit/title-type (30D): expressionRuns 256 → 240 (work)
- typical/load/paint (7D): expressionRuns 51 → 55 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/select/element@survey (7D): expressionRuns 48 → 52 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/select/element@text1 (30D): expressionRuns 64 → 60 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
