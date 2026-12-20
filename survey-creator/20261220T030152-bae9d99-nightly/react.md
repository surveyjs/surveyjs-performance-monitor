# survey-creator · react · 20.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50573367520

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 86.9 | +1% | +3% | −4% |
| huge/designer/expand-all | 232 | −1% | +1% | −6% |
| huge/designer/object-selector | 1582 | −1% | +1% | 0% |
| huge/edit/add-question | 107 | 0% | −2% | 🟢 **−21%** |
| huge/edit/property | 131 | −5% | −4% | −1% |
| huge/load/paint | 851 | 0% | 0% | +1% |
| huge/select/element@q3978 | 267 | +2% | −4% | 🟢 **−27%** |
| huge/tabs/designer | 139 | +1% | −1% | −4% |
| huge/tabs/json | 1458 | +1% | 0% | +1% |
| huge/tabs/logic | 1245 | 0% | −1% | −2% |
| huge/tabs/preview | 596 | 0% | 0% | −4% |
| huge/tabs/roundtrip ᶜ | 5437 | 0% | +1% | −5% |
| huge/tabs/translation | 221 | +1% | 🟢 **−25%** | −4% |
| locales/tabs/translation | 186 | 0% | 🟢 **−35%** | 🟢 **−23%** |
| typical/edit/add-question | 85.4 | 0% | +2% | −4% |
| typical/edit/delete | 135 | 0% | +3% | −3% |
| typical/edit/property | 90.2 | +3% | 0% | −4% |
| typical/edit/title-type | 81.5 | +2% | 0% | −4% |
| typical/load/paint | 378 | 0% | 0% | +3% |
| typical/select/element@matrixdynamic1 | 77.3 | 0% | 0% | −5% |
| typical/select/element@survey | 66.5 | 0% | +2% | +3% |
| typical/select/element@text1 | 62.2 | −3% | +3% | −6% |
| typical/tabs/theme | 407 | 0% | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −25% | −29%..−18% | −26% | −21% | −21% | −26% | −26% | 🟢 |
| locales/tabs/translation | −35% | −43%..−15% | −23% | −35% | −35% | −34% | −22% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −21% | −30%..−9% | −12% | −21% | −24% | −17% | −25% | 🟢 |
| huge/select/element@q3978 | −27% | −33%..−23% | −27% | −28% | −24% | −30% | −31% | 🟢 |
| locales/tabs/translation | −23% | −24%..−21% | −22% | −22% | −23% | −23% | −24% | 🟢 |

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
