# survey-creator · core · 02.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46799615900

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 92.1 | +1% | −8% | 🟢 **−11%** |
| huge/edit/property | 62.5 | 0% | −6% | 🟢 **−12%** |
| huge/load/json | 516 | +4% | +1% | +2% |
| huge/output/dispose ᶜ | 0.72 | −1% | +1% | +7% |
| huge/output/text | 168 | −2% | −1% | 🟢 **−13%** |
| huge/select/element@q3978 | 116 | −2% | −4% | 🟢 **−40%** |
| huge/tabs/designer | 62.7 | 0% | +2% | 0% |
| huge/tabs/json | 348 | −2% | −3% | −6% |
| huge/tabs/logic | 304 | +1% | −1% | −7% |
| huge/tabs/preview | 830 | +2% | −2% | 🟢 **−11%** |
| huge/tabs/roundtrip ᶜ | 3291 | +1% | −2% | −12% |
| huge/tabs/translation | 112 | +3% | −1% | 🟢 **−73%** |
| locales/load/json | 373 | 0% | +1% | +4% |
| locales/tabs/translation | 155 | +2% | +3% | 🟢 **−27%** |
| typical/edit/add-question | 70.6 | +2% | −6% | −1% |
| typical/edit/convert@dropdown1 | 77.4 | +4% | −7% | +1% |
| typical/edit/delete | 93.7 | −2% | −6% | 0% |
| typical/edit/property | 24 | 0% | −9% | +2% |
| typical/edit/undo-redo | 108 | +2% | −1% | −5% |
| typical/load/json | 134 | −1% | +1% | −1% |
| typical/select/element@checkbox1 | 107 | 0% | −6% | +2% |
| typical/select/element@dropdown1 | 78.5 | +1% | −4% | +2% |
| typical/select/element@matrixdynamic1 | 84.3 | +1% | −3% | +1% |
| typical/select/element@page1 | 35.4 | +2% | +1% | −2% |
| typical/select/element@panel1 | 35.4 | 0% | 0% | −1% |
| typical/select/element@paneldynamic1 | 115 | 0% | −5% | −2% |
| typical/select/element@survey | 80.7 | −2% | 0% | −1% |
| typical/select/element@text1 | 90.9 | +1% | −6% | +3% |
| typical/tabs/theme | 622 | −1% | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/property | −9% | −23%..+3% | −19% | −8% | −14% | −2% | −11% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −11% | −17%..−5% | −12% | −12% | −6% | −12% | −14% | 🟢 |
| huge/edit/property | −12% | −12%..−10% | −11% | −10% | −12% | −11% | −12% | 🟢 |
| huge/output/text | −13% | −22%..−6% | −12% | −10% | −12% | −20% | −15% | 🟢 |
| huge/select/element@q3978 | −40% | −43%..−37% | −39% | −42% | −40% | −39% | −40% | 🟢 |
| huge/tabs/preview | −11% | −19%..−5% | −11% | −10% | −18% | −10% | −10% | 🟢 |
| huge/tabs/translation | −73% | −87%..−60% | −83% | −83% | −73% | −72% | −72% | 🟢 |
| locales/tabs/translation | −27% | −31%..−21% | −27% | −26% | −27% | −23% | −30% | 🟢 |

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
- typical/tabs/theme (1D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (7D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
