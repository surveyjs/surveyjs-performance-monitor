# survey-library · core · 26.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51874973357

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 24 | 0% | +4% | 🟢 **−49%** |
| calculations/answer/next3 | 82.5 | +1% | +1% | 🟢 **−51%** |
| calculations/load/model | 314 | +1% | +2% | 🟢 **−23%** |
| complexLogic/answer/first | 166 | 0% | −1% | 🟢 **−43%** |
| complexLogic/answer/next3 | 395 | +5% | −1% | 🟢 **−26%** |
| complexLogic/load/design | 901 | +3% | +2% | 🟢 **−28%** |
| complexLogic/load/model | 1589 | 0% | 0% | 🟢 **−29%** |
| complexLogic/output/data ᶜ | 0.47 | −6% | −2% | 0% |
| complexLogic/output/dispose | 36.6 | +3% | 0% | 🟢 **−27%** |
| complexLogic/output/toJSON | 79.5 | 0% | +1% | −6% |
| expressions/answer/first | 1072 | 0% | +1% | 🟢 **−20%** |
| expressions/answer/next3 | 1717 | −4% | +2% | 🟢 **−18%** |
| expressions/load/model | 5294 | 0% | +1% | −5% |
| large/load/design | 460 | +2% | +6% | +5% |
| large/load/model | 1140 | 0% | +5% | +2% |
| large/output/data ᶜ | 0.07 | −12% | −12% | −6% |
| large/output/dispose | 43.8 | 0% | +7% | +3% |
| large/output/toJSON | 92.9 | +1% | +2% | −1% |
| manyPages/load/model | 916 | 0% | +5% | +5% |
| manyPages/pages/last ᶜ | 11.5 | +3% | +6% | +2% |
| manyPages/pages/locale | 25.2 | 0% | −1% | −1% |
| manyPages/pages/next10 | 46.8 | −1% | +3% | 0% |
| manyPages/pages/prev | 33.1 | 0% | 0% | +1% |
| manyPages/pages/preview | 1540 | 0% | 0% | −5% |
| manyPages/pages/validate | 58.9 | +2% | −2% | +3% |
| records-10k/load/data | 515 | −2% | −1% | 🟢 **−25%** |
| records-10k/load/model | 83.1 | −3% | +4% | +4% |
| records-10k/output/data ᶜ | 0.08 | 0% | 0% | 0% |
| records-10k/output/dispose ᶜ | 10.1 | +3% | −19% | +8% |
| records-10k/output/toJSON | 19.1 | +2% | +4% | −3% |
| records-10k/records/add-row@orders | 219 | +1% | −1% | 🟢 **−22%** |
| records-10k/records/edit-cell@orders | 347 | −1% | −1% | 🟢 **−23%** |
| records-10k/records/filter-change@orders | 412 | −2% | −2% | 🟢 **−21%** |
| records-10k/records/filter-clear@orders | 287 | −2% | 0% | 🟢 **−25%** |
| records-10k/records/filter-set@orders | 296 | −1% | −1% | 🟢 **−23%** |
| records-10k/records/first-visit@orders | 308 | −2% | −2% | 🟢 **−23%** |
| records-10k/records/last@orders | 222 | −5% | −4% | 🟢 **−29%** |
| records-10k/records/next@orders | 242 | −5% | −2% | 🟢 **−32%** |
| records-10k/records/prev@orders | 116 | −6% | −4% | 🟢 **−33%** |
| records-10k/records/remove-row@orders | 458 | −1% | 0% | 🟢 **−24%** |
| records-10k/records/sort-1@orders | 180 | −3% | −4% | 🟢 **−29%** |
| records-10k/records/sort-3@orders | 267 | −5% | −3% | 🟢 **−24%** |
| records-10k/records/sort-reverse@orders | 185 | −4% | −4% | 🟢 **−28%** |
| records-1k/load/data | 156 | 0% | +1% | 🟢 **−18%** |
| records-1k/load/model | 69.1 | −3% | +2% | +2% |
| records-1k/records/filter-set@orders | 218 | 0% | +1% | 🟢 **−18%** |
| records-1k/records/next@orders | 82 | −2% | −2% | 🟢 **−37%** |
| records-1k/records/next@ordersPanel | 29 | +1% | −2% | −2% |
| records-1k/records/sort-1@orders | 82.7 | −1% | −1% | 🟢 **−22%** |
| records-1k/records/sort-1@ordersPanel | 28.2 | 0% | 0% | −9% |
| records-plain/records/next@panelsPaged | 31.7 | 0% | −2% | +4% |
| records-plain/records/sort-1@orders30 | 38.4 | 0% | +2% | −19% |
| records-plain/records/sort-1@ordersPaged | 26 | +1% | −1% | 🟢 **−9%** |
| records-plain/records/sort-1@panels30 | 52.7 | −1% | 0% | −3% |
| records-plain/records/sort-1@panelsPaged | 22.4 | +2% | 0% | +1% |
| records-walk/answer/panels | 19.2 | +3% | −2% | 🟢 **−68%** |
| records-walk/answer/rows | 21.1 | +3% | +8% | 🟢 **−75%** |
| slotForm/answer/cell | 508 | −1% | −2% | 🟢 **−86%** |
| slotForm/answer/count-off | 1041 | −3% | −1% | 🟢 **−81%** |
| slotForm/answer/count-on | 679 | −1% | −1% | 🟢 **−59%** |
| slotForm/answer/count-up | 1069 | −2% | −2% | n/a¹ |
| slotForm/answer/row-cell | 1072 | −2% | −3% | n/a¹ |
| slotForm/answer/screen | 162 | +2% | +3% | 🟢 **−47%** |
| slotForm/answer/shared-name | 543 | −3% | +1% | 🟢 **−91%** |
| slotForm/answer/slot-question | 447 | −1% | −2% | 🟢 **−50%** |
| slotForm/answer/type | 254 | −2% | −1% | 🟢 **−50%** |
| slotForm/load/data | 1033 | 0% | −2% | n/a² |
| slotForm/load/data-again | 1106 | −2% | 0% | n/a¹ |
| slotForm/load/merge | 453 | 0% | +2% | 🟢 **−55%** |
| slotForm/load/model | 1578 | +1% | +1% | 🟢 **−34%** |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −49% | −55%..−44% | −52% | −48% | −50% | −46% | −52% | 🟢 |
| calculations/answer/next3 | −51% | −56%..−46% | −52% | −48% | −55% | −51% | −51% | 🟢 |
| calculations/load/model | −23% | −24%..−21% | −23% | −22% | −22% | −23% | −23% | 🟢 |
| complexLogic/answer/first | −43% | −55%..−29% | −40% | −43% | −45% | −36% | −53% | 🟢 |
| complexLogic/answer/next3 | −26% | −30%..−23% | −26% | −26% | −24% | −27% | −29% | 🟢 |
| complexLogic/load/design | −28% | −30%..−27% | −29% | −28% | −28% | −27% | −28% | 🟢 |
| complexLogic/load/model | −29% | −30%..−28% | −29% | −28% | −29% | −29% | −29% | 🟢 |
| complexLogic/output/dispose | −27% | −33%..−19% | −29% | −27% | −20% | −28% | −26% | 🟢 |
| expressions/answer/first | −20% | −22%..−17% | −18% | −21% | −19% | −21% | −19% | 🟢 |
| expressions/answer/next3 | −18% | −22%..−14% | −15% | −19% | −20% | −19% | −18% | 🟢 |
| records-10k/load/data | −25% | −26%..−23% | −24% | −25% | −25% | −26% | −25% | 🟢 |
| records-10k/records/add-row@orders | −22% | −25%..−18% | −21% | −23% | −19% | −22% | −23% | 🟢 |
| records-10k/records/edit-cell@orders | −23% | −25%..−19% | −25% | −22% | −21% | −22% | −22% | 🟢 |
| records-10k/records/filter-change@orders | −21% | −23%..−19% | −20% | −22% | −22% | −20% | −20% | 🟢 |
| records-10k/records/filter-clear@orders | −25% | −27%..−23% | −24% | −24% | −26% | −26% | −25% | 🟢 |
| records-10k/records/filter-set@orders | −23% | −25%..−20% | −22% | −22% | −22% | −21% | −25% | 🟢 |
| records-10k/records/first-visit@orders | −23% | −25%..−20% | −21% | −24% | −23% | −22% | −23% | 🟢 |
| records-10k/records/last@orders | −29% | −32%..−26% | −28% | −29% | −27% | −31% | −30% | 🟢 |
| records-10k/records/next@orders | −32% | −36%..−29% | −35% | −30% | −33% | −32% | −33% | 🟢 |
| records-10k/records/prev@orders | −33% | −35%..−31% | −34% | −33% | −33% | −34% | −31% | 🟢 |
| records-10k/records/remove-row@orders | −24% | −25%..−23% | −23% | −24% | −24% | −24% | −24% | 🟢 |
| records-10k/records/sort-1@orders | −29% | −30%..−27% | −29% | −28% | −28% | −29% | −27% | 🟢 |
| records-10k/records/sort-3@orders | −24% | −25%..−22% | −24% | −24% | −23% | −24% | −24% | 🟢 |
| records-10k/records/sort-reverse@orders | −28% | −31%..−25% | −27% | −26% | −29% | −29% | −29% | 🟢 |
| records-1k/load/data | −18% | −22%..−13% | −19% | −20% | −20% | −15% | −15% | 🟢 |
| records-1k/records/filter-set@orders | −18% | −30%..−4% | −9% | −19% | −19% | −27% | −18% | 🟢 |
| records-1k/records/next@orders | −37% | −38%..−35% | −38% | −36% | −37% | −35% | −37% | 🟢 |
| records-1k/records/sort-1@orders | −22% | −29%..−12% | −27% | −17% | −19% | −22% | −18% | 🟢 |
| records-plain/records/sort-1@orders30 | −19% | −34%..0% | −30% | −19% | −8% | −17% | −17% | 🔴 |
| records-plain/records/sort-1@ordersPaged | −9% | −13%..−7% | −11% | −9% | −12% | −10% | −9% | 🟢 |
| records-walk/answer/panels | −68% | −69%..−66% | −68% | −68% | −68% | −67% | −67% | 🟢 |
| records-walk/answer/rows | −75% | −76%..−73% | −73% | −75% | −75% | −76% | −75% | 🟢 |
| slotForm/answer/cell | −86% | −87%..−85% | −86% | −86% | −86% | −86% | −87% | 🟢 |
| slotForm/answer/count-off | −81% | −81%..−80% | −81% | −80% | −81% | −80% | −81% | 🟢 |
| slotForm/answer/count-on | −59% | −62%..−56% | −57% | −59% | −59% | −61% | −59% | 🟢 |
| slotForm/answer/screen | −47% | −48%..−46% | −47% | −47% | −47% | −48% | −47% | 🟢 |
| slotForm/answer/shared-name | −91% | −92%..−91% | −92% | −91% | −91% | −91% | −91% | 🟢 |
| slotForm/answer/slot-question | −50% | −52%..−49% | −50% | −51% | −51% | −49% | −51% | 🟢 |
| slotForm/answer/type | −50% | −52%..−47% | −51% | −50% | −48% | −49% | −49% | 🟢 |
| slotForm/load/merge | −55% | −58%..−53% | −57% | −57% | −55% | −55% | −54% | 🟢 |
| slotForm/load/model | −34% | −36%..−31% | −34% | −35% | −32% | −35% | −33% | 🟢 |

