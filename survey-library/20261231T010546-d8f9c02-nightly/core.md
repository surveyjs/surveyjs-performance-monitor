# survey-library · core · 31.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52875773100

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 29.7 | +6% | +2% | 0% |
| calculations/answer/next3 | 56.1 | +3% | 0% | 0% |
| calculations/load/model | 203 | +1% | +2% | +2% |
| complexLogic/answer/first | 161 | +3% | 0% | 🟢 **−42%** |
| complexLogic/answer/next3 | 398 | 0% | −1% | 🟢 **−22%** |
| complexLogic/load/design | 911 | 0% | +1% | 🟢 **−27%** |
| complexLogic/load/model | 1609 | −1% | −1% | 🟢 **−29%** |
| complexLogic/output/data ᶜ | 0.47 | −4% | 0% | −2% |
| complexLogic/output/dispose | 34.7 | +1% | −1% | 🟢 **−28%** |
| complexLogic/output/toJSON | 62.8 | +2% | −1% | −5% |
| expressions/answer/first | 985 | +4% | +1% | −1% |
| expressions/answer/next3 | 1751 | +2% | +7% | −1% |
| expressions/load/model | 5779 | +1% | +2% | +1% |
| large/load/design | 592 | −1% | +3% | +6% |
| large/load/model | 712 | +1% | +3% | +6% |
| large/output/data ᶜ | 0.07 | 0% | 0% | 0% |
| large/output/dispose | 46.5 | +4% | +7% | +6% |
| large/output/toJSON | 142 | +1% | +3% | 0% |
| manyPages/load/model | 769 | +1% | +4% | +6% |
| manyPages/pages/last ᶜ | 13.9 | −1% | 0% | +10% |
| manyPages/pages/locale | 33.5 | +1% | +1% | +1% |
| manyPages/pages/next10 | 56.2 | +1% | +1% | +1% |
| manyPages/pages/prev | 31.3 | 0% | 0% | −1% |
| manyPages/pages/preview | 1130 | +1% | −1% | −4% |
| manyPages/pages/validate | 72.3 | 0% | +3% | +3% |
| records-10k/load/data | 703 | −1% | −1% | 🟢 **−27%** |
| records-10k/load/model | 119 | +1% | +1% | +5% |
| records-10k/output/data ᶜ | 0.1 | 0% | 0% | 0% |
| records-10k/output/dispose ᶜ | 12.6 | +1% | +1% | +4% |
| records-10k/output/toJSON | 35.1 | +2% | 0% | +1% |
| records-10k/records/add-row@orders | 357 | 0% | 0% | 🟢 **−22%** |
| records-10k/records/edit-cell@orders | 344 | 0% | −1% | 🟢 **−24%** |
| records-10k/records/filter-change@orders | 529 | 0% | −1% | 🟢 **−22%** |
| records-10k/records/filter-clear@orders | 419 | −1% | +3% | 🟢 **−24%** |
| records-10k/records/filter-set@orders | 308 | 0% | 0% | 🟢 **−23%** |
| records-10k/records/first-visit@orders | 523 | 0% | −1% | 🟢 **−22%** |
| records-10k/records/last@orders | 170 | +2% | −4% | 🟢 **−32%** |
| records-10k/records/next@orders | 150 | 0% | −2% | 🟢 **−33%** |
| records-10k/records/prev@orders | 198 | 0% | −5% | 🟢 **−32%** |
| records-10k/records/remove-row@orders | 594 | 0% | 0% | 🟢 **−24%** |
| records-10k/records/sort-1@orders | 233 | +1% | −5% | 🟢 **−32%** |
| records-10k/records/sort-3@orders | 159 | 0% | −1% | 🟢 **−28%** |
| records-10k/records/sort-reverse@orders | 240 | +1% | −5% | 🟢 **−30%** |
| records-1k/load/data | 215 | 0% | +1% | 🟢 **−24%** |
| records-1k/load/model | 82.8 | +3% | +2% | +5% |
| records-1k/records/filter-set@orders | 259 | −1% | +4% | 🟢 **−15%** |
| records-1k/records/next@orders | 67.3 | +2% | +1% | 🟢 **−34%** |
| records-1k/records/next@ordersPanel | 21.1 | +1% | +2% | −1% |
| records-1k/records/sort-1@orders | 48.5 | −1% | +4% | 🟢 **−21%** |
| records-1k/records/sort-1@ordersPanel | 36.4 | 0% | +4% | 0% |
| records-plain/records/next@panelsPaged | 26.8 | +2% | −1% | 0% |
| records-plain/records/sort-1@orders30 | 50.3 | −3% | +9% | 🟢 **−14%** |
| records-plain/records/sort-1@ordersPaged | 32.4 | 0% | 0% | −6% |
| records-plain/records/sort-1@panels30 | 43.2 | +3% | +3% | 0% |
| records-plain/records/sort-1@panelsPaged | 22.3 | +3% | +3% | +6% |
| records-walk/answer/panels | 18.2 | +1% | +2% | +2% |
| records-walk/answer/rows | 38.1 | +1% | +8% | −1% |
| slotForm/answer/cell | 505 | 0% | 0% | 🟢 **−55%** |
| slotForm/answer/count-off | 638 | +1% | +4% | 🟢 **−52%** |
| slotForm/answer/count-on | 959 | 0% | 0% | 🟢 **−43%** |
| slotForm/answer/count-up | 744 | +1% | 0% | 🟢 **−44%** |
| slotForm/answer/row-cell | 1122 | +1% | 0% | 🟢 **−42%** |
| slotForm/answer/screen | 208 | 0% | +1% | 🟢 **−47%** |
| slotForm/answer/shared-name | 733 | +1% | 0% | 🟢 **−50%** |
| slotForm/answer/slot-question | 488 | +2% | +1% | 🟢 **−49%** |
| slotForm/answer/type | 426 | 0% | +3% | 🟢 **−36%** |
| slotForm/load/data | 1014 | +1% | +2% | 🟢 **−39%** |
| slotForm/load/data-again | 758 | 0% | +1% | 🟢 **−42%** |
| slotForm/load/merge | 363 | 0% | +2% | 🟢 **−52%** |
| slotForm/load/model | 2748 | +2% | +5% | 🟢 **−28%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-walk/answer/rows | +1% | −53%..+60% | +10% | +6% | −21% | −46% | 0% | 🔴 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-walk/answer/rows | +8% | −56%..+203% | −40% | +83% | +81% | −3% | +8% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −42% | −47%..−35% | −44% | −37% | −41% | −44% | −41% | 🟢 |
| complexLogic/answer/next3 | −22% | −28%..−17% | −21% | −20% | −24% | −26% | −21% | 🟢 |
| complexLogic/load/design | −27% | −29%..−26% | −28% | −28% | −28% | −27% | −26% | 🟢 |
| complexLogic/load/model | −29% | −30%..−28% | −29% | −29% | −29% | −30% | −28% | 🟢 |
| complexLogic/output/dispose | −28% | −35%..−21% | −34% | −24% | −28% | −28% | −29% | 🟢 |
| records-10k/load/data | −27% | −28%..−27% | −28% | −28% | −27% | −27% | −27% | 🟢 |
| records-10k/records/add-row@orders | −22% | −24%..−19% | −22% | −23% | −22% | −19% | −22% | 🟢 |
| records-10k/records/edit-cell@orders | −24% | −27%..−20% | −24% | −25% | −21% | −23% | −25% | 🟢 |
| records-10k/records/filter-change@orders | −22% | −25%..−18% | −20% | −24% | −22% | −21% | −21% | 🟢 |
| records-10k/records/filter-clear@orders | −24% | −27%..−22% | −24% | −23% | −25% | −26% | −25% | 🟢 |
| records-10k/records/filter-set@orders | −23% | −25%..−21% | −24% | −21% | −22% | −23% | −22% | 🟢 |
| records-10k/records/first-visit@orders | −22% | −25%..−19% | −22% | −23% | −23% | −19% | −23% | 🟢 |
| records-10k/records/last@orders | −32% | −34%..−30% | −32% | −31% | −31% | −32% | −34% | 🟢 |
| records-10k/records/next@orders | −33% | −38%..−30% | −38% | −33% | −35% | −33% | −33% | 🟢 |
| records-10k/records/prev@orders | −32% | −35%..−29% | −33% | −33% | −34% | −32% | −30% | 🟢 |
| records-10k/records/remove-row@orders | −24% | −26%..−23% | −25% | −24% | −24% | −24% | −25% | 🟢 |
| records-10k/records/sort-1@orders | −32% | −34%..−29% | −30% | −32% | −33% | −32% | −32% | 🟢 |
| records-10k/records/sort-3@orders | −28% | −29%..−24% | −26% | −26% | −27% | −26% | −29% | 🟢 |
| records-10k/records/sort-reverse@orders | −30% | −34%..−28% | −32% | −31% | −31% | −32% | −28% | 🟢 |
| records-1k/load/data | −24% | −26%..−20% | −22% | −25% | −23% | −24% | −23% | 🟢 |
| records-1k/records/filter-set@orders | −15% | −20%..−12% | −16% | −16% | −15% | −15% | −20% | 🟢 |
| records-1k/records/next@orders | −34% | −38%..−31% | −36% | −36% | −34% | −34% | −32% | 🟢 |
| records-1k/records/sort-1@orders | −21% | −24%..−18% | −21% | −20% | −20% | −21% | −24% | 🟢 |
| records-plain/records/sort-1@orders30 | −14% | −18%..−8% | −15% | −15% | −10% | −14% | −12% | 🟢 |
| slotForm/answer/cell | −55% | −57%..−53% | −55% | −55% | −57% | −56% | −54% | 🟢 |
| slotForm/answer/count-off | −52% | −57%..−48% | −56% | −52% | −52% | −52% | −51% | 🟢 |
| slotForm/answer/count-on | −43% | −44%..−41% | −43% | −42% | −44% | −42% | −42% | 🟢 |
| slotForm/answer/count-up | −44% | −45%..−43% | −44% | −45% | −45% | −43% | −44% | 🟢 |
| slotForm/answer/row-cell | −42% | −45%..−41% | −45% | −43% | −42% | −42% | −44% | 🟢 |
| slotForm/answer/screen | −47% | −49%..−44% | −48% | −47% | −47% | −46% | −45% | 🟢 |
| slotForm/answer/shared-name | −50% | −51%..−48% | −49% | −50% | −49% | −50% | −49% | 🟢 |
| slotForm/answer/slot-question | −49% | −52%..−46% | −50% | −47% | −50% | −50% | −48% | 🟢 |
| slotForm/answer/type | −36% | −41%..−31% | −39% | −38% | −33% | −37% | −35% | 🟢 |
| slotForm/load/data | −39% | −40%..−37% | −38% | −40% | −38% | −39% | −38% | 🟢 |
| slotForm/load/data-again | −42% | −43%..−41% | −42% | −42% | −42% | −43% | −42% | 🟢 |
| slotForm/load/merge | −52% | −54%..−50% | −51% | −52% | −53% | −51% | −53% | 🟢 |
| slotForm/load/model | −28% | −32%..−27% | −30% | −30% | −30% | −27% | −28% | 🟢 |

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
- slotForm/answer/cell (30D): conditionRuns 1715 → 1067 (work), expressionRuns 3811 → 2049 (work)
- slotForm/answer/count-off (30D): conditionRuns 8235 → 3807 (work), expressionRuns 6005 → 3322 (work)
- slotForm/answer/count-on (30D): conditionRuns 6632 → 3788 (work), expressionRuns 4999 → 3323 (work)
- slotForm/answer/count-up (30D): conditionRuns 1530 → 1080 (work), expressionRuns 3837 → 2334 (work)
- slotForm/answer/row-cell (30D): conditionRuns 1715 → 1391 (work), expressionRuns 4869 → 3197 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 134 (work)
- slotForm/answer/shared-name (30D): conditionRuns 1753 → 1105 (work), expressionRuns 4047 → 2161 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1608 (work)
- slotForm/answer/type (30D): expressionRuns 1240 → 640 (work)
- slotForm/load/data (30D): conditionRuns 4845 → 2167 (work), expressionRuns 3445 → 2084 (work), rowsCreated 24 → 6 (work), surveyWrites 167 → 80 (work)
- slotForm/load/data-again (30D): conditionRuns 4845 → 1977 (work), expressionRuns 3369 → 1928 (work), surveyWrites 167 → 95 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 988 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3296 (work), rowsCreated 120 → 6 (work)

Δ = today / build − 1.
