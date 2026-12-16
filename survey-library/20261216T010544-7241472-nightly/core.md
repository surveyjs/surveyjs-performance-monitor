# survey-library · core · 16.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49689527381

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 24.9 | 0% | −2% | 🟢 **−58%** |
| calculations/answer/next3 | 103 | 0% | +2% | 🟢 **−60%** |
| calculations/load/model | 212 | +1% | 0% | 🟢 **−23%** |
| complexLogic/answer/first | 166 | +1% | 🟢 **−16%** | 🟢 **−40%** |
| complexLogic/answer/next3 | 392 | +3% | 🟢 **−13%** | 🟢 **−28%** |
| complexLogic/load/design | 938 | +1% | 🟢 **−22%** | 🟢 **−24%** |
| complexLogic/load/model | 1597 | +1% | 🟢 **−26%** | 🟢 **−27%** |
| complexLogic/output/data ᶜ | 0.54 | +4% | −2% | +4% |
| complexLogic/output/dispose | 39.5 | −2% | 🟢 **−26%** | 🟢 **−21%** |
| complexLogic/output/toJSON | 65.4 | −1% | −6% | −10% |
| expressions/answer/first | 809 | 0% | −3% | −7% |
| expressions/answer/next3 | 1644 | +1% | −2% | −6% |
| expressions/load/model | 5356 | 0% | +1% | −2% |
| large/load/design | 448 | 0% | 0% | +4% |
| large/load/model | 684 | +1% | −1% | 🟢 **−13%** |
| large/output/data ᶜ | 0.07 | +17% | +8% | 0% |
| large/output/dispose | 45 | 0% | +4% | −5% |
| large/output/toJSON | 90.8 | −4% | +1% | 🟢 **−14%** |
| manyPages/load/model | 739 | +1% | −1% | −7% |
| manyPages/pages/last ᶜ | 8.16 | 0% | +2% | +1% |
| manyPages/pages/locale | 23.8 | −2% | −3% | −6% |
| manyPages/pages/next10 | 54 | −2% | −1% | +2% |
| manyPages/pages/prev | 27.2 | −3% | −3% | 0% |
| manyPages/pages/preview | 1142 | +2% | −2% | +1% |
| manyPages/pages/validate | 65.9 | −4% | −1% | +7% |
| records-10k/load/data | 510 | +1% | +1% | 🟢 **−59%** |
| records-10k/load/model | 64.1 | 0% | −1% | 🟢 **−32%** |
| records-10k/output/data ᶜ | 0.09 | −10% | 0% | +8% |
| records-10k/output/dispose ᶜ | 10.5 | +9% | +12% | +29% |
| records-10k/output/toJSON | 21 | +4% | +1% | +1% |
| records-10k/records/add-row@orders | 222 | 0% | +2% | 🟢 **−20%** |
| records-10k/records/edit-cell@orders | 282 | −1% | +1% | 🟢 **−15%** |
| records-10k/records/filter-change@orders | 351 | 0% | +2% | 🟢 **−13%** |
| records-10k/records/filter-clear@orders | 338 | 0% | +1% | 🟢 **−16%** |
| records-10k/records/filter-set@orders | 345 | 0% | +2% | 🟢 **−12%** |
| records-10k/records/first-visit@orders | 355 | −1% | +1% | 🟢 **−13%** |
| records-10k/records/last@orders | 130 | +2% | +2% | 🟢 **−25%** |
| records-10k/records/next@orders | 254 | 0% | +1% | 🟢 **−19%** |
| records-10k/records/prev@orders | 131 | −3% | +2% | 🟢 **−24%** |
| records-10k/records/remove-row@orders | 500 | 0% | +2% | 🟢 **−56%** |
| records-10k/records/sort-1@orders | 248 | 0% | +1% | 🟢 **−23%** |
| records-10k/records/sort-3@orders | 168 | +1% | +4% | 🟢 **−20%** |
| records-10k/records/sort-reverse@orders | 137 | −2% | +2% | 🟢 **−23%** |
| records-1k/load/data | 157 | +1% | −2% | 🟢 **−29%** |
| records-1k/load/model | 62.2 | +1% | −1% | 🟢 **−34%** |
| records-1k/records/filter-set@orders | 247 | 0% | 0% | −9% |
| records-1k/records/next@orders | 65.5 | 0% | +1% | −8% |
| records-1k/records/next@ordersPanel | 24.6 | +1% | 0% | 0% |
| records-1k/records/sort-1@orders | 53.4 | +1% | 0% | 🟢 **−10%** |
| records-1k/records/sort-1@ordersPanel | 25.1 | +3% | −1% | +4% |
| records-plain/records/next@panelsPaged | 20.1 | −2% | +2% | +3% |
| records-plain/records/sort-1@orders30 | 37.1 | +1% | +1% | −4% |
| records-plain/records/sort-1@ordersPaged | 24.4 | −3% | 0% | 0% |
| records-plain/records/sort-1@panels30 | 33.1 | −6% | +4% | −4% |
| records-plain/records/sort-1@panelsPaged | 28.7 | +1% | +3% | +3% |
| records-walk/answer/panels | 12.6 | +2% | −2% | 🟢 **−72%** |
| records-walk/answer/rows | 15 | 0% | +1% | 🟢 **−77%** |
| slotForm/answer/cell | 495 | 0% | 🟢 **−25%** | 🟢 **−89%** |
| slotForm/answer/count-off | 655 | 0% | 🟢 **−27%** | 🟢 **−84%** |
| slotForm/answer/count-on | 619 | 0% | 🟢 **−24%** | 🟢 **−68%** |
| slotForm/answer/count-up | 593 | −3% | 🟢 **−22%** | 🟢 **−85%** |
| slotForm/answer/row-cell | 789 | +2% | 🟢 **−26%** | 🟢 **−85%** |
| slotForm/answer/screen | 123 | +4% | 🟢 **−25%** | 🟢 **−52%** |
| slotForm/answer/shared-name | 548 | +1% | 🟢 **−24%** | 🟢 **−89%** |
| slotForm/answer/slot-question | 617 | 0% | 🟢 **−21%** | 🟢 **−52%** |
| slotForm/answer/type | 260 | +3% | 🟢 **−37%** | 🟢 **−54%** |
| slotForm/load/data | 1345 | 0% | 🟢 **−32%** | n/a¹ |
| slotForm/load/data-again | 1159 | 0% | 🟢 **−28%** | n/a² |
| slotForm/load/merge | 326 | +1% | 🟢 **−28%** | 🟢 **−57%** |
| slotForm/load/model | 2136 | 0% | 🟢 **−27%** | 🟢 **−32%** |

