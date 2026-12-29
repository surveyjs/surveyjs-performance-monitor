# survey-library · core · 29.12.2026 01:10 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52422941717

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 42.4 | −3% | +2% | 🟢 **−50%** |
| calculations/answer/next3 | 97.6 | −1% | −4% | 🟢 **−52%** |
| calculations/load/model | 257 | −3% | +6% | 🟢 **−20%** |
| complexLogic/answer/first | 196 | 0% | +2% | 🟢 **−38%** |
| complexLogic/answer/next3 | 609 | 0% | 0% | 🟢 **−26%** |
| complexLogic/load/design | 1658 | −1% | +2% | 🟢 **−21%** |
| complexLogic/load/model | 2697 | +1% | 0% | 🟢 **−23%** |
| complexLogic/output/data ᶜ | 0.39 | 0% | −7% | −3% |
| complexLogic/output/dispose | 37.3 | +4% | +1% | −24% |
| complexLogic/output/toJSON | 63.2 | +1% | −1% | −8% |
| expressions/answer/first | 668 | +1% | +2% | 🟢 **−11%** |
| expressions/answer/next3 | 1526 | −3% | −2% | +1% |
| expressions/load/model | 7511 | 0% | +1% | +1% |
| large/load/design | 464 | −2% | +3% | +6% |
| large/load/model | 809 | −2% | +3% | +5% |
| large/output/data ᶜ | 0.07 | 0% | 0% | 0% |
| large/output/dispose | 55.6 | +3% | +5% | +4% |
| large/output/toJSON | 87.8 | 0% | −2% | −2% |
| manyPages/load/model | 877 | −1% | +4% | +5% |
| manyPages/pages/last ᶜ | 8.23 | 0% | +2% | +1% |
| manyPages/pages/locale | 19.4 | −1% | +2% | +2% |
| manyPages/pages/next10 | 63.9 | 0% | +1% | +1% |
| manyPages/pages/prev | 37.5 | +2% | −2% | +1% |
| manyPages/pages/preview | 1553 | +1% | 0% | −2% |
| manyPages/pages/validate | 88.3 | 0% | 0% | +6% |
| records-10k/load/data | 513 | −1% | −1% | 🟢 **−25%** |
| records-10k/load/model | 82.7 | 0% | +2% | +7% |
| records-10k/output/data ᶜ | 0.12 | +9% | 0% | 0% |
| records-10k/output/dispose ᶜ | 10.6 | −4% | −14% | +11% |
| records-10k/output/toJSON | 25.3 | 0% | +1% | 0% |
| records-10k/records/add-row@orders | 379 | 0% | −1% | 🟢 **−24%** |
| records-10k/records/edit-cell@orders | 287 | 0% | −2% | 🟢 **−23%** |
| records-10k/records/filter-change@orders | 314 | −1% | −1% | 🟢 **−19%** |
| records-10k/records/filter-clear@orders | 383 | +1% | −1% | 🟢 **−24%** |
| records-10k/records/filter-set@orders | 302 | +2% | +1% | 🟢 **−22%** |
| records-10k/records/first-visit@orders | 313 | +1% | 0% | 🟢 **−22%** |
| records-10k/records/last@orders | 199 | +2% | −4% | 🟢 **−30%** |
| records-10k/records/next@orders | 190 | +2% | −1% | 🟢 **−32%** |
| records-10k/records/prev@orders | 226 | +3% | −4% | 🟢 **−30%** |
| records-10k/records/remove-row@orders | 465 | +1% | +1% | 🟢 **−21%** |
| records-10k/records/sort-1@orders | 184 | +2% | −4% | 🟢 **−30%** |
| records-10k/records/sort-3@orders | 156 | 0% | −3% | 🟢 **−25%** |
| records-10k/records/sort-reverse@orders | 240 | 0% | −5% | 🟢 **−29%** |
| records-1k/load/data | 178 | +1% | +3% | 🟢 **−23%** |
| records-1k/load/model | 87.6 | −3% | +3% | +6% |
| records-1k/records/filter-set@orders | 245 | +3% | +3% | 🟢 **−18%** |
| records-1k/records/next@orders | 75.9 | +3% | 0% | 🟢 **−35%** |
| records-1k/records/next@ordersPanel | 36.3 | +1% | +1% | −1% |
| records-1k/records/sort-1@orders | 44.3 | +3% | 0% | 🟢 **−22%** |
| records-1k/records/sort-1@ordersPanel | 24.8 | +1% | +1% | −2% |
| records-plain/records/next@panelsPaged | 20 | +2% | +2% | +5% |
| records-plain/records/sort-1@orders30 | 28 | +4% | +5% | 🟢 **−22%** |
| records-plain/records/sort-1@ordersPaged | 20.6 | 0% | +2% | −8% |
| records-plain/records/sort-1@panels30 | 55.8 | +2% | −1% | +1% |
| records-plain/records/sort-1@panelsPaged | 28.1 | +2% | −1% | +2% |
| records-walk/answer/panels | 12.4 | −2% | +11% | 🟢 **−71%** |
| records-walk/answer/rows | 19.5 | −2% | +10% | 🟢 **−73%** |
| slotForm/answer/cell | 954 | −2% | −2% | n/a¹ |
| slotForm/answer/count-off | 882 | +1% | −1% | 🟢 **−79%** |
| slotForm/answer/count-on | 623 | 0% | −1% | 🟢 **−62%** |
| slotForm/answer/count-up | 592 | −1% | −1% | 🟢 **−84%** |
| slotForm/answer/row-cell | 1021 | 0% | −4% | n/a¹ |
| slotForm/answer/screen | 130 | +2% | +1% | 🟢 **−51%** |
| slotForm/answer/shared-name | 961 | 0% | −2% | n/a¹ |
| slotForm/answer/slot-question | 464 | +1% | −1% | 🟢 **−49%** |
| slotForm/answer/type | 259 | +1% | 0% | 🟢 **−48%** |
| slotForm/load/data | 1411 | +2% | −1% | n/a² |
| slotForm/load/data-again | 1217 | 0% | +2% | n/a¹ |
| slotForm/load/merge | 447 | +1% | +3% | 🟢 **−54%** |
| slotForm/load/model | 1819 | 0% | −1% | 🟢 **−33%** |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −50% | −53%..−46% | −50% | −50% | −52% | −50% | −47% | 🟢 |
| calculations/answer/next3 | −52% | −55%..−50% | −55% | −52% | −51% | −53% | −54% | 🟢 |
| calculations/load/model | −20% | −23%..−15% | −22% | −17% | −21% | −19% | −17% | 🟢 |
| complexLogic/answer/first | −38% | −42%..−36% | −38% | −37% | −41% | −39% | −38% | 🟢 |
| complexLogic/answer/next3 | −26% | −30%..−22% | −27% | −28% | −24% | −29% | −25% | 🟢 |
| complexLogic/load/design | −21% | −22%..−20% | −21% | −21% | −20% | −20% | −20% | 🟢 |
| complexLogic/load/model | −23% | −25%..−21% | −22% | −24% | −22% | −23% | −23% | 🟢 |
| complexLogic/output/dispose | −24% | −44%..+9% | −10% | −14% | −26% | −40% | −16% | 🔴 |
| expressions/answer/first | −11% | −14%..−7% | −11% | −8% | −11% | −12% | −12% | 🟢 |
| records-10k/load/data | −25% | −27%..−23% | −25% | −24% | −26% | −26% | −24% | 🟢 |
| records-10k/records/add-row@orders | −24% | −26%..−21% | −25% | −24% | −24% | −22% | −23% | 🟢 |
| records-10k/records/edit-cell@orders | −23% | −27%..−16% | −21% | −22% | −18% | −24% | −25% | 🟢 |
| records-10k/records/filter-change@orders | −19% | −26%..−12% | −15% | −18% | −19% | −23% | −21% | 🟢 |
| records-10k/records/filter-clear@orders | −24% | −26%..−23% | −25% | −24% | −26% | −24% | −24% | 🟢 |
| records-10k/records/filter-set@orders | −22% | −25%..−20% | −23% | −21% | −22% | −23% | −23% | 🟢 |
| records-10k/records/first-visit@orders | −22% | −23%..−21% | −22% | −22% | −22% | −23% | −22% | 🟢 |
| records-10k/records/last@orders | −30% | −33%..−28% | −32% | −30% | −32% | −29% | −30% | 🟢 |
| records-10k/records/next@orders | −32% | −36%..−29% | −31% | −31% | −33% | −35% | −32% | 🟢 |
| records-10k/records/prev@orders | −30% | −34%..−26% | −29% | −31% | −33% | −29% | −28% | 🟢 |
| records-10k/records/remove-row@orders | −21% | −29%..−14% | −25% | −25% | −22% | −16% | −22% | 🟢 |
| records-10k/records/sort-1@orders | −30% | −31%..−29% | −30% | −29% | −30% | −29% | −30% | 🟢 |
| records-10k/records/sort-3@orders | −25% | −27%..−24% | −25% | −25% | −26% | −27% | −26% | 🟢 |
| records-10k/records/sort-reverse@orders | −29% | −32%..−26% | −29% | −31% | −28% | −30% | −27% | 🟢 |
| records-1k/load/data | −23% | −26%..−20% | −21% | −23% | −25% | −24% | −22% | 🟢 |
| records-1k/records/filter-set@orders | −18% | −21%..−15% | −20% | −20% | −17% | −16% | −17% | 🟢 |
| records-1k/records/next@orders | −35% | −36%..−32% | −35% | −33% | −34% | −36% | −35% | 🟢 |
| records-1k/records/sort-1@orders | −22% | −25%..−19% | −25% | −22% | −22% | −20% | −22% | 🟢 |
| records-plain/records/sort-1@orders30 | −22% | −24%..−20% | −22% | −21% | −23% | −21% | −22% | 🟢 |
| records-walk/answer/panels | −71% | −73%..−70% | −71% | −72% | −70% | −71% | −71% | 🟢 |
| records-walk/answer/rows | −73% | −76%..−70% | −72% | −73% | −73% | −76% | −72% | 🟢 |
| slotForm/answer/count-off | −79% | −80%..−79% | −79% | −79% | −80% | −79% | −79% | 🟢 |
| slotForm/answer/count-on | −62% | −63%..−61% | −63% | −62% | −62% | −62% | −62% | 🟢 |
| slotForm/answer/count-up | −84% | −85%..−83% | −84% | −84% | −84% | −84% | −84% | 🟢 |
| slotForm/answer/screen | −51% | −54%..−44% | −51% | −50% | −49% | −51% | −45% | 🟢 |
| slotForm/answer/slot-question | −49% | −50%..−48% | −48% | −48% | −49% | −49% | −50% | 🟢 |
| slotForm/answer/type | −48% | −58%..−33% | −53% | −41% | −42% | −45% | −53% | 🟢 |
| slotForm/load/merge | −54% | −55%..−52% | −53% | −53% | −54% | −54% | −55% | 🟢 |
| slotForm/load/model | −33% | −34%..−30% | −32% | −33% | −31% | −34% | −32% | 🟢 |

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
- slotForm/answer/count-off (30D): conditionRuns 10298 → 3807 (work), expressionRuns 16430 → 3322 (work), conditionsPasses 17 → 6 (work), surveyWrites 63 → 73 (work)
- slotForm/answer/count-on (30D): conditionRuns 5950 → 3788 (work), expressionRuns 6892 → 3323 (work), conditionsPasses 7 → 5 (work), surveyWrites 55 → 71 (work)
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2334 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 134 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1608 (work)
- slotForm/answer/type (30D): expressionRuns 1240 → 640 (work)
- slotForm/load/data (7D): surveyWrites 95 → 80 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 988 (work)
- slotForm/load/model (7D): expressionRuns 3300 → 3296 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3296 (work), rowsCreated 120 → 6 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
