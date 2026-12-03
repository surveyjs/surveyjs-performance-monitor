# survey-creator · core · 03.12.2026 03:03 UTC

> cancelled: 1 scenario not measured · run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47024637996

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 95.7 | −1% | −6% | −1% |
| huge/edit/property | 61 | −1% | −8% | −2% |
| huge/load/json | 513 | 0% | +1% | +4% |
| huge/output/dispose ᶜ | 1.11 | +2% | +2% | −2% |
| huge/output/text | 170 | +2% | −4% | 🟢 **−12%** |
| huge/select/element@q3978 | 128 | 0% | −4% | 🟢 **−42%** |
| huge/tabs/designer | 52.8 | 0% | +3% | −4% |
| huge/tabs/json | 625 | 0% | 0% | −3% |
| huge/tabs/logic | 311 | 0% | +2% | −1% |
| huge/tabs/preview | 1378 | +1% | −4% | 🟢 **−11%** |
| huge/tabs/roundtrip ᶜ | 5867 | −1% | −2% | −7% |
| huge/tabs/translation | 126 | 0% | −3% | −9% |
| locales/load/json | 287 | 0% | +1% | +7% |
| locales/tabs/translation | 93.5 | −1% | +2% | +3% |
| typical/edit/add-question | 70.4 | −1% | −5% | −4% |
| typical/edit/convert@dropdown1 | 78.6 | 0% | −4% | −1% |
| typical/edit/delete | 136 | +1% | −3% | +1% |
| typical/edit/property | 31.5 | −2% | 🟢 **−13%** | −2% |
| typical/edit/undo-redo | 94.7 | 0% | 0% | −1% |
| typical/load/json | 157 | 0% | 0% | +3% |
| typical/select/element@checkbox1 | 108 | +1% | −7% | 0% |
| typical/select/element@dropdown1 | 78.4 | +3% | −6% | +1% |
| typical/select/element@matrixdynamic1 | 75.9 | +2% | 0% | −3% |
| typical/select/element@page1 | 31.7 | +1% | +1% | +3% |
| typical/select/element@panel1 | 41.1 | 0% | −2% | +1% |
| typical/select/element@paneldynamic1 | 79.6 | −1% | −2% | +6% |
| typical/select/element@survey | 86.3 | 0% | +1% | +1% |
| typical/select/element@text1 | 66.4 | 0% | −7% | +4% |
| typical/tabs/theme | 678 | 0% | −1% | +3% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/property | −13% | −19%..−6% | −16% | −9% | −14% | −10% | −14% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/output/text | −12% | −13%..−11% | −12% | −12% | −12% | −12% | −11% | 🟢 |
| huge/select/element@q3978 | −42% | −44%..−40% | −43% | −42% | −42% | −42% | −41% | 🟢 |
| huge/tabs/preview | −11% | −13%..−9% | −11% | −11% | −12% | −13% | −11% | 🟢 |
| huge/tabs/translation | −9% | −32%..+18% | −8% | −15% | −20% | −17% | +12% | 🔴 |

## Counters (information)
- huge/edit/add-question (7D): expressionRuns 73 → 69 (work)
- huge/edit/property (7D): expressionRuns 330 → 310 (work)
- huge/select/element@q3978 (7D): expressionRuns 66 → 62 (work)
- typical/edit/add-question (7D): expressionRuns 73 → 69 (work)
- typical/edit/convert@dropdown1 (7D): expressionRuns 66 → 62 (work)
- typical/edit/delete (7D): expressionRuns 66 → 62 (work)
- typical/edit/property (7D): expressionRuns 320 → 300 (work)
- typical/select/element@checkbox1 (7D): expressionRuns 66 → 62 (work)
- typical/select/element@dropdown1 (7D): expressionRuns 66 → 62 (work)
- typical/select/element@matrixdynamic1 (7D): expressionRuns 48 → 44 (work)
- typical/select/element@paneldynamic1 (7D): expressionRuns 64 → 60 (work)
- typical/select/element@paneldynamic1 (30D): expressionRuns 58 → 60 (work)
- typical/select/element@text1 (7D): expressionRuns 64 → 60 (work)
- typical/tabs/theme (7D): expressionRuns 187 → 153 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
