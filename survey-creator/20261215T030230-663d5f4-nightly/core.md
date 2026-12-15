# survey-creator · core · 15.12.2026 03:02 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49451710475

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 108 | +1% | +3% | −3% |
| huge/edit/property | 47.5 | 0% | −1% | −4% |
| huge/load/json | 878 | +1% | 0% | +4% |
| huge/output/dispose ᶜ | 0.94 | +3% | 0% | −1% |
| huge/output/text | 170 | −1% | 0% | 🟢 **−11%** |
| huge/select/element@q3978 | 108 | +1% | +1% | 🟢 **−39%** |
| huge/tabs/designer | 68.1 | +2% | +1% | −6% |
| huge/tabs/json | 502 | +1% | 0% | −2% |
| huge/tabs/logic | 292 | +1% | −1% | +2% |
| huge/tabs/preview | 824 | 0% | 0% | 🟢 **−12%** |
| huge/tabs/roundtrip ᶜ | 3791 | +1% | 0% | −10% |
| huge/tabs/translation | 103 | −2% | −4% | −2% |
| locales/load/json | 363 | 0% | +1% | +3% |
| locales/tabs/translation | 85.1 | −4% | −4% | +2% |
| typical/edit/add-question | 69.4 | +3% | +1% | −1% |
| typical/edit/convert@dropdown1 | 78.2 | +1% | 0% | 0% |
| typical/edit/delete | 92.7 | +1% | 0% | −2% |
| typical/edit/property | 20.5 | +1% | −1% | −1% |
| typical/edit/undo-redo | 90.3 | 0% | 0% | −1% |
| typical/load/json | 150 | −2% | +1% | +2% |
| typical/select/element@checkbox1 | 77.3 | −2% | 0% | 0% |
| typical/select/element@dropdown1 | 76.8 | 0% | +2% | −1% |
| typical/select/element@matrixdynamic1 | 123 | +2% | +2% | −1% |
| typical/select/element@page1 | 31 | +1% | +1% | +2% |
| typical/select/element@panel1 | 54.3 | 0% | +1% | −2% |
| typical/select/element@paneldynamic1 | 119 | +1% | 0% | −7% |
| typical/select/element@survey | 77.7 | +1% | +1% | 0% |
| typical/select/element@text1 | 71.6 | −1% | +2% | −2% |
| typical/tabs/theme | 739 | −1% | 0% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/output/text | −11% | −16%..−8% | −12% | −9% | −12% | −12% | −14% | 🟢 |
| huge/select/element@q3978 | −39% | −42%..−37% | −37% | −39% | −40% | −41% | −39% | 🟢 |
| huge/tabs/preview | −12% | −16%..−9% | −13% | −12% | −15% | −10% | −13% | 🟢 |

## Counters (information)
- huge/tabs/translation (1D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (7D): surveysCreated 3 → 2 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (1D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (7D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
