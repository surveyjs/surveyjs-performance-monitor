# survey-creator · survey-creator-js · 18.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50213910499

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 91.5 | 0% | +2% | −1% |
| huge/designer/expand-all | 202 | 0% | +1% | −8% |
| huge/designer/object-selector | 983 | +1% | 0% | 0% |
| huge/edit/add-question | 124 | +2% | +1% | 🟢 **−21%** |
| huge/edit/property | 91.3 | +1% | +3% | −11% |
| huge/load/paint | 644 | +2% | +1% | +4% |
| huge/select/element@q3978 | 288 | 0% | 0% | 🟢 **−39%** |
| huge/tabs/designer | 169 | +1% | +1% | −3% |
| huge/tabs/json | 1321 | 0% | 0% | 0% |
| huge/tabs/logic | 1001 | −3% | −2% | −1% |
| huge/tabs/preview | 594 | −1% | 0% | −4% |
| huge/tabs/roundtrip ᶜ | 9157 | 0% | −2% | +1% |
| huge/tabs/translation | 186 | −3% | 🟢 **−26%** | −3% |
| locales/tabs/translation | 164 | −1% | 🟢 **−33%** | 🟢 **−11%** |
| typical/edit/add-question | 111 | −2% | +1% | −7% |
| typical/edit/delete | 154 | +3% | +2% | −4% |
| typical/edit/property | 53.5 | 0% | +2% | −11% |
| typical/edit/title-type | 69.5 | +2% | −1% | −12% |
| typical/load/paint | 378 | 0% | 0% | +1% |
| typical/select/element@matrixdynamic1 | 78 | 0% | +2% | −3% |
| typical/select/element@survey | 80.5 | −1% | +3% | +2% |
| typical/select/element@text1 | 73.3 | 0% | −1% | −5% |
| typical/tabs/theme | 424 | +1% | −1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −26% | −33%..−17% | −30% | −27% | −27% | −24% | −19% | 🟢 |
| locales/tabs/translation | −33% | −34%..−32% | −33% | −32% | −33% | −34% | −33% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −21% | −26%..−16% | −23% | −21% | −18% | −20% | −24% | 🟢 |
| huge/edit/property | −11% | −16%..−5% | −9% | −12% | −14% | −7% | −11% | 🔴 |
| huge/select/element@q3978 | −39% | −43%..−35% | −39% | −41% | −42% | −38% | −37% | 🟢 |
| locales/tabs/translation | −11% | −15%..−9% | −13% | −10% | −12% | −13% | −11% | 🟢 |
| typical/edit/title-type | −12% | −19%..−6% | −10% | −10% | −13% | −18% | −13% | 🔴 |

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
