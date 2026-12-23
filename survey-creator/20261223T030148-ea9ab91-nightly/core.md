# survey-creator · core · 23.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51233646468

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/edit/add-question | 154 | +4% | 0% | −7% |
| huge/edit/property | 45.2 | +2% | −3% | −3% |
| huge/load/json | 537 | +1% | +3% | +3% |
| huge/output/dispose ᶜ | 1.15 | 0% | +2% | +6% |
| huge/output/text | 135 | +1% | +2% | +1% |
| huge/select/element@q3978 | 118 | +1% | 0% | −1% |
| huge/tabs/designer | 63.2 | −1% | +1% | +4% |
| huge/tabs/json | 584 | 0% | +2% | 0% |
| huge/tabs/logic | 292 | −2% | 0% | −2% |
| huge/tabs/preview | 1422 | −1% | +1% | −4% |
| huge/tabs/roundtrip ᶜ | 4612 | 0% | 0% | −1% |
| huge/tabs/translation | 156 | −1% | 0% | 0% |
| locales/load/json | 255 | +3% | +5% | +7% |
| locales/tabs/translation | 139 | −2% | +4% | +1% |
| typical/edit/add-question | 64.9 | −1% | +2% | −4% |
| typical/edit/convert@dropdown1 | 114 | −2% | 0% | −4% |
| typical/edit/delete | 108 | −1% | 0% | 0% |
| typical/edit/property | 20.6 | +7% | +2% | −10% |
| typical/edit/undo-redo | 108 | +6% | 🔴 **+10%** | 🔴 **+10%** |
| typical/load/json | 138 | +4% | 🔴 **+11%** | +7% |
| typical/select/element@checkbox1 | 112 | −1% | 0% | −4% |
| typical/select/element@dropdown1 | 77.8 | −1% | +1% | −4% |
| typical/select/element@matrixdynamic1 | 91.7 | −1% | 0% | −2% |
| typical/select/element@page1 | 37.8 | +1% | +4% | +7% |
| typical/select/element@panel1 | 53.9 | −2% | 0% | +2% |
| typical/select/element@paneldynamic1 | 107 | 0% | 0% | −4% |
| typical/select/element@survey | 76.6 | +5% | +5% | +8% |
| typical/select/element@text1 | 76.3 | −2% | 0% | −7% |
| typical/tabs/theme | 631 | +1% | +2% | 0% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/undo-redo | +10% | +7%..+13% | +11% | +10% | +12% | +8% | +10% | 🟢 |
| typical/load/json | +11% | +4%..+18% | +9% | +7% | +11% | +16% | +13% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| typical/edit/property | −10% | −23%..+4% | −14% | −5% | −19% | −3% | −10% | 🔴 |
| typical/edit/undo-redo | +10% | +6%..+18% | +12% | +11% | +10% | +10% | +17% | 🟢 |

## Counters (information)
- huge/edit/add-question (30D): expressionRuns 73 → 69 (work)
- huge/edit/property (30D): expressionRuns 330 → 310 (work)
- huge/load/json (7D): expressionRuns 48 → 52 (work)
- huge/load/json (30D): expressionRuns 48 → 52 (work)
- huge/select/element@q3978 (30D): expressionRuns 66 → 62 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/load/json (7D): expressionRuns 48 → 52 (work)
- locales/load/json (30D): expressionRuns 48 → 52 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/add-question (30D): expressionRuns 73 → 69 (work)
- typical/edit/convert@dropdown1 (30D): expressionRuns 66 → 62 (work)
- typical/edit/delete (30D): expressionRuns 66 → 62 (work)
- typical/edit/property (30D): expressionRuns 320 → 300 (work)
- typical/edit/undo-redo (7D): expressionRuns 72 → 78 (work)
- typical/edit/undo-redo (30D): expressionRuns 72 → 78 (work)
- typical/load/json (7D): expressionRuns 51 → 55 (work)
- typical/load/json (30D): expressionRuns 51 → 55 (work)
- typical/select/element@checkbox1 (30D): expressionRuns 66 → 62 (work)
- typical/select/element@dropdown1 (30D): expressionRuns 66 → 62 (work)
- typical/select/element@matrixdynamic1 (30D): expressionRuns 48 → 44 (work)
- typical/select/element@paneldynamic1 (30D): expressionRuns 64 → 60 (work)
- typical/select/element@survey (7D): expressionRuns 48 → 52 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/select/element@text1 (30D): expressionRuns 64 → 60 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
