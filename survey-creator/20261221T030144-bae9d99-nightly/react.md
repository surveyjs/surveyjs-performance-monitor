# survey-creator · react · 21.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50718220823

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 104 | 0% | 0% | −2% |
| huge/designer/expand-all | 267 | +1% | −1% | −8% |
| huge/designer/object-selector | 2062 | 0% | +2% | 0% |
| huge/edit/add-question | 117 | −1% | 0% | 🟢 **−15%** |
| huge/edit/property | 90 | +7% | +5% | −5% |
| huge/load/paint | 1056 | 0% | +2% | +1% |
| huge/select/element@q3978 | 288 | +2% | +2% | 🟢 **−27%** |
| huge/tabs/designer | 164 | −1% | +5% | +1% |
| huge/tabs/json | 857 | 0% | 0% | 0% |
| huge/tabs/logic | 863 | 0% | −3% | −5% |
| huge/tabs/preview | 661 | 0% | 0% | −2% |
| huge/tabs/roundtrip ᶜ | 6829 | 0% | +1% | −4% |
| huge/tabs/translation | 139 | +1% | 🟢 **−22%** | −5% |
| locales/tabs/translation | 259 | −5% | 🟢 **−34%** | 🟢 **−22%** |
| typical/edit/add-question | 79.1 | −2% | +1% | −1% |
| typical/edit/delete | 135 | 0% | +3% | −3% |
| typical/edit/property | 82.1 | +6% | 0% | −5% |
| typical/edit/title-type | 65.2 | −2% | +6% | −3% |
| typical/load/paint | 298 | +2% | 0% | 0% |
| typical/select/element@matrixdynamic1 | 87.1 | 0% | +1% | −4% |
| typical/select/element@survey | 72.4 | +1% | +2% | +3% |
| typical/select/element@text1 | 67.2 | +1% | +2% | −1% |
| typical/tabs/theme | 636 | +1% | +1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −22% | −31%..−8% | −21% | −23% | −24% | −23% | −10% | 🟢 |
| locales/tabs/translation | −34% | −38%..−27% | −34% | −33% | −28% | −33% | −34% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −15% | −18%..−13% | −16% | −15% | −16% | −14% | −16% | 🟢 |
| huge/select/element@q3978 | −27% | −30%..−22% | −28% | −25% | −27% | −27% | −24% | 🟢 |
| locales/tabs/translation | −22% | −26%..−13% | −15% | −22% | −16% | −21% | −22% | 🟢 |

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
