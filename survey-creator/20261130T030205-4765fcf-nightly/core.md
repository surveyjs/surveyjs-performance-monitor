# survey-creator · core · 30.11.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46344473543

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 107 | −1% | −8% | 🟢 **−13%** |
| huge/edit/property | 35.4 | +1% | −6% | 🟢 **−16%** |
| huge/load/json | 644 | +1% | −4% | +2% |
| huge/output/dispose ᶜ | 0.67 | +2% | 0% | +1% |
| huge/output/text | 172 | +1% | −1% | 🟢 **−14%** |
| huge/select/element@q3978 | 161 | −1% | −4% | 🟢 **−43%** |
| huge/tabs/designer | 60.7 | −4% | +2% | 0% |
| huge/tabs/json | 363 | −2% | −2% | −4% |
| huge/tabs/logic | 312 | −3% | −1% | −6% |
| huge/tabs/preview | 978 | 0% | −4% | 🟢 **−13%** |
| huge/tabs/roundtrip ᶜ | 4307 | 0% | −2% | −11% |
| huge/tabs/translation | 161 | 0% | +2% | 🟢 **−69%** |
| locales/load/json | 244 | 0% | +1% | 0% |
| locales/tabs/translation | 92 | 0% | 0% | 🟢 **−24%** |
| typical/edit/add-question | 103 | −4% | −6% | −3% |
| typical/edit/convert@dropdown1 | 63.9 | 0% | −8% | −1% |
| typical/edit/delete | 81.9 | +1% | −2% | −3% |
| typical/edit/property | 20.2 | +2% | −9% | 0% |
| typical/edit/undo-redo | 87.8 | −3% | −4% | −4% |
| typical/load/json | 151 | −1% | −1% | −1% |
| typical/select/element@checkbox1 | 84.5 | +1% | −8% | −4% |
| typical/select/element@dropdown1 | 112 | −1% | −5% | 0% |
| typical/select/element@matrixdynamic1 | 123 | −1% | −3% | −2% |
| typical/select/element@page1 | 46.3 | 0% | +3% | 0% |
| typical/select/element@panel1 | 37.8 | −2% | 0% | 0% |
| typical/select/element@paneldynamic1 | 82 | 0% | −4% | 0% |
| typical/select/element@survey | 118 | +1% | +3% | 0% |
| typical/select/element@text1 | 64.2 | 0% | −5% | −1% |
| typical/tabs/theme | 761 | 0% | 0% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −13% | −18%..−7% | −10% | −10% | −16% | −13% | −14% | 🟢 |
| huge/edit/property | −16% | −23%..−10% | −15% | −13% | −21% | −17% | −18% | 🟢 |
| huge/output/text | −14% | −16%..−10% | −16% | −11% | −12% | −13% | −14% | 🟢 |
| huge/select/element@q3978 | −43% | −44%..−42% | −43% | −43% | −42% | −42% | −43% | 🟢 |
| huge/tabs/preview | −13% | −14%..−11% | −13% | −12% | −13% | −12% | −13% | 🟢 |
| huge/tabs/translation | −69% | −70%..−68% | −69% | −69% | −69% | −69% | −69% | 🟢 |
| locales/tabs/translation | −24% | −35%..−6% | −25% | −8% | −25% | −25% | −22% | 🟢 |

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