n/a:
- ¹ Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15
- ² timeout 300 s

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −16% | −22%..−11% | −19% | −14% | −20% | −18% | −14% | 🟢 |
| complexLogic/answer/next3 | −13% | −21%..−5% | −7% | −13% | −15% | −16% | −16% | 🟢 |
| complexLogic/load/design | −22% | −26%..−19% | −24% | −21% | −22% | −24% | −21% | 🟢 |
| complexLogic/load/model | −26% | −28%..−25% | −27% | −26% | −27% | −26% | −26% | 🟢 |
| complexLogic/output/dispose | −26% | −38%..−8% | −28% | −10% | −28% | −28% | −26% | 🟢 |
| slotForm/answer/cell | −25% | −29%..−22% | −28% | −25% | −24% | −25% | −27% | 🟢 |
| slotForm/answer/count-off | −27% | −31%..−22% | −23% | −29% | −26% | −28% | −27% | 🟢 |
| slotForm/answer/count-on | −24% | −27%..−22% | −26% | −23% | −25% | −24% | −24% | 🟢 |
| slotForm/answer/count-up | −22% | −26%..−16% | −22% | −22% | −24% | −17% | −21% | 🟢 |
| slotForm/answer/row-cell | −26% | −28%..−21% | −25% | −25% | −22% | −26% | −25% | 🟢 |
| slotForm/answer/screen | −25% | −28%..−22% | −26% | −26% | −24% | −27% | −24% | 🟢 |
| slotForm/answer/shared-name | −24% | −27%..−20% | −24% | −25% | −25% | −21% | −23% | 🟢 |
| slotForm/answer/slot-question | −21% | −23%..−18% | −19% | −21% | −22% | −19% | −21% | 🟢 |
| slotForm/answer/type | −37% | −43%..−30% | −41% | −35% | −34% | −39% | −34% | 🟢 |
| slotForm/load/data | −32% | −34%..−29% | −33% | −32% | −32% | −32% | −30% | 🟢 |
| slotForm/load/data-again | −28% | −30%..−25% | −26% | −27% | −28% | −28% | −27% | 🟢 |
| slotForm/load/merge | −28% | −30%..−26% | −29% | −28% | −28% | −26% | −28% | 🟢 |
| slotForm/load/model | −27% | −30%..−24% | −29% | −27% | −25% | −28% | −25% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −58% | −63%..−52% | −59% | −55% | −55% | −58% | −62% | 🟢 |
| calculations/answer/next3 | −60% | −61%..−58% | −59% | −60% | −60% | −60% | −59% | 🟢 |
| calculations/load/model | −23% | −26%..−19% | −22% | −23% | −21% | −22% | −25% | 🟢 |
| complexLogic/answer/first | −40% | −44%..−37% | −42% | −38% | −41% | −41% | −43% | 🟢 |
| complexLogic/answer/next3 | −28% | −32%..−26% | −30% | −30% | −28% | −28% | −29% | 🟢 |
| complexLogic/load/design | −24% | −27%..−21% | −27% | −24% | −23% | −24% | −23% | 🟢 |
| complexLogic/load/model | −27% | −29%..−26% | −27% | −28% | −27% | −28% | −27% | 🟢 |
| complexLogic/output/dispose | −21% | −25%..−18% | −22% | −22% | −20% | −20% | −24% | 🟢 |
| complexLogic/output/toJSON | −10% | −20%..−2% | −8% | −7% | −18% | −12% | −11% | 🔴 |
| large/load/model | −13% | −14%..−12% | −13% | −13% | −14% | −14% | −13% | 🟢 |
| large/output/toJSON | −14% | −22%..−5% | −10% | −10% | −15% | −14% | −19% | 🟢 |
| manyPages/pages/validate | +7% | −6%..+31% | +16% | +23% | +4% | +1% | +10% | 🔴 |
| records-10k/load/data | −59% | −60%..−58% | −59% | −60% | −60% | −60% | −59% | 🟢 |
| records-10k/load/model | −32% | −34%..−31% | −32% | −33% | −32% | −32% | −31% | 🟢 |
| records-10k/records/add-row@orders | −20% | −23%..−16% | −17% | −20% | −19% | −21% | −22% | 🟢 |
| records-10k/records/edit-cell@orders | −15% | −19%..−11% | −16% | −12% | −14% | −16% | −17% | 🟢 |
| records-10k/records/filter-change@orders | −13% | −15%..−11% | −14% | −13% | −12% | −14% | −12% | 🟢 |
| records-10k/records/filter-clear@orders | −16% | −18%..−15% | −17% | −15% | −16% | −17% | −16% | 🟢 |
| records-10k/records/filter-set@orders | −12% | −15%..−10% | −12% | −14% | −12% | −12% | −11% | 🟢 |
| records-10k/records/first-visit@orders | −13% | −15%..−11% | −11% | −14% | −12% | −14% | −14% | 🟢 |
| records-10k/records/last@orders | −25% | −28%..−21% | −23% | −26% | −25% | −22% | −25% | 🟢 |
| records-10k/records/next@orders | −19% | −20%..−17% | −18% | −18% | −20% | −18% | −19% | 🟢 |
| records-10k/records/prev@orders | −24% | −29%..−19% | −25% | −28% | −25% | −22% | −22% | 🟢 |
| records-10k/records/remove-row@orders | −56% | −59%..−53% | −56% | −56% | −58% | −55% | −55% | 🟢 |
| records-10k/records/sort-1@orders | −23% | −24%..−20% | −21% | −22% | −21% | −23% | −23% | 🟢 |
| records-10k/records/sort-3@orders | −20% | −23%..−17% | −19% | −22% | −19% | −19% | −21% | 🟢 |
| records-10k/records/sort-reverse@orders | −23% | −25%..−18% | −20% | −20% | −21% | −23% | −24% | 🟢 |
| records-1k/load/data | −29% | −34%..−25% | −31% | −28% | −32% | −27% | −29% | 🟢 |
| records-1k/load/model | −34% | −36%..−31% | −33% | −35% | −32% | −34% | −32% | 🟢 |
| records-1k/records/sort-1@orders | −10% | −13%..−6% | −8% | −10% | −11% | −11% | −8% | 🟢 |
| records-walk/answer/panels | −72% | −76%..−69% | −74% | −74% | −72% | −71% | −72% | 🟢 |
| records-walk/answer/rows | −77% | −79%..−75% | −77% | −78% | −76% | −76% | −78% | 🟢 |
| slotForm/answer/cell | −89% | −89%..−88% | −89% | −88% | −89% | −89% | −89% | 🟢 |
| slotForm/answer/count-off | −84% | −85%..−84% | −85% | −84% | −84% | −85% | −84% | 🟢 |
| slotForm/answer/count-on | −68% | −69%..−66% | −67% | −69% | −68% | −68% | −67% | 🟢 |
| slotForm/answer/count-up | −85% | −86%..−84% | −86% | −85% | −85% | −85% | −86% | 🟢 |
| slotForm/answer/row-cell | −85% | −86%..−83% | −86% | −85% | −84% | −85% | −85% | 🟢 |
| slotForm/answer/screen | −52% | −58%..−47% | −49% | −56% | −55% | −52% | −51% | 🟢 |
| slotForm/answer/shared-name | −89% | −90%..−88% | −90% | −89% | −89% | −89% | −89% | 🟢 |
| slotForm/answer/slot-question | −52% | −54%..−50% | −52% | −53% | −52% | −53% | −51% | 🟢 |
| slotForm/answer/type | −54% | −59%..−47% | −54% | −50% | −57% | −52% | −53% | 🟢 |
| slotForm/load/merge | −57% | −59%..−53% | −54% | −58% | −57% | −56% | −56% | 🟢 |
| slotForm/load/model | −32% | −37%..−26% | −29% | −33% | −32% | −35% | −29% | 🟢 |

