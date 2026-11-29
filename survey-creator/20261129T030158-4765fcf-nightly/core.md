# survey-creator · core · 29.11.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46218464827

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 105 | = today | −6% | −12% |
| huge/edit/property | 45.4 | = today | −5% | 🟢 **−15%** |
| huge/load/json | 535 | = today | −1% | +4% |
| huge/output/dispose ᶜ | 1.11 | = today | +2% | +3% |
| huge/output/text | 104 | = today | −3% | 🟢 **−12%** |
| huge/select/element@q3978 | 127 | = today | −3% | 🟢 **−43%** |
| huge/tabs/designer | 67.9 | = today | 0% | +2% |
| huge/tabs/json | 370 | = today | −1% | −4% |
| huge/tabs/logic | 301 | = today | −2% | −5% |
| huge/tabs/preview | 811 | = today | −3% | 🟢 **−13%** |
| huge/tabs/roundtrip ᶜ | 5716 | = today | −3% | −11% |
| huge/tabs/translation | 156 | = today | +2% | 🟢 **−69%** |
| locales/load/json | 245 | = today | +2% | +5% |
| locales/tabs/translation | 94.6 | = today | −1% | 🟢 **−25%** |
| typical/edit/add-question | 85 | = today | −3% | −2% |
| typical/edit/convert@dropdown1 | 69.4 | = today | −7% | −4% |
| typical/edit/delete | 82.1 | = today | −3% | −4% |
| typical/edit/property | 32.3 | = today | −10% | +4% |
| typical/edit/undo-redo | 90.3 | = today | −1% | −5% |
| typical/load/json | 156 | = today | 0% | +1% |
| typical/select/element@checkbox1 | 79.4 | = today | −7% | +2% |
| typical/select/element@dropdown1 | 84 | = today | −6% | +1% |
| typical/select/element@matrixdynamic1 | 121 | = today | −2% | −1% |
| typical/select/element@page1 | 33.1 | = today | −1% | +4% |
| typical/select/element@panel1 | 34.7 | = today | −1% | −1% |
| typical/select/element@paneldynamic1 | 73.4 | = today | −5% | −2% |
| typical/select/element@survey | 81.4 | = today | −1% | −1% |
| typical/select/element@text1 | 90.5 | = today | −6% | −1% |
| typical/tabs/theme | 1056 | = today | −1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/property | −10% | −14%..−5% | −7% | −8% | −10% | −11% | −13% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −12% | −26%..+2% | −13% | −20% | −3% | −9% | −19% | 🔴 |
| huge/edit/property | −15% | −20%..−7% | −15% | −13% | −13% | −19% | −10% | 🟢 |
| huge/output/text | −12% | −15%..−8% | −14% | −12% | −11% | −9% | −12% | 🟢 |
| huge/select/element@q3978 | −43% | −44%..−42% | −43% | −44% | −43% | −43% | −43% | 🟢 |
| huge/tabs/preview | −13% | −17%..−11% | −14% | −14% | −17% | −12% | −13% | 🟢 |
| huge/tabs/translation | −69% | −71%..−68% | −70% | −70% | −69% | −69% | −70% | 🟢 |
| locales/tabs/translation | −25% | −27%..−24% | −25% | −27% | −25% | −25% | −26% | 🟢 |

## Counters (information)
- huge/edit/add-question (7D): expressionRuns 73 → 69 (work)
- huge/edit/add-question (30D): expressionRuns 67 → 69 (work)
- huge/edit/property (7D): expressionRuns 330 → 310 (work)
- huge/edit/property (30D): expressionRuns 300 → 310 (work)
- huge/select/element@q3978 (7D): expressionRuns 66 → 62 (work)
- huge/select/element@q3978 (30D): expressionRuns 60 → 62 (work)
- typical/edit/add-question (7D): expressionRuns 73 → 69 (work)
- typical/edit/add-question (30D): expressionRuns 67 → 69 (work)
- typical/edit/convert@dropdown1 (7D): expressionRuns 66 → 62 (work)
- typical/edit/convert@dropdown1 (30D): expressionRuns 60 → 62 (work)
- typical/edit/delete (7D): expressionRuns 66 → 62 (work)
- typical/edit/delete (30D): expressionRuns 60 → 62 (work)
- typical/edit/property (7D): expressionRuns 320 → 300 (work)
- typical/edit/property (30D): expressionRuns 290 → 300 (work)
- typical/select/element@checkbox1 (7D): expressionRuns 66 → 62 (work)
- typical/select/element@checkbox1 (30D): expressionRuns 60 → 62 (work)
- typical/select/element@dropdown1 (7D): expressionRuns 66 → 62 (work)
- typical/select/element@dropdown1 (30D): expressionRuns 60 → 62 (work)
- typical/select/element@matrixdynamic1 (7D): expressionRuns 48 → 44 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 42 → 44 (work)
- typical/select/element@paneldynamic1 (7D): expressionRuns 64 → 60 (work)
- typical/select/element@paneldynamic1 (30D): expressionRuns 56 → 60 (work)
- typical/select/element@text1 (7D): expressionRuns 64 → 60 (work)
- typical/select/element@text1 (30D): expressionRuns 58 → 60 (work)

Δ = today / build − 1.
