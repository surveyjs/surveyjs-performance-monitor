# survey-creator · react · 19.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50435078368

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 116 | 0% | +1% | +1% |
| huge/designer/expand-all | 247 | 0% | −1% | −8% |
| huge/designer/object-selector | 1994 | 0% | 0% | 0% |
| huge/edit/add-question | 156 | +3% | 0% | 🟢 **−17%** |
| huge/edit/property | 86.5 | −2% | +1% | −8% |
| huge/load/paint | 769 | 0% | +3% | +2% |
| huge/select/element@q3978 | 286 | 0% | −1% | 🟢 **−27%** |
| huge/tabs/designer | 176 | −1% | 0% | −3% |
| huge/tabs/json | 1176 | 0% | 0% | 0% |
| huge/tabs/logic | 903 | −4% | −3% | −2% |
| huge/tabs/preview | 601 | −1% | 0% | −2% |
| huge/tabs/roundtrip ᶜ | 8839 | 0% | 0% | −3% |
| huge/tabs/translation | 199 | +1% | 🟢 **−15%** | 🟢 **−10%** |
| locales/tabs/translation | 197 | 0% | 🟢 **−26%** | 🟢 **−22%** |
| typical/edit/add-question | 141 | +5% | +3% | −8% |
| typical/edit/delete | 86.3 | 0% | +2% | −4% |
| typical/edit/property | 85.2 | +2% | −2% | −14% |
| typical/edit/title-type | 103 | +2% | +3% | 🟢 **−15%** |
| typical/load/paint | 274 | +1% | +1% | +3% |
| typical/select/element@matrixdynamic1 | 107 | 0% | 0% | −2% |
| typical/select/element@survey | 83.4 | +1% | +1% | +4% |
| typical/select/element@text1 | 66.1 | 0% | +1% | −1% |
| typical/tabs/theme | 427 | +1% | +1% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −15% | −17%..−13% | −14% | −17% | −15% | −16% | −15% | 🟢 |
| locales/tabs/translation | −26% | −36%..−16% | −34% | −26% | −22% | −25% | −23% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −17% | −26%..−10% | −16% | −25% | −16% | −15% | −18% | 🟢 |
| huge/select/element@q3978 | −27% | −31%..−21% | −26% | −22% | −27% | −26% | −28% | 🟢 |
| huge/tabs/translation | −10% | −12%..−7% | −9% | −9% | −11% | −8% | −11% | 🟢 |
| locales/tabs/translation | −22% | −26%..−17% | −25% | −22% | −19% | −21% | −21% | 🟢 |
| typical/edit/property | −14% | −21%..−7% | −17% | −11% | −15% | −18% | −11% | 🔴 |
| typical/edit/title-type | −15% | −18%..−10% | −16% | −12% | −16% | −13% | −14% | 🟢 |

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
