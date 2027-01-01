# survey-creator · react · 01.01.2027 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53079441753

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 96 | = today | +2% | +8% |
| huge/designer/expand-all | 321 | = today | +4% | +3% |
| huge/designer/object-selector | 1645 | = today | 0% | +3% |
| huge/edit/add-question | 160 | = today | +3% | 🟢 **−14%** |
| huge/edit/property | 89.3 | = today | 0% | +3% |
| huge/load/paint | 648 | = today | +2% | +7% |
| huge/select/element@q3978 | 267 | = today | 0% | 🟢 **−28%** |
| huge/tabs/designer | 184 | = today | +1% | +3% |
| huge/tabs/json | 968 | = today | +1% | −1% |
| huge/tabs/logic | 1284 | = today | +3% | 🟢 **−31%** |
| huge/tabs/preview | 837 | = today | 0% | +1% |
| huge/tabs/roundtrip ᶜ | 9035 | = today | +2% | −19% |
| huge/tabs/translation | 242 | = today | +5% | 🟢 **−18%** |
| locales/tabs/translation | 289 | = today | +4% | 🟢 **−31%** |
| typical/edit/add-question | 83 | = today | −3% | −8% |
| typical/edit/delete | 84.4 | = today | +3% | +9% |
| typical/edit/property | 54.7 | = today | +3% | +2% |
| typical/edit/title-type | 68.3 | = today | +1% | +13% |
| typical/load/paint | 450 | = today | 0% | +3% |
| typical/select/element@matrixdynamic1 | 81.8 | = today | 0% | +5% |
| typical/select/element@survey | 116 | = today | +1% | +4% |
| typical/select/element@text1 | 102 | = today | −1% | −2% |
| typical/tabs/theme | 425 | = today | +1% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −14% | −16%..−12% | −14% | −13% | −15% | −14% | −13% | 🟢 |
| huge/select/element@q3978 | −28% | −31%..−26% | −27% | −30% | −27% | −29% | −28% | 🟢 |
| huge/tabs/logic | −31% | −31%..−30% | −31% | −31% | −30% | −30% | −31% | 🟢 |
| huge/tabs/translation | −18% | −21%..−15% | −19% | −18% | −17% | −18% | −20% | 🟢 |
| locales/tabs/translation | −31% | −36%..−22% | −27% | −26% | −34% | −29% | −33% | 🟢 |

## Counters (information)
- huge/edit/add-question (7D): surveysCreated 2 → 1 (work)
- huge/edit/add-question (30D): surveysCreated 2 → 1 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/edit/add-question (7D): surveysCreated 2 → 1 (work)
- typical/edit/add-question (30D): surveysCreated 2 → 1 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)

Δ = today / build − 1.
