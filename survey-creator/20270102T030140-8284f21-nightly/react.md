# survey-creator · react · 02.01.2027 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53239289377

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 100 | 0% | +8% | +7% |
| huge/designer/expand-all | 279 | +1% | +2% | +6% |
| huge/designer/object-selector | 1591 | −1% | +1% | +3% |
| huge/edit/add-question | 159 | −1% | 0% | 🟢 **−14%** |
| huge/edit/property | 126 | +4% | +4% | +3% |
| huge/load/paint | 1113 | 0% | −1% | +7% |
| huge/select/element@q3978 | 291 | +1% | +2% | 🟢 **−25%** |
| huge/tabs/designer | 152 | +1% | 0% | +4% |
| huge/tabs/json | 1351 | 0% | 0% | 0% |
| huge/tabs/logic | 1235 | 0% | +4% | 🟢 **−30%** |
| huge/tabs/preview | 597 | +2% | −1% | +2% |
| huge/tabs/roundtrip ᶜ | 5228 | −1% | −1% | −18% |
| huge/tabs/translation | 140 | 0% | +3% | 🟢 **−18%** |
| locales/tabs/translation | 205 | +2% | 0% | 🟢 **−22%** |
| typical/edit/add-question | 135 | 0% | 0% | −5% |
| typical/edit/delete | 107 | +2% | +3% | +6% |
| typical/edit/property | 61.7 | +1% | +1% | +8% |
| typical/edit/title-type | 97.7 | −2% | 0% | +11% |
| typical/load/paint | 281 | −1% | +2% | +4% |
| typical/select/element@matrixdynamic1 | 72.4 | +1% | +2% | +4% |
| typical/select/element@survey | 89.5 | −4% | +1% | +6% |
| typical/select/element@text1 | 102 | +1% | +3% | −2% |
| typical/tabs/theme | 656 | 0% | 0% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −14% | −17%..−8% | −12% | −9% | −15% | −14% | −14% | 🟢 |
| huge/select/element@q3978 | −25% | −28%..−21% | −26% | −25% | −22% | −26% | −25% | 🟢 |
| huge/tabs/logic | −30% | −36%..−25% | −30% | −30% | −27% | −34% | −31% | 🟢 |
| huge/tabs/translation | −18% | −22%..−14% | −17% | −19% | −15% | −18% | −21% | 🟢 |
| locales/tabs/translation | −22% | −36%..−8% | −22% | −34% | −21% | −22% | −16% | 🟢 |
| typical/edit/title-type | +11% | +7%..+16% | +11% | +12% | +8% | +11% | +15% | 🔴 |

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
