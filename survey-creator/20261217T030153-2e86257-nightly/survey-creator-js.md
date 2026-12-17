# survey-creator · survey-creator-js · 17.12.2026 03:01 UTC

> not run (worker failed): survey-creator-js huge/designer/collapse-all https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49964121621/job/154009393505 · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49964121621

- today — incomplete: 1 unrun (worker failed)
- 1D — incomplete: 1 unrun (worker failed)
- 7D — incomplete: 1 unrun (worker failed)
- 30D — incomplete: 1 unrun (worker failed)

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | n/a | not run | not run | not run |
| huge/designer/expand-all | 308 | 0% | +2% | −7% |
| huge/designer/object-selector | 759 | +1% | +1% | −1% |
| huge/edit/add-question | 123 | −2% | +2% | 🟢 **−20%** |
| huge/edit/property | 133 | +1% | 0% | 🟢 **−12%** |
| huge/load/paint | 527 | +1% | 0% | +4% |
| huge/select/element@q3978 | 260 | −1% | +2% | 🟢 **−39%** |
| huge/tabs/designer | 183 | +3% | +3% | 0% |
| huge/tabs/json | 852 | 0% | 0% | 0% |
| huge/tabs/logic | 922 | 0% | 0% | −1% |
| huge/tabs/preview | 1151 | 0% | 0% | −9% |
| huge/tabs/roundtrip ᶜ | 7636 | +4% | +2% | −4% |
| huge/tabs/translation | 183 | 0% | 🟢 **−25%** | −3% |
| locales/tabs/translation | 164 | −1% | 🟢 **−33%** | 🟢 **−13%** |
| typical/edit/add-question | 135 | −1% | +1% | −6% |
| typical/edit/delete | 99.6 | 0% | −1% | −2% |
| typical/edit/property | 47.8 | −7% | +3% | −12% |
| typical/edit/title-type | 106 | −2% | +8% | −17% |
| typical/load/paint | 482 | +1% | +1% | +1% |
| typical/select/element@matrixdynamic1 | 73.8 | 0% | +2% | −2% |
| typical/select/element@survey | 101 | −2% | +3% | 0% |
| typical/select/element@text1 | 76.2 | +1% | +3% | 0% |
| typical/tabs/theme | 416 | 0% | −1% | −1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/tabs/translation | −25% | −26%..−23% | −25% | −24% | −24% | −23% | −25% | 🟢 |
| locales/tabs/translation | −33% | −36%..−29% | −34% | −32% | −30% | −34% | −34% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −20% | −25%..−18% | −20% | −21% | −20% | −24% | −21% | 🟢 |
| huge/edit/property | −12% | −15%..−8% | −12% | −10% | −14% | −10% | −12% | 🟢 |
| huge/select/element@q3978 | −39% | −41%..−37% | −39% | −40% | −38% | −37% | −39% | 🟢 |
| locales/tabs/translation | −13% | −14%..−11% | −13% | −12% | −14% | −12% | −14% | 🟢 |
| typical/edit/title-type | −17% | −35%..−3% | −20% | −31% | −23% | −14% | −11% | 🔴 |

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
