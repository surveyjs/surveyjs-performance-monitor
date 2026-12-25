# survey-creator · survey-creator-js · 25.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51713689395

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 120 | 0% | +2% | −1% |
| huge/designer/expand-all | 240 | −3% | +3% | −4% |
| huge/designer/object-selector | 874 | +6% | +5% | +4% |
| huge/edit/add-question | 142 | −1% | 0% | 🟢 **−15%** |
| huge/edit/property | 150 | 0% | −1% | +2% |
| huge/load/paint | 790 | +6% | +7% | +7% |
| huge/select/element@q3978 | 317 | +3% | −2% | 🟢 **−25%** |
| huge/tabs/designer | 169 | −1% | 0% | 0% |
| huge/tabs/json | 1428 | 0% | 0% | −1% |
| huge/tabs/logic | 935 | +1% | −2% | −5% |
| huge/tabs/preview | 747 | +1% | +2% | 0% |
| huge/tabs/roundtrip ᶜ | 5507 | 0% | 0% | +1% |
| huge/tabs/translation | 237 | −2% | −1% | −3% |
| locales/tabs/translation | 211 | 0% | −2% | 🟢 **−14%** |
| typical/edit/add-question | 109 | +2% | +2% | 0% |
| typical/edit/delete | 146 | 0% | +2% | −2% |
| typical/edit/property | 46.9 | +1% | +4% | −6% |
| typical/edit/title-type | 79.5 | −1% | +7% | +6% |
| typical/load/paint | 308 | 0% | +4% | +2% |
| typical/select/element@matrixdynamic1 | 89.6 | −4% | +4% | +2% |
| typical/select/element@survey | 125 | 0% | +2% | +4% |
| typical/select/element@text1 | 76.5 | +1% | +4% | 0% |
| typical/tabs/theme | 412 | 0% | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −15% | −18%..−11% | −15% | −17% | −12% | −15% | −15% | 🟢 |
| huge/select/element@q3978 | −25% | −27%..−21% | −25% | −23% | −21% | −25% | −25% | 🟢 |
| locales/tabs/translation | −14% | −15%..−14% | −14% | −15% | −14% | −14% | −15% | 🟢 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/edit/property (30D): expressionRuns 594 → 558 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/add-question (30D): expressionRuns 73 → 69 (work)
- typical/edit/delete (30D): expressionRuns 66 → 62 (work)
- typical/edit/property (30D): expressionRuns 576 → 540 (work)
- typical/edit/title-type (30D): expressionRuns 256 → 240 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/select/element@text1 (30D): expressionRuns 64 → 60 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
