# survey-library · core · 25.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51698862174

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 23 | −1% | −4% | 🟢 **−55%** |
| calculations/answer/next3 | 79.4 | −2% | −3% | 🟢 **−52%** |
| calculations/load/model | 451 | +3% | +4% | 🟢 **−18%** |
| complexLogic/answer/first | 191 | −1% | +3% | 🟢 **−42%** |
| complexLogic/answer/next3 | 481 | 0% | −1% | 🟢 **−29%** |
| complexLogic/load/design | 1555 | +2% | +3% | 🟢 **−21%** |
| complexLogic/load/model | 2672 | 0% | +3% | 🟢 **−25%** |
| complexLogic/output/data ᶜ | 0.55 | −4% | +2% | +10% |
| complexLogic/output/dispose | 37 | −3% | +1% | 🟢 **−30%** |
| complexLogic/output/toJSON | 63.4 | 0% | −1% | −7% |
| expressions/answer/first | 1011 | +1% | 0% | 🟢 **−19%** |
| expressions/answer/next3 | 1569 | +2% | 0% | 🟢 **−15%** |
| expressions/load/model | 5360 | +2% | 0% | −5% |
| large/load/design | 512 | +5% | +3% | +7% |
| large/load/model | 754 | +3% | +3% | +1% |
| large/output/data ᶜ | 0.08 | 0% | 0% | 0% |
| large/output/dispose | 46.4 | +5% | +2% | +4% |
| large/output/toJSON | 112 | 0% | +1% | −2% |
| manyPages/load/model | 763 | +4% | +2% | +6% |
| manyPages/pages/last ᶜ | 12.8 | +3% | 0% | −20% |
| manyPages/pages/locale | 31 | −3% | +1% | 0% |
| manyPages/pages/next10 | 65.9 | +2% | +2% | −1% |
| manyPages/pages/prev | 21.5 | +2% | +3% | −1% |
| manyPages/pages/preview | 1130 | −1% | −1% | −5% |
| manyPages/pages/validate | 66.4 | −5% | −2% | +1% |
| records-10k/load/data | 717 | −2% | +2% | 🟢 **−26%** |
| records-10k/load/model | 84.9 | +5% | +5% | +3% |
| records-10k/output/data ᶜ | 0.1 | 0% | 0% | 0% |
| records-10k/output/dispose ᶜ | 11.8 | −3% | 0% | −8% |
| records-10k/output/toJSON | 22.5 | −1% | −1% | +2% |
| records-10k/records/add-row@orders | 295 | +1% | −1% | 🟢 **−22%** |
| records-10k/records/edit-cell@orders | 258 | 0% | −9% | 🟢 **−21%** |
| records-10k/records/filter-change@orders | 304 | −1% | 🟢 **−12%** | 🟢 **−21%** |
| records-10k/records/filter-clear@orders | 489 | +2% | 🟢 **−10%** | 🟢 **−23%** |
| records-10k/records/filter-set@orders | 420 | +2% | 🟢 **−9%** | 🟢 **−21%** |
| records-10k/records/first-visit@orders | 330 | −1% | −9% | 🟢 **−20%** |
| records-10k/records/last@orders | 116 | −1% | −4% | 🟢 **−29%** |
| records-10k/records/next@orders | 134 | 0% | 🟢 **−12%** | 🟢 **−30%** |
| records-10k/records/prev@orders | 124 | −1% | −3% | 🟢 **−28%** |
| records-10k/records/remove-row@orders | 448 | 0% | −6% | 🟢 **−23%** |
| records-10k/records/sort-1@orders | 133 | 0% | −5% | 🟢 **−27%** |
| records-10k/records/sort-3@orders | 165 | +1% | −6% | 🟢 **−24%** |
| records-10k/records/sort-reverse@orders | 131 | 0% | −3% | 🟢 **−26%** |
| records-1k/load/data | 289 | −2% | 0% | 🟢 **−20%** |
| records-1k/load/model | 84.8 | +4% | +3% | +1% |
| records-1k/records/filter-set@orders | 297 | 0% | 🟢 **−17%** | 🟢 **−19%** |
| records-1k/records/next@orders | 66 | −1% | 🟢 **−28%** | 🟢 **−34%** |
| records-1k/records/next@ordersPanel | 21.7 | 0% | −4% | −8% |
| records-1k/records/sort-1@orders | 45.9 | −2% | 🟢 **−14%** | 🟢 **−23%** |
| records-1k/records/sort-1@ordersPanel | 23.3 | −3% | −4% | −4% |
| records-plain/records/next@panelsPaged | 29.6 | 0% | −1% | +5% |
| records-plain/records/sort-1@orders30 | 41.9 | +4% | 🟢 **−14%** | 🟢 **−19%** |
| records-plain/records/sort-1@ordersPaged | 35.3 | +1% | −6% | −8% |
| records-plain/records/sort-1@panels30 | 36.4 | 0% | −2% | −2% |
| records-plain/records/sort-1@panelsPaged | 22 | +7% | −4% | +6% |
| records-walk/answer/panels | 14.4 | +3% | +2% | 🟢 **−68%** |
| records-walk/answer/rows | 22.1 | +1% | −4% | 🟢 **−77%** |
| slotForm/answer/cell | 504 | +2% | +1% | 🟢 **−89%** |
| slotForm/answer/count-off | 903 | +2% | +8% | 🟢 **−80%** |
| slotForm/answer/count-on | 573 | 0% | +2% | 🟢 **−65%** |
| slotForm/answer/count-up | 545 | −1% | +1% | 🟢 **−88%** |
| slotForm/answer/row-cell | 631 | 0% | −2% | 🟢 **−86%** |
| slotForm/answer/screen | 113 | +1% | +5% | 🟢 **−53%** |
| slotForm/answer/shared-name | 987 | 0% | +2% | n/a¹ |
| slotForm/answer/slot-question | 618 | +2% | +2% | 🟢 **−51%** |
| slotForm/answer/type | 400 | +1% | +1% | 🟢 **−47%** |
| slotForm/load/data | 1108 | +1% | +2% | n/a² |
| slotForm/load/data-again | 1150 | +1% | +4% | n/a¹ |
| slotForm/load/merge | 356 | +2% | +2% | 🟢 **−51%** |
| slotForm/load/model | 2881 | +2% | −2% | 🟢 **−31%** |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/records/filter-change@orders | −12% | −14%..−8% | −13% | −11% | −9% | −11% | −12% | 🟢 |
| records-10k/records/filter-clear@orders | −10% | −13%..−6% | −10% | −7% | −9% | −10% | −12% | 🟢 |
| records-10k/records/filter-set@orders | −9% | −13%..−5% | −10% | −10% | −12% | −8% | −7% | 🟢 |
| records-10k/records/next@orders | −12% | −15%..−7% | −11% | −9% | −12% | −14% | −11% | 🟢 |
| records-1k/records/filter-set@orders | −17% | −20%..−14% | −18% | −18% | −18% | −15% | −17% | 🟢 |
| records-1k/records/next@orders | −28% | −32%..−25% | −30% | −28% | −26% | −27% | −30% | 🟢 |
| records-1k/records/sort-1@orders | −14% | −19%..−8% | −13% | −10% | −18% | −15% | −14% | 🟢 |
| records-plain/records/sort-1@orders30 | −14% | −18%..−11% | −12% | −16% | −13% | −16% | −15% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −55% | −57%..−53% | −55% | −55% | −54% | −55% | −57% | 🟢 |
| calculations/answer/next3 | −52% | −55%..−47% | −49% | −49% | −53% | −52% | −52% | 🟢 |
| calculations/load/model | −18% | −20%..−16% | −18% | −18% | −18% | −19% | −20% | 🟢 |
| complexLogic/answer/first | −42% | −47%..−33% | −43% | −35% | −42% | −42% | −41% | 🟢 |
| complexLogic/answer/next3 | −29% | −32%..−27% | −31% | −28% | −28% | −30% | −30% | 🟢 |
| complexLogic/load/design | −21% | −24%..−19% | −23% | −23% | −21% | −21% | −22% | 🟢 |
| complexLogic/load/model | −25% | −25%..−24% | −24% | −24% | −25% | −25% | −24% | 🟢 |
| complexLogic/output/dispose | −30% | −41%..−12% | −30% | −33% | −14% | −33% | −28% | 🟢 |
| expressions/answer/first | −19% | −21%..−16% | −19% | −17% | −20% | −20% | −18% | 🟢 |
| expressions/answer/next3 | −15% | −17%..−12% | −13% | −16% | −14% | −14% | −16% | 🟢 |
| records-10k/load/data | −26% | −28%..−23% | −25% | −24% | −25% | −28% | −25% | 🟢 |
| records-10k/records/add-row@orders | −22% | −23%..−18% | −20% | −19% | −22% | −22% | −20% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −23%..−19% | −20% | −21% | −20% | −22% | −21% | 🟢 |
| records-10k/records/filter-change@orders | −21% | −23%..−20% | −21% | −21% | −21% | −21% | −23% | 🟢 |
| records-10k/records/filter-clear@orders | −23% | −26%..−20% | −23% | −21% | −25% | −22% | −23% | 🟢 |
| records-10k/records/filter-set@orders | −21% | −23%..−19% | −23% | −20% | −20% | −20% | −21% | 🟢 |
| records-10k/records/first-visit@orders | −20% | −25%..−14% | −18% | −21% | −22% | −22% | −16% | 🟢 |
| records-10k/records/last@orders | −29% | −32%..−27% | −27% | −29% | −31% | −30% | −29% | 🟢 |
| records-10k/records/next@orders | −30% | −33%..−27% | −28% | −29% | −30% | −31% | −32% | 🟢 |
| records-10k/records/prev@orders | −28% | −30%..−26% | −29% | −28% | −28% | −26% | −28% | 🟢 |
| records-10k/records/remove-row@orders | −23% | −24%..−22% | −23% | −23% | −22% | −23% | −22% | 🟢 |
| records-10k/records/sort-1@orders | −27% | −32%..−21% | −23% | −29% | −28% | −26% | −29% | 🟢 |
| records-10k/records/sort-3@orders | −24% | −27%..−20% | −25% | −22% | −22% | −24% | −25% | 🟢 |
| records-10k/records/sort-reverse@orders | −26% | −28%..−24% | −26% | −26% | −27% | −27% | −25% | 🟢 |
| records-1k/load/data | −20% | −21%..−15% | −19% | −17% | −18% | −16% | −20% | 🟢 |
| records-1k/records/filter-set@orders | −19% | −21%..−18% | −20% | −20% | −20% | −20% | −18% | 🟢 |
| records-1k/records/next@orders | −34% | −38%..−31% | −33% | −36% | −36% | −33% | −35% | 🟢 |
| records-1k/records/sort-1@orders | −23% | −29%..−18% | −21% | −28% | −23% | −24% | −23% | 🟢 |
| records-plain/records/sort-1@orders30 | −19% | −23%..−16% | −17% | −20% | −20% | −21% | −18% | 🟢 |
| records-walk/answer/panels | −68% | −71%..−64% | −70% | −65% | −68% | −67% | −67% | 🟢 |
| records-walk/answer/rows | −77% | −78%..−74% | −77% | −77% | −77% | −77% | −75% | 🟢 |
| slotForm/answer/cell | −89% | −90%..−88% | −90% | −88% | −89% | −88% | −88% | 🟢 |
| slotForm/answer/count-off | −80% | −81%..−80% | −81% | −81% | −81% | −80% | −80% | 🟢 |
| slotForm/answer/count-on | −65% | −66%..−62% | −65% | −63% | −65% | −64% | −65% | 🟢 |
| slotForm/answer/count-up | −88% | −89%..−86% | −88% | −88% | −88% | −87% | −87% | 🟢 |
| slotForm/answer/row-cell | −86% | −87%..−86% | −87% | −87% | −87% | −86% | −86% | 🟢 |
| slotForm/answer/screen | −53% | −58%..−49% | −57% | −53% | −51% | −55% | −53% | 🟢 |
| slotForm/answer/slot-question | −51% | −53%..−49% | −51% | −50% | −50% | −53% | −51% | 🟢 |
| slotForm/answer/type | −47% | −51%..−44% | −48% | −46% | −47% | −50% | −49% | 🟢 |
| slotForm/load/merge | −51% | −53%..−50% | −52% | −51% | −53% | −51% | −51% | 🟢 |
| slotForm/load/model | −31% | −34%..−29% | −32% | −33% | −32% | −29% | −32% | 🟢 |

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
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work)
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
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2334 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/row-cell (30D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3197 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 134 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1608 (work)
- slotForm/answer/type (30D): expressionRuns 1240 → 640 (work)
- slotForm/load/data (7D): surveyWrites 79 → 80 (work)
- slotForm/load/data-again (7D): surveyWrites 79 → 95 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 988 (work)
- slotForm/load/model (7D): expressionRuns 3300 → 3296 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3296 (work), rowsCreated 120 → 6 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
