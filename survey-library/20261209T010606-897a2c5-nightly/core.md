# survey-library · core · 09.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48201850389

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 45.4 | 0% | +3% | 🟢 **−50%** |
| calculations/answer/next3 | 57.3 | +3% | +1% | 🟢 **−67%** |
| calculations/load/model | 449 | +1% | +1% | 🟢 **−19%** |
| complexLogic/answer/first | 188 | +1% | −1% | 🟢 **−32%** |
| complexLogic/answer/next3 | 571 | 0% | 0% | 🟢 **−19%** |
| complexLogic/load/design | 1245 | 0% | +1% | −2% |
| complexLogic/load/model | 3394 | 0% | 0% | −4% |
| complexLogic/output/data ᶜ | 0.29 | 0% | 0% | 0% |
| complexLogic/output/dispose | 52.5 | 0% | +2% | +3% |
| complexLogic/output/toJSON | 107 | 0% | +2% | −4% |
| expressions/answer/first | 780 | −1% | 0% | 🟢 **−13%** |
| expressions/answer/next3 | 1581 | +2% | +1% | 🟢 **−9%** |
| expressions/load/model | 7680 | 0% | 0% | −4% |
| large/load/design | 453 | −1% | −1% | +4% |
| large/load/model | 1243 | +1% | +1% | 🟢 **−14%** |
| large/output/data ᶜ | 0.07 | 0% | 0% | 0% |
| large/output/dispose | 43 | 0% | +1% | 0% |
| large/output/toJSON | 102 | +2% | +1% | 🟢 **−13%** |
| manyPages/load/model | 845 | 0% | 0% | −9% |
| manyPages/pages/last ᶜ | 11 | 0% | +1% | −3% |
| manyPages/pages/locale | 21.8 | 0% | +3% | −4% |
| manyPages/pages/next10 | 56.3 | −1% | 0% | −1% |
| manyPages/pages/prev | 31.9 | +1% | +1% | −2% |
| manyPages/pages/preview | 1568 | +1% | −1% | −3% |
| manyPages/pages/validate | 91.2 | −3% | +3% | −2% |
| records-10k/load/data | 618 | 0% | 🟢 **−26%** | 🟢 **−58%** |
| records-10k/load/model | 64.4 | 0% | +2% | 🟢 **−35%** |
| records-10k/output/data ᶜ | 0.07 | 0% | 0% | 0% |
| records-10k/output/dispose ᶜ | 12.5 | −2% | +1% | 0% |
| records-10k/output/toJSON | 33.2 | 0% | +3% | −13% |
| records-10k/records/add-row@orders | 393 | 0% | 🟢 **−16%** | 🟢 **−23%** |
| records-10k/records/edit-cell@orders | 281 | −1% | 🟢 **−15%** | 🟢 **−16%** |
| records-10k/records/filter-change@orders | 337 | 0% | 🟢 **−13%** | 🟢 **−13%** |
| records-10k/records/filter-clear@orders | 408 | −1% | 🟢 **−18%** | 🟢 **−18%** |
| records-10k/records/filter-set@orders | 351 | 0% | 🟢 **−12%** | 🟢 **−13%** |
| records-10k/records/first-visit@orders | 353 | 0% | 🟢 **−12%** | 🟢 **−14%** |
| records-10k/records/last@orders | 125 | +1% | 🟢 **−30%** | 🟢 **−26%** |
| records-10k/records/next@orders | 149 | 0% | 🟢 **−25%** | 🟢 **−24%** |
| records-10k/records/prev@orders | 121 | −2% | 🟢 **−29%** | 🟢 **−27%** |
| records-10k/records/remove-row@orders | 819 | +1% | 🟢 **−16%** | 🟢 **−55%** |
| records-10k/records/sort-1@orders | 129 | −2% | 🟢 **−27%** | 🟢 **−27%** |
| records-10k/records/sort-3@orders | 231 | −2% | 🟢 **−24%** | 🟢 **−22%** |
| records-10k/records/sort-reverse@orders | 143 | +2% | 🟢 **−27%** | 🟢 **−28%** |
| records-1k/load/data | 166 | +3% | 🟢 **−17%** | 🟢 **−31%** |
| records-1k/load/model | 100 | +1% | −2% | 🟢 **−37%** |
| records-1k/records/filter-set@orders | 376 | +2% | −4% | −9% |
| records-1k/records/next@orders | 66.4 | +1% | 🟢 **−11%** | 🟢 **−9%** |
| records-1k/records/next@ordersPanel | 29.3 | −2% | +2% | 🟢 **−67%** |
| records-1k/records/sort-1@orders | 50.6 | −1% | 🟢 **−12%** | 🟢 **−12%** |
| records-1k/records/sort-1@ordersPanel | 23.2 | +1% | +3% | 🟢 **−60%** |
| records-plain/records/next@panelsPaged | 19.2 | +3% | 0% | 🟢 **−63%** |
| records-plain/records/sort-1@orders30 | 35.1 | 0% | −1% | −6% |
| records-plain/records/sort-1@ordersPaged | 29.5 | +1% | 0% | −2% |
| records-plain/records/sort-1@panels30 | 35.1 | 0% | −5% | 🟢 **−61%** |
| records-plain/records/sort-1@panelsPaged | 20.1 | 0% | +3% | 🟢 **−51%** |
| records-walk/answer/panels | 18.7 | −2% | −7% | 🟢 **−68%** |
| records-walk/answer/rows | 15.7 | −2% | +3% | 🟢 **−77%** |
| slotForm/answer/cell | 1003 | −1% | −1% | n/a¹ |
| slotForm/answer/count-off | 883 | +1% | 0% | 🟢 **−80%** |
| slotForm/answer/count-on | 1333 | −1% | −1% | n/a¹ |
| slotForm/answer/count-up | 946 | 0% | 0% | 🟢 **−82%** |
| slotForm/answer/row-cell | 768 | 0% | −1% | 🟢 **−81%** |
| slotForm/answer/screen | 256 | +1% | −2% | n/a¹ |
| slotForm/answer/shared-name | 980 | 0% | −3% | 🟢 **−87%** |
| slotForm/answer/slot-question | 461 | 0% | −1% | 🟢 **−41%** |
| slotForm/answer/type | 601 | 0% | +3% | 🟢 **−26%** |
| slotForm/load/data | 1351 | 0% | −1% | n/a² |
| slotForm/load/data-again | 1035 | 0% | 0% | 🟢 **−94%** |
| slotForm/load/merge | 455 | 0% | 0% | 🟢 **−42%** |
| slotForm/load/model | 2737 | −1% | 0% | 🟢 **−9%** |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/data | −26% | −30%..−22% | −26% | −26% | −29% | −26% | −23% | 🟢 |
| records-10k/records/add-row@orders | −16% | −19%..−14% | −17% | −16% | −15% | −18% | −15% | 🟢 |
| records-10k/records/edit-cell@orders | −15% | −19%..−10% | −16% | −15% | −11% | −13% | −17% | 🟢 |
| records-10k/records/filter-change@orders | −13% | −15%..−12% | −13% | −13% | −15% | −14% | −13% | 🟢 |
| records-10k/records/filter-clear@orders | −18% | −20%..−15% | −19% | −18% | −16% | −18% | −17% | 🟢 |
| records-10k/records/filter-set@orders | −12% | −15%..−10% | −11% | −14% | −14% | −13% | −11% | 🟢 |
| records-10k/records/first-visit@orders | −12% | −13%..−10% | −13% | −11% | −11% | −10% | −12% | 🟢 |
| records-10k/records/last@orders | −30% | −32%..−27% | −29% | −31% | −30% | −28% | −29% | 🟢 |
| records-10k/records/next@orders | −25% | −29%..−23% | −25% | −26% | −25% | −25% | −28% | 🟢 |
| records-10k/records/prev@orders | −29% | −34%..−26% | −28% | −31% | −31% | −28% | −32% | 🟢 |
| records-10k/records/remove-row@orders | −16% | −17%..−14% | −15% | −16% | −16% | −15% | −17% | 🟢 |
| records-10k/records/sort-1@orders | −27% | −30%..−24% | −26% | −26% | −29% | −29% | −27% | 🟢 |
| records-10k/records/sort-3@orders | −24% | −27%..−20% | −26% | −24% | −23% | −25% | −22% | 🟢 |
| records-10k/records/sort-reverse@orders | −27% | −30%..−23% | −24% | −26% | −27% | −28% | −27% | 🟢 |
| records-1k/load/data | −17% | −21%..−12% | −14% | −15% | −17% | −17% | −20% | 🟢 |
| records-1k/records/next@orders | −11% | −13%..−9% | −13% | −11% | −11% | −10% | −11% | 🟢 |
| records-1k/records/sort-1@orders | −12% | −17%..−6% | −15% | −13% | −8% | −11% | −13% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −50% | −53%..−46% | −51% | −47% | −50% | −48% | −51% | 🟢 |
| calculations/answer/next3 | −67% | −69%..−65% | −66% | −68% | −69% | −66% | −67% | 🟢 |
| calculations/load/model | −19% | −20%..−17% | −20% | −18% | −18% | −19% | −19% | 🟢 |
| complexLogic/answer/first | −32% | −36%..−28% | −30% | −32% | −34% | −34% | −29% | 🟢 |
| complexLogic/answer/next3 | −19% | −23%..−15% | −18% | −17% | −21% | −21% | −19% | 🟢 |
| expressions/answer/first | −13% | −20%..−6% | −17% | −12% | −16% | −8% | −13% | 🟢 |
| expressions/answer/next3 | −9% | −14%..−5% | −8% | −9% | −10% | −13% | −7% | 🟢 |
| large/load/model | −14% | −16%..−14% | −14% | −14% | −14% | −15% | −15% | 🟢 |
| large/output/toJSON | −13% | −19%..−8% | −10% | −15% | −14% | −13% | −17% | 🟢 |
| records-10k/load/data | −58% | −60%..−55% | −58% | −57% | −57% | −59% | −57% | 🟢 |
| records-10k/load/model | −35% | −38%..−31% | −36% | −35% | −35% | −36% | −32% | 🟢 |
| records-10k/output/toJSON | −13% | −20%..−4% | −12% | −15% | −15% | −5% | −15% | 🔴 |
| records-10k/records/add-row@orders | −23% | −28%..−17% | −25% | −18% | −25% | −23% | −22% | 🟢 |
| records-10k/records/edit-cell@orders | −16% | −20%..−12% | −15% | −15% | −18% | −14% | −18% | 🟢 |
| records-10k/records/filter-change@orders | −13% | −15%..−12% | −14% | −12% | −13% | −14% | −14% | 🟢 |
| records-10k/records/filter-clear@orders | −18% | −20%..−16% | −19% | −18% | −19% | −18% | −17% | 🟢 |
| records-10k/records/filter-set@orders | −13% | −16%..−10% | −12% | −14% | −15% | −12% | −12% | 🟢 |
| records-10k/records/first-visit@orders | −14% | −17%..−11% | −16% | −13% | −15% | −14% | −14% | 🟢 |
| records-10k/records/last@orders | −26% | −29%..−24% | −28% | −28% | −25% | −26% | −27% | 🟢 |
| records-10k/records/next@orders | −24% | −28%..−21% | −25% | −23% | −23% | −26% | −26% | 🟢 |
| records-10k/records/prev@orders | −27% | −30%..−24% | −29% | −27% | −28% | −26% | −25% | 🟢 |
| records-10k/records/remove-row@orders | −55% | −56%..−53% | −54% | −54% | −55% | −54% | −56% | 🟢 |
| records-10k/records/sort-1@orders | −27% | −30%..−24% | −29% | −25% | −28% | −25% | −28% | 🟢 |
| records-10k/records/sort-3@orders | −22% | −24%..−21% | −22% | −23% | −22% | −24% | −23% | 🟢 |
| records-10k/records/sort-reverse@orders | −28% | −35%..−17% | −27% | −26% | −33% | −24% | −21% | 🟢 |
| records-1k/load/data | −31% | −33%..−29% | −29% | −30% | −31% | −32% | −32% | 🟢 |
| records-1k/load/model | −37% | −40%..−34% | −38% | −38% | −36% | −39% | −35% | 🟢 |
| records-1k/records/next@orders | −9% | −12%..−7% | −8% | −10% | −10% | −10% | −8% | 🟢 |
| records-1k/records/next@ordersPanel | −67% | −70%..−65% | −68% | −69% | −66% | −67% | −67% | 🟢 |
| records-1k/records/sort-1@orders | −12% | −14%..−10% | −12% | −14% | −12% | −12% | −12% | 🟢 |
| records-1k/records/sort-1@ordersPanel | −60% | −61%..−58% | −59% | −60% | −59% | −60% | −61% | 🟢 |
| records-plain/records/next@panelsPaged | −63% | −65%..−60% | −62% | −62% | −65% | −62% | −63% | 🟢 |
| records-plain/records/sort-1@panels30 | −61% | −61%..−60% | −61% | −61% | −61% | −61% | −61% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −51% | −53%..−47% | −49% | −51% | −52% | −48% | −49% | 🟢 |
| records-walk/answer/panels | −68% | −69%..−67% | −67% | −68% | −69% | −68% | −68% | 🟢 |
| records-walk/answer/rows | −77% | −79%..−74% | −78% | −78% | −77% | −76% | −75% | 🟢 |
| slotForm/answer/count-off | −80% | −80%..−79% | −80% | −80% | −79% | −80% | −80% | 🟢 |
| slotForm/answer/count-up | −82% | −82%..−82% | −82% | −82% | −82% | −82% | −82% | 🟢 |
| slotForm/answer/row-cell | −81% | −82%..−79% | −80% | −80% | −80% | −81% | −82% | 🟢 |
| slotForm/answer/shared-name | −87% | −88%..−86% | −87% | −86% | −87% | −87% | −87% | 🟢 |
| slotForm/answer/slot-question | −41% | −43%..−39% | −40% | −41% | −41% | −42% | −42% | 🟢 |
| slotForm/answer/type | −26% | −31%..−21% | −23% | −28% | −26% | −29% | −25% | 🟢 |
| slotForm/load/data-again | −94% | −94%..−94% | −94% | −94% | −94% | −94% | −94% | 🟢 |
| slotForm/load/merge | −42% | −45%..−39% | −41% | −41% | −43% | −44% | −40% | 🟢 |
| slotForm/load/model | −9% | −15%..−7% | −8% | −10% | −12% | −12% | −12% | 🟢 |

