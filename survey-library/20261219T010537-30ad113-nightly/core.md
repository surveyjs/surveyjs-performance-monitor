# survey-library · core · 19.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50422776518

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 43.4 | −4% | −5% | 🟢 **−51%** |
| calculations/answer/next3 | 53.1 | +1% | −1% | 🟢 **−67%** |
| calculations/load/model | 422 | 0% | 0% | 🟢 **−19%** |
| complexLogic/answer/first | 162 | +1% | 0% | 🟢 **−41%** |
| complexLogic/answer/next3 | 363 | −2% | +3% | 🟢 **−27%** |
| complexLogic/load/design | 901 | 0% | 0% | 🟢 **−28%** |
| complexLogic/load/model | 2595 | 0% | 0% | 🟢 **−24%** |
| complexLogic/output/data ᶜ | 0.57 | 0% | −2% | −2% |
| complexLogic/output/dispose | 38.5 | +3% | +2% | 🟢 **−31%** |
| complexLogic/output/toJSON | 65.7 | −4% | +2% | −11% |
| expressions/answer/first | 1132 | 0% | −1% | 🟢 **−13%** |
| expressions/answer/next3 | 1992 | −1% | −1% | 🟢 **−13%** |
| expressions/load/model | 5801 | 0% | −1% | −7% |
| large/load/design | 562 | 0% | 0% | +2% |
| large/load/model | 1231 | 0% | 0% | −3% |
| large/output/data ᶜ | 0.07 | 0% | 0% | +8% |
| large/output/dispose | 35.2 | −1% | +2% | −1% |
| large/output/toJSON | 88 | 0% | −2% | −3% |
| manyPages/load/model | 1115 | +1% | 0% | +3% |
| manyPages/pages/last ᶜ | 11.5 | +1% | +8% | +1% |
| manyPages/pages/locale | 30.2 | +1% | −2% | +1% |
| manyPages/pages/next10 | 81.6 | −1% | +1% | 0% |
| manyPages/pages/prev | 28 | +1% | 0% | −1% |
| manyPages/pages/preview | 1292 | +1% | 0% | −3% |
| manyPages/pages/validate | 60.6 | −1% | −3% | −4% |
| records-10k/load/data | 701 | +2% | 0% | 🟢 **−25%** |
| records-10k/load/model | 82.3 | +1% | −1% | +1% |
| records-10k/output/data ᶜ | 0.06 | −14% | 0% | 0% |
| records-10k/output/dispose ᶜ | 9.7 | −7% | −13% | +13% |
| records-10k/output/toJSON | 25.8 | +6% | −2% | +4% |
| records-10k/records/add-row@orders | 217 | −1% | −2% | 🟢 **−21%** |
| records-10k/records/edit-cell@orders | 280 | −9% | −8% | 🟢 **−21%** |
| records-10k/records/filter-change@orders | 507 | 🟢 **−9%** | −8% | 🟢 **−20%** |
| records-10k/records/filter-clear@orders | 475 | 🟢 **−10%** | 🟢 **−10%** | 🟢 **−23%** |
| records-10k/records/filter-set@orders | 298 | 🟢 **−12%** | 🟢 **−12%** | 🟢 **−22%** |
| records-10k/records/first-visit@orders | 404 | 🟢 **−11%** | 🟢 **−10%** | 🟢 **−20%** |
| records-10k/records/last@orders | 120 | −5% | −4% | 🟢 **−28%** |
| records-10k/records/next@orders | 134 | 🟢 **−12%** | 🟢 **−12%** | 🟢 **−29%** |
| records-10k/records/prev@orders | 228 | −3% | −4% | 🟢 **−27%** |
| records-10k/records/remove-row@orders | 458 | −8% | −9% | 🟢 **−23%** |
| records-10k/records/sort-1@orders | 131 | −5% | −3% | 🟢 **−27%** |
| records-10k/records/sort-3@orders | 285 | −3% | −4% | 🟢 **−21%** |
| records-10k/records/sort-reverse@orders | 134 | −3% | −3% | 🟢 **−26%** |
| records-1k/load/data | 302 | +1% | +1% | 🟢 **−18%** |
| records-1k/load/model | 112 | −1% | +1% | +4% |
| records-1k/records/filter-set@orders | 201 | 🟢 **−18%** | 🟢 **−18%** | 🟢 **−20%** |
| records-1k/records/next@orders | 87.4 | 🟢 **−27%** | 🟢 **−26%** | 🟢 **−33%** |
| records-1k/records/next@ordersPanel | 27.9 | −3% | −2% | −1% |
| records-1k/records/sort-1@orders | 44.3 | 🟢 **−15%** | 🟢 **−14%** | 🟢 **−23%** |
| records-1k/records/sort-1@ordersPanel | 22.4 | −8% | −6% | −2% |
| records-plain/records/next@panelsPaged | 37.1 | +2% | 0% | +7% |
| records-plain/records/sort-1@orders30 | 24.8 | −20% | 🟢 **−19%** | 🟢 **−19%** |
| records-plain/records/sort-1@ordersPaged | 36.5 | −8% | −9% | −6% |
| records-plain/records/sort-1@panels30 | 51.2 | −5% | −2% | −1% |
| records-plain/records/sort-1@panelsPaged | 38.5 | −1% | +1% | +5% |
| records-walk/answer/panels | 24.4 | +1% | 0% | 🟢 **−66%** |
| records-walk/answer/rows | 21.9 | −7% | −6% | 🟢 **−76%** |
| slotForm/answer/cell | 524 | 0% | +1% | 🟢 **−89%** |
| slotForm/answer/count-off | 1086 | +8% | +8% | n/a¹ |
| slotForm/answer/count-on | 638 | +1% | +2% | 🟢 **−67%** |
| slotForm/answer/count-up | 777 | +3% | +3% | 🟢 **−85%** |
| slotForm/answer/row-cell | 627 | +1% | 0% | 🟢 **−87%** |
| slotForm/answer/screen | 208 | +4% | +3% | 🟢 **−49%** |
| slotForm/answer/shared-name | 713 | 0% | 0% | 🟢 **−90%** |
| slotForm/answer/slot-question | 460 | +1% | +1% | 🟢 **−50%** |
| slotForm/answer/type | 273 | +1% | +2% | 🟢 **−49%** |
| slotForm/load/data | 1356 | +4% | +4% | n/a² |
| slotForm/load/data-again | 717 | +3% | +4% | 🟢 **−95%** |
| slotForm/load/merge | 322 | 0% | +1% | 🟢 **−56%** |
| slotForm/load/model | 2554 | −1% | −1% | 🟢 **−34%** |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/records/filter-change@orders | −9% | −11%..−7% | −8% | −11% | −10% | −9% | −9% | 🟢 |
| records-10k/records/filter-clear@orders | −10% | −12%..−7% | −9% | −9% | −9% | −12% | −9% | 🟢 |
| records-10k/records/filter-set@orders | −12% | −19%..−4% | −6% | −14% | −9% | −15% | −14% | 🟢 |
| records-10k/records/first-visit@orders | −11% | −13%..−10% | −13% | −11% | −11% | −11% | −12% | 🟢 |
| records-10k/records/next@orders | −12% | −22%..−2% | −7% | −20% | −12% | −14% | −10% | 🟢 |
| records-1k/records/filter-set@orders | −18% | −20%..−16% | −19% | −17% | −19% | −18% | −17% | 🟢 |
| records-1k/records/next@orders | −27% | −33%..−19% | −32% | −27% | −25% | −23% | −24% | 🟢 |
| records-1k/records/sort-1@orders | −15% | −26%..−5% | −13% | −24% | −15% | −13% | −13% | 🟢 |
| records-1k/records/sort-1@ordersPanel | −8% | −22%..+5% | −6% | −2% | −19% | −10% | −12% | 🔴 |
| records-plain/records/sort-1@orders30 | −20% | −37%..+3% | −20% | −30% | −24% | −16% | −4% | 🔴 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/records/filter-clear@orders | −10% | −13%..−8% | −12% | −10% | −10% | −10% | −10% | 🟢 |
| records-10k/records/filter-set@orders | −12% | −13%..−11% | −12% | −12% | −12% | −11% | −12% | 🟢 |
| records-10k/records/first-visit@orders | −10% | −12%..−7% | −9% | −11% | −8% | −10% | −9% | 🟢 |
| records-10k/records/next@orders | −12% | −15%..−9% | −12% | −11% | −14% | −11% | −10% | 🟢 |
| records-1k/records/filter-set@orders | −18% | −20%..−16% | −17% | −17% | −20% | −18% | −18% | 🟢 |
| records-1k/records/next@orders | −26% | −30%..−23% | −26% | −28% | −24% | −26% | −29% | 🟢 |
| records-1k/records/sort-1@orders | −14% | −19%..−10% | −15% | −14% | −15% | −11% | −17% | 🟢 |
| records-plain/records/sort-1@orders30 | −19% | −24%..−9% | −17% | −20% | −13% | −15% | −21% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −51% | −55%..−48% | −49% | −52% | −54% | −52% | −51% | 🟢 |
| calculations/answer/next3 | −67% | −68%..−66% | −67% | −67% | −67% | −66% | −67% | 🟢 |
| calculations/load/model | −19% | −20%..−17% | −19% | −18% | −19% | −20% | −18% | 🟢 |
| complexLogic/answer/first | −41% | −47%..−36% | −43% | −44% | −38% | −42% | −41% | 🟢 |
| complexLogic/answer/next3 | −27% | −43%..−19% | −31% | −41% | −25% | −31% | −33% | 🟢 |
| complexLogic/load/design | −28% | −30%..−26% | −29% | −27% | −29% | −28% | −28% | 🟢 |
| complexLogic/load/model | −24% | −26%..−23% | −25% | −25% | −24% | −24% | −24% | 🟢 |
| complexLogic/output/dispose | −31% | −35%..−22% | −29% | −26% | −34% | −28% | −27% | 🟢 |
| complexLogic/output/toJSON | −11% | −15%..−3% | −8% | −9% | −14% | −7% | −8% | 🔴 |
| expressions/answer/first | −13% | −17%..−9% | −16% | −12% | −13% | −13% | −11% | 🟢 |
| expressions/answer/next3 | −13% | −18%..−8% | −16% | −13% | −9% | −15% | −12% | 🟢 |
| records-10k/load/data | −25% | −27%..−24% | −26% | −25% | −26% | −25% | −25% | 🟢 |
| records-10k/records/add-row@orders | −21% | −22%..−20% | −21% | −22% | −21% | −21% | −20% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −24%..−19% | −22% | −20% | −21% | −22% | −21% | 🟢 |
| records-10k/records/filter-change@orders | −20% | −22%..−18% | −21% | −20% | −21% | −19% | −20% | 🟢 |
| records-10k/records/filter-clear@orders | −23% | −25%..−20% | −25% | −21% | −23% | −22% | −22% | 🟢 |
| records-10k/records/filter-set@orders | −22% | −26%..−19% | −20% | −24% | −22% | −24% | −23% | 🟢 |
| records-10k/records/first-visit@orders | −20% | −21%..−18% | −20% | −20% | −20% | −19% | −20% | 🟢 |
| records-10k/records/last@orders | −28% | −31%..−25% | −28% | −26% | −30% | −27% | −28% | 🟢 |
| records-10k/records/next@orders | −29% | −33%..−26% | −28% | −28% | −30% | −31% | −31% | 🟢 |
| records-10k/records/prev@orders | −27% | −32%..−23% | −28% | −25% | −27% | −27% | −31% | 🟢 |
| records-10k/records/remove-row@orders | −23% | −25%..−20% | −21% | −23% | −24% | −23% | −22% | 🟢 |
| records-10k/records/sort-1@orders | −27% | −29%..−26% | −27% | −28% | −28% | −27% | −27% | 🟢 |
| records-10k/records/sort-3@orders | −21% | −24%..−16% | −20% | −21% | −17% | −19% | −22% | 🟢 |
| records-10k/records/sort-reverse@orders | −26% | −28%..−23% | −27% | −26% | −26% | −24% | −25% | 🟢 |
| records-1k/load/data | −18% | −24%..−13% | −21% | −20% | −21% | −16% | −16% | 🟢 |
| records-1k/records/filter-set@orders | −20% | −22%..−17% | −21% | −20% | −20% | −19% | −18% | 🟢 |
| records-1k/records/next@orders | −33% | −37%..−28% | −33% | −31% | −33% | −30% | −36% | 🟢 |
| records-1k/records/sort-1@orders | −23% | −26%..−19% | −22% | −20% | −24% | −22% | −24% | 🟢 |
| records-plain/records/sort-1@orders30 | −19% | −27%..−12% | −17% | −15% | −18% | −23% | −24% | 🟢 |
| records-walk/answer/panels | −66% | −69%..−64% | −66% | −68% | −65% | −67% | −66% | 🟢 |
| records-walk/answer/rows | −76% | −76%..−75% | −75% | −75% | −75% | −76% | −75% | 🟢 |
| slotForm/answer/cell | −89% | −89%..−88% | −89% | −88% | −89% | −89% | −89% | 🟢 |
| slotForm/answer/count-on | −67% | −70%..−66% | −67% | −67% | −67% | −68% | −69% | 🟢 |
| slotForm/answer/count-up | −85% | −86%..−84% | −86% | −85% | −85% | −85% | −85% | 🟢 |
| slotForm/answer/row-cell | −87% | −88%..−86% | −86% | −87% | −87% | −87% | −87% | 🟢 |
| slotForm/answer/screen | −49% | −50%..−46% | −49% | −48% | −48% | −47% | −49% | 🟢 |
| slotForm/answer/shared-name | −90% | −90%..−89% | −90% | −90% | −90% | −90% | −90% | 🟢 |
| slotForm/answer/slot-question | −50% | −51%..−49% | −50% | −50% | −50% | −51% | −49% | 🟢 |
| slotForm/answer/type | −49% | −54%..−42% | −47% | −46% | −45% | −50% | −52% | 🟢 |
| slotForm/load/data-again | −95% | −96%..−95% | −95% | −95% | −95% | −95% | −95% | 🟢 |
| slotForm/load/merge | −56% | −57%..−54% | −55% | −55% | −56% | −57% | −56% | 🟢 |
| slotForm/load/model | −34% | −36%..−31% | −34% | −32% | −34% | −34% | −32% | 🟢 |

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
- records-10k/records/add-row@orders (1D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work)
- records-10k/records/add-row@orders (7D): conditionRuns 20053 → 20034 (work), expressionRuns 20129 → 20091 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20034 (work), expressionRuns 20555 → 20091 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/remove-row@orders (30D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40192 (work)
- records-1k/load/data (30D): conditionRuns 4040 → 2030 (work), expressionRuns 6770 → 4556 (work)
- records-1k/load/model (30D): expressionRuns 120 → 116 (work)
- records-walk/answer/panels (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- records-walk/answer/rows (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- slotForm/answer/cell (30D): conditionRuns 6860 → 1067 (work), expressionRuns 18052 → 2049 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/count-on (30D): conditionRuns 5950 → 3788 (work), expressionRuns 6892 → 3323 (work), conditionsPasses 7 → 5 (work), surveyWrites 55 → 71 (work)
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2334 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/row-cell (30D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3197 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 134 (work)
- slotForm/answer/shared-name (30D): conditionRuns 9299 → 1105 (work), expressionRuns 25178 → 2161 (work), conditionsPasses 29 → 7 (work), surveyWrites 22 → 7 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1608 (work)
- slotForm/answer/type (30D): expressionRuns 1240 → 640 (work)
- slotForm/load/data (1D): surveyWrites 79 → 95 (work)
- slotForm/load/data (7D): surveyWrites 79 → 95 (work)
- slotForm/load/data-again (1D): surveyWrites 79 → 95 (work)
- slotForm/load/data-again (7D): surveyWrites 79 → 95 (work)
- slotForm/load/data-again (30D): conditionRuns 25525 → 1977 (work), expressionRuns 65152 → 1928 (work), conditionsPasses 67 → 3 (work), surveyWrites 214 → 95 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 988 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3300 (work), rowsCreated 120 → 6 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
