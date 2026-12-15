# survey-library · core · 15.12.2026 01:11 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49435951165

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 22.7 | 0% | −5% | 🟢 **−59%** |
| calculations/answer/next3 | 82.4 | +2% | −2% | 🟢 **−57%** |
| calculations/load/model | 272 | 0% | −1% | 🟢 **−23%** |
| complexLogic/answer/first | 247 | +1% | 🟢 **−11%** | 🟢 **−36%** |
| complexLogic/answer/next3 | 587 | +1% | 🟢 **−12%** | 🟢 **−27%** |
| complexLogic/load/design | 1551 | 0% | 🟢 **−24%** | 🟢 **−23%** |
| complexLogic/load/model | 1606 | 0% | 🟢 **−26%** | 🟢 **−27%** |
| complexLogic/output/data ᶜ | 0.32 | −3% | −3% | 0% |
| complexLogic/output/dispose | 38.1 | +5% | 🟢 **−27%** | 🟢 **−23%** |
| complexLogic/output/toJSON | 106 | +2% | −3% | −7% |
| expressions/answer/first | 792 | +1% | +2% | −8% |
| expressions/answer/next3 | 1564 | 0% | −2% | −8% |
| expressions/load/model | 6097 | −1% | +2% | −3% |
| large/load/design | 581 | −1% | 0% | +6% |
| large/load/model | 668 | −1% | 0% | 🟢 **−12%** |
| large/output/data ᶜ | 0.07 | 0% | 0% | 0% |
| large/output/dispose | 47.5 | +1% | −5% | −3% |
| large/output/toJSON | 90.3 | +2% | +1% | 🟢 **−13%** |
| manyPages/load/model | 1121 | −1% | 0% | −6% |
| manyPages/pages/last ᶜ | 8.36 | −6% | +2% | −3% |
| manyPages/pages/locale | 26.7 | +1% | −1% | −3% |
| manyPages/pages/next10 | 64.3 | −2% | −1% | −1% |
| manyPages/pages/prev | 20.8 | −1% | −1% | −2% |
| manyPages/pages/preview | 934 | +2% | −3% | +1% |
| manyPages/pages/validate | 64.6 | −3% | −3% | −4% |
| records-10k/load/data | 508 | −2% | +1% | 🟢 **−59%** |
| records-10k/load/model | 64.8 | +1% | +1% | 🟢 **−33%** |
| records-10k/output/data ᶜ | 0.12 | 0% | −8% | +9% |
| records-10k/output/dispose ᶜ | 13.2 | 0% | +2% | 0% |
| records-10k/output/toJSON | 21.1 | 0% | +1% | −2% |
| records-10k/records/add-row@orders | 386 | +1% | 0% | 🟢 **−19%** |
| records-10k/records/edit-cell@orders | 483 | 0% | +1% | 🟢 **−17%** |
| records-10k/records/filter-change@orders | 346 | +1% | +1% | 🟢 **−13%** |
| records-10k/records/filter-clear@orders | 325 | +1% | +1% | 🟢 **−15%** |
| records-10k/records/filter-set@orders | 564 | 0% | +2% | 🟢 **−14%** |
| records-10k/records/first-visit@orders | 356 | +1% | 0% | 🟢 **−13%** |
| records-10k/records/last@orders | 123 | −2% | +4% | 🟢 **−25%** |
| records-10k/records/next@orders | 147 | +1% | +1% | 🟢 **−22%** |
| records-10k/records/prev@orders | 183 | −2% | +3% | 🟢 **−23%** |
| records-10k/records/remove-row@orders | 501 | 0% | +3% | 🟢 **−55%** |
| records-10k/records/sort-1@orders | 137 | 0% | +2% | 🟢 **−24%** |
| records-10k/records/sort-3@orders | 269 | +1% | +1% | 🟢 **−20%** |
| records-10k/records/sort-reverse@orders | 143 | 0% | +1% | 🟢 **−22%** |
| records-1k/load/data | 142 | +1% | 0% | 🟢 **−27%** |
| records-1k/load/model | 82.4 | −1% | 0% | 🟢 **−35%** |
| records-1k/records/filter-set@orders | 370 | −1% | 0% | −9% |
| records-1k/records/next@orders | 70.4 | 0% | +1% | −7% |
| records-1k/records/next@ordersPanel | 23.7 | −2% | 0% | +6% |
| records-1k/records/sort-1@orders | 55.9 | 0% | +1% | 🟢 **−9%** |
| records-1k/records/sort-1@ordersPanel | 22.2 | +2% | 0% | −3% |
| records-plain/records/next@panelsPaged | 20.2 | 0% | +5% | +4% |
| records-plain/records/sort-1@orders30 | 35.3 | −2% | +3% | −2% |
| records-plain/records/sort-1@ordersPaged | 22.2 | −1% | +2% | +1% |
| records-plain/records/sort-1@panels30 | 55.5 | −2% | +3% | 0% |
| records-plain/records/sort-1@panelsPaged | 38.4 | 0% | +4% | +1% |
| records-walk/answer/panels | 13.8 | 0% | +2% | 🟢 **−68%** |
| records-walk/answer/rows | 18.3 | −2% | +1% | 🟢 **−74%** |
| slotForm/answer/cell | 518 | 0% | 🟢 **−25%** | 🟢 **−89%** |
| slotForm/answer/count-off | 1106 | +1% | 🟢 **−21%** | n/a¹ |
| slotForm/answer/count-on | 626 | +1% | 🟢 **−25%** | 🟢 **−67%** |
| slotForm/answer/count-up | 750 | 0% | 🟢 **−23%** | 🟢 **−86%** |
| slotForm/answer/row-cell | 1019 | −1% | 🟢 **−21%** | n/a¹ |
| slotForm/answer/screen | 203 | −3% | 🟢 **−19%** | 🟢 **−50%** |
| slotForm/answer/shared-name | 934 | 0% | 🟢 **−24%** | n/a¹ |
| slotForm/answer/slot-question | 347 | −1% | 🟢 **−24%** | 🟢 **−55%** |
| slotForm/answer/type | 295 | −1% | 🟢 **−35%** | 🟢 **−50%** |
| slotForm/load/data | 889 | +1% | 🟢 **−34%** | n/a² |
| slotForm/load/data-again | 647 | +1% | 🟢 **−29%** | 🟢 **−95%** |
| slotForm/load/merge | 250 | 0% | 🟢 **−31%** | 🟢 **−59%** |
| slotForm/load/model | 2179 | 0% | 🟢 **−29%** | 🟢 **−32%** |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −11% | −14%..−9% | −11% | −13% | −11% | −11% | −11% | 🟢 |
| complexLogic/answer/next3 | −12% | −13%..−10% | −11% | −12% | −12% | −11% | −13% | 🟢 |
| complexLogic/load/design | −24% | −25%..−22% | −23% | −24% | −24% | −23% | −25% | 🟢 |
| complexLogic/load/model | −26% | −28%..−24% | −27% | −26% | −27% | −25% | −26% | 🟢 |
| complexLogic/output/dispose | −27% | −33%..−23% | −31% | −29% | −24% | −26% | −29% | 🟢 |
| slotForm/answer/cell | −25% | −26%..−23% | −24% | −25% | −25% | −24% | −25% | 🟢 |
| slotForm/answer/count-off | −21% | −22%..−20% | −22% | −21% | −21% | −21% | −20% | 🟢 |
| slotForm/answer/count-on | −25% | −28%..−22% | −27% | −25% | −25% | −25% | −23% | 🟢 |
| slotForm/answer/count-up | −23% | −26%..−21% | −23% | −23% | −24% | −23% | −25% | 🟢 |
| slotForm/answer/row-cell | −21% | −22%..−20% | −21% | −21% | −21% | −21% | −20% | 🟢 |
| slotForm/answer/screen | −19% | −22%..−13% | −16% | −21% | −18% | −17% | −15% | 🟢 |
| slotForm/answer/shared-name | −24% | −27%..−19% | −26% | −24% | −23% | −23% | −20% | 🟢 |
| slotForm/answer/slot-question | −24% | −28%..−20% | −26% | −24% | −21% | −25% | −26% | 🟢 |
| slotForm/answer/type | −35% | −38%..−34% | −36% | −36% | −35% | −35% | −37% | 🟢 |
| slotForm/load/data | −34% | −37%..−31% | −32% | −34% | −35% | −35% | −35% | 🟢 |
| slotForm/load/data-again | −29% | −33%..−24% | −27% | −27% | −32% | −27% | −30% | 🟢 |
| slotForm/load/merge | −31% | −34%..−27% | −33% | −30% | −29% | −29% | −32% | 🟢 |
| slotForm/load/model | −29% | −32%..−24% | −29% | −29% | −30% | −25% | −28% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −59% | −63%..−54% | −60% | −59% | −56% | −57% | −62% | 🟢 |
| calculations/answer/next3 | −57% | −62%..−51% | −53% | −58% | −57% | −57% | −60% | 🟢 |
| calculations/load/model | −23% | −27%..−20% | −22% | −24% | −25% | −25% | −21% | 🟢 |
| complexLogic/answer/first | −36% | −39%..−34% | −38% | −36% | −37% | −35% | −36% | 🟢 |
| complexLogic/answer/next3 | −27% | −30%..−23% | −27% | −27% | −28% | −27% | −24% | 🟢 |
| complexLogic/load/design | −23% | −24%..−22% | −22% | −23% | −22% | −23% | −23% | 🟢 |
| complexLogic/load/model | −27% | −29%..−26% | −27% | −28% | −27% | −26% | −28% | 🟢 |
| complexLogic/output/dispose | −23% | −25%..−19% | −23% | −24% | −20% | −22% | −21% | 🟢 |
| large/load/model | −12% | −15%..−9% | −12% | −11% | −14% | −11% | −11% | 🟢 |
| large/output/toJSON | −13% | −20%..−4% | −6% | −11% | −16% | −16% | −14% | 🟢 |
| records-10k/load/data | −59% | −60%..−58% | −59% | −60% | −59% | −59% | −59% | 🟢 |
| records-10k/load/model | −33% | −38%..−27% | −35% | −35% | −31% | −29% | −33% | 🟢 |
| records-10k/records/add-row@orders | −19% | −21%..−15% | −18% | −19% | −17% | −17% | −20% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −21%..−12% | −15% | −15% | −18% | −14% | −19% | 🟢 |
| records-10k/records/filter-change@orders | −13% | −15%..−12% | −13% | −14% | −12% | −13% | −13% | 🟢 |
| records-10k/records/filter-clear@orders | −15% | −20%..−11% | −18% | −14% | −18% | −14% | −13% | 🟢 |
| records-10k/records/filter-set@orders | −14% | −15%..−12% | −14% | −13% | −14% | −13% | −14% | 🟢 |
| records-10k/records/first-visit@orders | −13% | −16%..−9% | −15% | −13% | −11% | −13% | −11% | 🟢 |
| records-10k/records/last@orders | −25% | −30%..−21% | −25% | −27% | −23% | −28% | −24% | 🟢 |
| records-10k/records/next@orders | −22% | −26%..−19% | −21% | −21% | −25% | −21% | −23% | 🟢 |
| records-10k/records/prev@orders | −23% | −27%..−20% | −24% | −26% | −21% | −23% | −23% | 🟢 |
| records-10k/records/remove-row@orders | −55% | −56%..−55% | −55% | −55% | −55% | −56% | −55% | 🟢 |
| records-10k/records/sort-1@orders | −24% | −29%..−19% | −28% | −22% | −25% | −22% | −23% | 🟢 |
| records-10k/records/sort-3@orders | −20% | −23%..−16% | −20% | −18% | −19% | −22% | −19% | 🟢 |
| records-10k/records/sort-reverse@orders | −22% | −24%..−21% | −21% | −22% | −22% | −22% | −23% | 🟢 |
| records-1k/load/data | −27% | −29%..−24% | −27% | −27% | −27% | −26% | −25% | 🟢 |
| records-1k/load/model | −35% | −37%..−32% | −33% | −34% | −36% | −34% | −34% | 🟢 |
| records-1k/records/sort-1@orders | −9% | −14%..−5% | −10% | −7% | −12% | −6% | −10% | 🟢 |
| records-walk/answer/panels | −68% | −71%..−64% | −68% | −68% | −67% | −66% | −70% | 🟢 |
| records-walk/answer/rows | −74% | −77%..−70% | −72% | −76% | −74% | −75% | −72% | 🟢 |
| slotForm/answer/cell | −89% | −90%..−88% | −89% | −89% | −89% | −89% | −89% | 🟢 |
| slotForm/answer/count-on | −67% | −68%..−66% | −67% | −67% | −67% | −68% | −67% | 🟢 |
| slotForm/answer/count-up | −86% | −86%..−85% | −85% | −86% | −86% | −86% | −86% | 🟢 |
| slotForm/answer/screen | −50% | −53%..−46% | −50% | −51% | −47% | −51% | −49% | 🟢 |
| slotForm/answer/slot-question | −55% | −56%..−53% | −55% | −54% | −55% | −55% | −53% | 🟢 |
| slotForm/answer/type | −50% | −56%..−42% | −43% | −51% | −48% | −52% | −51% | 🟢 |
| slotForm/load/data-again | −95% | −95%..−95% | −95% | −95% | −95% | −95% | −95% | 🟢 |
| slotForm/load/merge | −59% | −62%..−56% | −59% | −57% | −61% | −58% | −58% | 🟢 |
| slotForm/load/model | −32% | −34%..−30% | −32% | −33% | −31% | −32% | −34% | 🟢 |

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
- slotForm/answer/count-on (7D): expressionRuns 3975 → 3323 (work)
- slotForm/answer/count-on (30D): conditionRuns 5950 → 3788 (work), expressionRuns 6892 → 3323 (work), conditionsPasses 7 → 5 (work), surveyWrites 55 → 71 (work)
- slotForm/answer/count-up (7D): expressionRuns 2810 → 2334 (work)
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2334 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/row-cell (7D): expressionRuns 3833 → 3197 (work)
- slotForm/answer/screen (7D): expressionRuns 254 → 134 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 134 (work)
- slotForm/answer/shared-name (7D): expressionRuns 2757 → 2161 (work)
- slotForm/answer/slot-question (7D): expressionRuns 1964 → 1608 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1608 (work)
- slotForm/answer/type (7D): expressionRuns 1240 → 640 (work)
- slotForm/answer/type (30D): expressionRuns 1240 → 640 (work)
- slotForm/load/data (7D): expressionRuns 2392 → 2084 (work), rowsCreated 24 → 6 (work), surveyWrites 167 → 79 (work)
- slotForm/load/data-again (7D): expressionRuns 2224 → 1928 (work), surveyWrites 167 → 79 (work)
- slotForm/load/data-again (30D): conditionRuns 25525 → 1977 (work), expressionRuns 65152 → 1928 (work), conditionsPasses 67 → 3 (work), surveyWrites 214 → 79 (work)
- slotForm/load/merge (7D): expressionRuns 1136 → 988 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 988 (work)
- slotForm/load/model (7D): expressionRuns 3740 → 3300 (work), rowsCreated 120 → 6 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3300 (work), rowsCreated 120 → 6 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
