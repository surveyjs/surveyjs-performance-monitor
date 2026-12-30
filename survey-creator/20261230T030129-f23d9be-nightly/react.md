# survey-creator · react · 30.12.2026 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52667490071

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 144 | build failed | +6% | +10% |
| huge/designer/expand-all | 222 | build failed | +3% | +4% |
| huge/designer/object-selector | 2243 | build failed | +2% | +4% |
| huge/edit/add-question | 108 | build failed | 0% | 🟢 **−13%** |
| huge/edit/property | 137 | build failed | −3% | +10% |
| huge/load/paint | 1103 | build failed | +6% | +9% |
| huge/select/element@q3978 | 267 | build failed | 0% | 🟢 **−27%** |
| huge/tabs/designer | 234 | build failed | −1% | +1% |
| huge/tabs/json | 925 | build failed | +1% | +1% |
| huge/tabs/logic | 1280 | build failed | +2% | 🟢 **−30%** |
| huge/tabs/preview | 1168 | build failed | +3% | +2% |
| huge/tabs/roundtrip ᶜ | 9010 | build failed | +1% | −20% |
| huge/tabs/translation | 125 | build failed | +2% | 🟢 **−24%** |
| locales/tabs/translation | 294 | build failed | +2% | 🟢 **−28%** |
| typical/edit/add-question | 104 | build failed | −3% | −7% |
| typical/edit/delete | 92.2 | build failed | +4% | +4% |
| typical/edit/property | 57.9 | build failed | −2% | +4% |
| typical/edit/title-type | 72.9 | build failed | −7% | +10% |
| typical/load/paint | 287 | build failed | +1% | +4% |
| typical/select/element@matrixdynamic1 | 106 | build failed | +1% | +7% |
| typical/select/element@survey | 84.2 | build failed | +2% | +2% |
| typical/select/element@text1 | 73.1 | build failed | 0% | −4% |
| typical/tabs/theme | 645 | build failed | 0% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −13% | −21%..−10% | −13% | −19% | −17% | −13% | −17% | 🟢 |
| huge/edit/property | +10% | 0%..+21% | +2% | +14% | +10% | +12% | +13% | 🔴 |
| huge/select/element@q3978 | −27% | −31%..−22% | −23% | −27% | −27% | −27% | −29% | 🟢 |
| huge/tabs/logic | −30% | −33%..−30% | −31% | −30% | −32% | −31% | −30% | 🟢 |
| huge/tabs/translation | −24% | −28%..−19% | −26% | −25% | −20% | −24% | −24% | 🟢 |
| locales/tabs/translation | −28% | −34%..−24% | −32% | −27% | −29% | −27% | −32% | 🟢 |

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
- typical/tabs/theme (30D): expressionRuns 187 → 153 (work)

## 1D: the build job failed

Δ = today / build − 1.
