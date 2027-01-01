# survey-creator · angular · 01.01.2027 03:01 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53079441753

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| huge/designer/collapse-all | 156 | = today | +4% | +8% |
| huge/designer/expand-all | 439 | = today | +3% | +6% |
| huge/designer/object-selector | 1287 | = today | 0% | −2% |
| huge/edit/add-question | 141 | = today | +4% | 🟢 **−18%** |
| huge/load/paint | 1190 | = today | +1% | +4% |
| huge/select/element@q3978 | 288 | = today | +1% | 🟢 **−24%** |
| huge/tabs/designer | 427 | = today | +2% | +6% |
| huge/tabs/preview | 622 | = today | 0% | −1% |
| huge/tabs/translation | 282 | = today | +3% | 🟢 **−30%** |
| typical/edit/title-type | 100 | = today | +3% | +11% |
| typical/load/paint | 690 | = today | +3% | +5% |
| typical/select/element@matrixdynamic1 | 144 | = today | +1% | +3% |
| typical/tabs/theme | 771 | = today | 0% | +2% |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 8 ms
confirmed: 🟢 the 99% interval clears 2% and 8 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| huge/edit/add-question | −18% | −21%..−15% | −17% | −19% | −17% | −20% | −18% | 🟢 |
| huge/select/element@q3978 | −24% | −31%..−17% | −22% | −28% | −26% | −20% | −24% | 🟢 |
| huge/tabs/translation | −30% | −31%..−28% | −30% | −30% | −29% | −30% | −29% | 🟢 |
| typical/edit/title-type | +11% | +2%..+29% | +15% | +5% | +18% | +22% | +14% | 🔴 |

## Counters (information)
- huge/edit/add-question (7D): surveysCreated 2 → 1 (work)
- huge/edit/add-question (30D): surveysCreated 2 → 1 (work)
- huge/load/paint (30D): expressionRuns 48 → 52 (work)
- huge/tabs/translation (30D): surveysCreated 3 → 2 (work)
- typical/load/paint (30D): expressionRuns 51 → 55 (work)

Δ = today / build − 1.