## Counters (information)
- calculations/answer/first (30D): expressionRuns 184 → 182 (work)
- calculations/answer/next3 (30D): expressionRuns 526 → 522 (work)
- calculations/load/model (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work)
- complexLogic/answer/next3 (30D): conditionRuns 546 → 319 (work), expressionRuns 487 → 268 (work)
- complexLogic/load/model (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/model (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- records-10k/load/data (7D): expressionRuns 60746 → 40756 (work)
- records-10k/load/data (30D): conditionRuns 40085 → 20030 (work), expressionRuns 60860 → 40756 (work)
- records-10k/load/model (30D): expressionRuns 120 → 116 (work)
- records-10k/records/add-row@orders (7D): expressionRuns 20529 → 20129 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work)
- records-10k/records/edit-cell@orders (7D): expressionRuns 20784 → 20184 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/remove-row@orders (7D): expressionRuns 40592 → 40192 (work)
- records-10k/records/remove-row@orders (30D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40192 (work)
- records-1k/load/data (7D): expressionRuns 6746 → 4756 (work)
- records-1k/load/data (30D): conditionRuns 4085 → 2030 (work), expressionRuns 6860 → 4756 (work)
- records-1k/load/model (30D): expressionRuns 120 → 116 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work)
- records-1k/records/sort-1@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work)
- records-walk/answer/panels (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- records-walk/answer/rows (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- slotForm/answer/count-off (30D): conditionRuns 10298 → 3807 (work), expressionRuns 16430 → 4034 (work), conditionsPasses 17 → 6 (work), surveyWrites 63 → 73 (work)
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2810 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/row-cell (30D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3833 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
- slotForm/answer/shared-name (30D): conditionRuns 9299 → 1105 (work), expressionRuns 25178 → 2757 (work), conditionsPasses 29 → 7 (work), surveyWrites 22 → 7 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1964 (work)
- slotForm/load/data-again (30D): conditionRuns 25525 → 1977 (work), expressionRuns 65152 → 2224 (work), conditionsPasses 67 → 3 (work), surveyWrites 214 → 167 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 1136 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3740 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
