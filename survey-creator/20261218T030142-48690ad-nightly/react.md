# survey-creator · react · 18.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50213910499

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 94.5 | −1% | 0% | −4% |
| huge/designer/expand-all | 290 | 0% | 0% | −8% |
| huge/designer/object-selector | 1353 | +1% | +1% | 0% |
| huge/edit/add-question | 104 | 0% | 0% | 🟢 **−21%** |
| huge/edit/property | 140 | +2% | −2% | −5% |
| huge/load/paint | 583 | +4% | −1% | +3% |
| huge/select/element@q3978 | 272 | +1% | +2% | 🟢 **−36%** |
| huge/tabs/designer | 145 | +3% | 0% | −5% |
| huge/tabs/json | 862 | +1% | −1% | −1% |
| huge/tabs/logic | 871 | 0% | −1% | 0% |
| huge/tabs/preview | 1150 | 0% | 0% | −4% |
| huge/tabs/roundtrip ᶜ | 5365 | 0% | +1% | −3% |
| huge/tabs/translation | 130 | +3% | 🟢 **−23%** | −5% |
| locales/tabs/translation | 196 | −1% | 🟢 **−23%** | 🟢 **−21%** |
| typical/edit/add-question | 140 | −2% | +4% | −7% |
| typical/edit/delete | 76.4 | 0% | +3% | −4% |
| typical/edit/property | 57.7 | −9% | −1% | 🟢 **−12%** |
| typical/edit/title-type | 110 | −2% | +5% | −15% |
| typical/load/paint | 463 | +1% | +1% | +2% |
| typical/select/element@matrixdynamic1 | 70.2 | 0% | +1% | −2% |
| typical/select/element@survey | 109 | 0% | +1% | +1% |
| typical/select/element@text1 | 65.2 | +1% | +2% | 0% |
| typical/tabs/theme | 523 | 0% | −1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −23% | −28%..−20% | −22% | −25% | −27% | −22% | −25% | 🟢 |
| locales/tabs/translation | −23% | −25%..−21% | −24% | −22% | −22% | −25% | −23% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −21% | −26%..−17% | −23% | −24% | −19% | −22% | −19% | 🟢 |
| huge/select/element@q3978 | −36% | −38%..−33% | −35% | −35% | −36% | −38% | −36% | 🟢 |
| locales/tabs/translation | −21% | −27%..−16% | −26% | −19% | −20% | −20% | −22% | 🟢 |
| typical/edit/property | −12% | −21%..−12% | −13% | −17% | −17% | −19% | −15% | 🟢 |
| typical/edit/title-type | −15% | −38%..+9% | −3% | −12% | −22% | −33% | −17% | 🔴 |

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
