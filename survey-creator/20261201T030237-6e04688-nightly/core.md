# survey-creator · core · 01.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46565568430

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 106 | −1% | −6% | 🟢 **−12%** |
| huge/edit/property | 45.3 | +3% | −6% | 🟢 **−13%** |
| huge/load/json | 577 | 0% | 0% | +9% |
| huge/output/dispose ᶜ | 0.87 | −4% | +3% | +2% |
| huge/output/text | 132 | −1% | −2% | 🟢 **−13%** |
| huge/select/element@q3978 | 133 | 0% | −4% | 🟢 **−43%** |
| huge/tabs/designer | 61.5 | +2% | −2% | 0% |
| huge/tabs/json | 599 | +1% | +1% | −6% |
| huge/tabs/logic | 312 | −2% | −2% | −6% |
| huge/tabs/preview | 992 | −1% | −5% | 🟢 **−13%** |
| huge/tabs/roundtrip ᶜ | 5652 | 0% | −3% | −9% |
| huge/tabs/translation | 103 | +1% | −2% | 🟢 **−72%** |
| locales/load/json | 239 | 0% | +2% | +3% |
| locales/tabs/translation | 153 | −1% | +2% | 🟢 **−28%** |
| typical/edit/add-question | 56.9 | +1% | −3% | +1% |
| typical/edit/convert@dropdown1 | 72.9 | −1% | −4% | −1% |
| typical/edit/delete | 109 | +1% | −4% | −4% |
| typical/edit/property | 22.9 | +2% | −7% | +6% |
| typical/edit/undo-redo | 132 | −1% | 0% | −4% |
| typical/load/json | 185 | 0% | +2% | −4% |
| typical/select/element@checkbox1 | 74.3 | 0% | −4% | +1% |
| typical/select/element@dropdown1 | 76 | +1% | −5% | 0% |
| typical/select/element@matrixdynamic1 | 80.9 | 0% | −3% | 0% |
| typical/select/element@page1 | 31.6 | +3% | −2% | +2% |
| typical/select/element@panel1 | 51.8 | 0% | −1% | −2% |
| typical/select/element@paneldynamic1 | 88.1 | 0% | −5% | −4% |
| typical/select/element@survey | 80.3 | −2% | +2% | −2% |
| typical/select/element@text1 | 70.7 | −1% | −7% | 0% |
| typical/tabs/theme | 827 | 0% | −1% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −12% | −16%..−7% | −11% | −12% | −9% | −11% | −14% | 🟢 |
| huge/edit/property | −13% | −17%..−8% | −10% | −12% | −11% | −15% | −14% | 🟢 |
| huge/output/text | −13% | −19%..−7% | −9% | −17% | −12% | −13% | −15% | 🟢 |
| huge/select/element@q3978 | −43% | −45%..−40% | −43% | −44% | −42% | −41% | −43% | 🟢 |
| huge/tabs/preview | −13% | −17%..−9% | −12% | −14% | −15% | −10% | −14% | 🟢 |
| huge/tabs/translation | −72% | −73%..−72% | −72% | −72% | −72% | −72% | −73% | 🟢 |
| locales/tabs/translation | −28% | −31%..−26% | −28% | −27% | −30% | −28% | −29% | 🟢 |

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
