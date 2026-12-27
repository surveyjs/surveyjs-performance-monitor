# survey-creator · survey-creator-js · 27.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52047881365

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 90.6 | 0% | 0% | +4% |
| huge/designer/expand-all | 223 | −4% | +5% | +7% |
| huge/designer/object-selector | 781 | −1% | +3% | +4% |
| huge/edit/add-question | 104 | −1% | −1% | 🟢 **−25%** |
| huge/edit/property | 83.7 | +2% | +1% | +3% |
| huge/load/paint | 803 | 0% | +7% | +9% |
| huge/select/element@q3978 | 269 | +3% | +3% | 🟢 **−27%** |
| huge/tabs/designer | 224 | 0% | +2% | +1% |
| huge/tabs/json | 1328 | 0% | −1% | −1% |
| huge/tabs/logic | 1296 | 0% | +1% | 🟢 **−36%** |
| huge/tabs/preview | 688 | +1% | +3% | +2% |
| huge/tabs/roundtrip ᶜ | 9821 | +5% | +1% | −18% |
| huge/tabs/translation | 153 | +1% | +2% | 🟢 **−21%** |
| locales/tabs/translation | 172 | +2% | +1% | 🟢 **−31%** |
| typical/edit/add-question | 86.5 | 0% | 0% | −7% |
| typical/edit/delete | 102 | −2% | 0% | +2% |
| typical/edit/property | 96.9 | −1% | +2% | −2% |
| typical/edit/title-type | 60.5 | 0% | +11% | +12% |
| typical/load/paint | 492 | −1% | 0% | +3% |
| typical/select/element@matrixdynamic1 | 76.7 | 0% | −2% | +4% |
| typical/select/element@survey | 82.8 | −1% | +2% | +4% |
| typical/select/element@text1 | 76.1 | +1% | −1% | +3% |
| typical/tabs/theme | 412 | −1% | 0% | +1% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −25% | −28%..−21% | −24% | −25% | −27% | −26% | −22% | 🟢 |
| huge/select/element@q3978 | −27% | −31%..−23% | −30% | −27% | −28% | −25% | −26% | 🟢 |
| huge/tabs/logic | −36% | −38%..−35% | −36% | −37% | −35% | −36% | −37% | 🟢 |
| huge/tabs/translation | −21% | −24%..−19% | −21% | −21% | −20% | −23% | −22% | 🟢 |
| locales/tabs/translation | −31% | −34%..−30% | −31% | −32% | −32% | −33% | −32% | 🟢 |

## Counters (information)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- locales/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)
- typical/select/element@survey (30D): expressionRuns 48 → 52 (work)
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

Δ = today / build − 1.