## Counters (information)
- calculations/answer/first (30D): expressionRuns 184 → 182 (work)
- calculations/answer/next3 (30D): expressionRuns 526 → 522 (work)
- calculations/load/model (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work)
- complexLogic/answer/next3 (30D): conditionRuns 546 → 319 (work), expressionRuns 487 → 268 (work)
- complexLogic/load/model (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/model (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- records-10k/load/data (30D): conditionRuns 40040 → 20030 (work), expressionRuns 60770 → 40556 (work)
- records-10k/load/model (30D): expressionRuns 120 → 116 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/remove-row@orders (30D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40192 (work)
- records-1k/load/data (30D): conditionRuns 4040 → 2030 (work), expressionRuns 6770 → 4556 (work)
- records-1k/load/model (30D): expressionRuns 120 → 116 (work)
- records-walk/answer/panels (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- records-walk/answer/rows (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- slotForm/answer/cell (30D): conditionRuns 6860 → 1067 (work), expressionRuns 18052 → 2049 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/count-off (30D): conditionRuns 10298 → 3807 (work), expressionRuns 16430 → 3322 (work), conditionsPasses 17 → 6 (work), surveyWrites 63 → 73 (work)
- slotForm/answer/count-on (30D): conditionRuns 5950 → 3788 (work), expressionRuns 6892 → 3323 (work), conditionsPasses 7 → 5 (work), surveyWrites 55 → 71 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 134 (work)
- slotForm/answer/shared-name (30D): conditionRuns 9299 → 1105 (work), expressionRuns 25178 → 2161 (work), conditionsPasses 29 → 7 (work), surveyWrites 22 → 7 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1608 (work)
- slotForm/answer/type (30D): expressionRuns 1240 → 640 (work)
- slotForm/load/data (7D): surveyWrites 95 → 80 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 988 (work)
- slotForm/load/model (7D): expressionRuns 3300 → 3296 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3296 (work), rowsCreated 120 → 6 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