## Counters (information)
- calculations/answer/first (30D): expressionRuns 184 → 182 (work)
- calculations/answer/next3 (30D): expressionRuns 526 → 522 (work)
- calculations/load/model (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work)
- complexLogic/answer/next3 (30D): conditionRuns 546 → 319 (work), expressionRuns 487 → 268 (work)
- complexLogic/load/model (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/model (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- records-10k/load/data (7D): expressionRuns 40756 → 40556 (work)
- records-10k/load/data (30D): conditionRuns 40040 → 20030 (work), expressionRuns 60770 → 40556 (work)
- records-10k/load/model (30D): expressionRuns 120 → 116 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/remove-row@orders (30D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40192 (work)
- records-1k/load/data (7D): expressionRuns 4756 → 4556 (work)
- records-1k/load/data (30D): conditionRuns 4040 → 2030 (work), expressionRuns 6770 → 4556 (work)
- records-1k/load/model (30D): expressionRuns 120 → 116 (work)
- records-walk/answer/panels (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- records-walk/answer/rows (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- slotForm/answer/cell (7D): expressionRuns 2525 → 2049 (work)
- slotForm/answer/cell (30D): conditionRuns 6860 → 1067 (work), expressionRuns 18052 → 2049 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/count-off (7D): expressionRuns 4034 → 3322 (work)
- slotForm/answer/count-off (30D): conditionRuns 10298 → 3807 (work), expressionRuns 16430 → 3322 (work), conditionsPasses 17 → 6 (work), surveyWrites 63 → 73 (work)
- slotForm/answer/count-on (7D): expressionRuns 3975 → 3323 (work)
- slotForm/answer/count-on (30D): conditionRuns 5950 → 3788 (work), expressionRuns 6892 → 3323 (work), conditionsPasses 7 → 5 (work), surveyWrites 55 → 71 (work)
- slotForm/answer/count-up (7D): expressionRuns 2810 → 2334 (work)
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2334 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/row-cell (7D): expressionRuns 3833 → 3197 (work)
- slotForm/answer/row-cell (30D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3197 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
- slotForm/answer/screen (7D): expressionRuns 254 → 134 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 134 (work)
- slotForm/answer/shared-name (7D): expressionRuns 2757 → 2161 (work)
- slotForm/answer/shared-name (30D): conditionRuns 9299 → 1105 (work), expressionRuns 25178 → 2161 (work), conditionsPasses 29 → 7 (work), surveyWrites 22 → 7 (work)
- slotForm/answer/slot-question (7D): expressionRuns 1964 → 1608 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1608 (work)
- slotForm/answer/type (7D): expressionRuns 1240 → 640 (work)
- slotForm/answer/type (30D): expressionRuns 1240 → 640 (work)
- slotForm/load/data (7D): expressionRuns 2392 → 2084 (work), rowsCreated 24 → 6 (work), surveyWrites 167 → 79 (work)
- slotForm/load/data-again (7D): expressionRuns 2224 → 1928 (work), surveyWrites 167 → 79 (work)
- slotForm/load/merge (7D): expressionRuns 1136 → 988 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 988 (work)
- slotForm/load/model (7D): expressionRuns 3740 → 3300 (work), rowsCreated 120 → 6 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3300 (work), rowsCreated 120 → 6 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
