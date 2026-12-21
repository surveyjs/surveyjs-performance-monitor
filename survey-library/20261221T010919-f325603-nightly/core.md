# survey-library · core · 21.12.2026 01:09 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50705517437

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 32.2 | 0% | −6% | 🟢 **−51%** |
| calculations/answer/next3 | 81.1 | +3% | +1% | 🟢 **−52%** |
| calculations/load/model | 435 | 0% | −1% | 🟢 **−22%** |
| complexLogic/answer/first | 247 | +1% | −1% | 🟢 **−39%** |
| complexLogic/answer/next3 | 605 | 0% | −2% | 🟢 **−29%** |
| complexLogic/load/design | 1431 | +1% | −1% | 🟢 **−27%** |
| complexLogic/load/model | 2384 | 0% | −1% | 🟢 **−26%** |
| complexLogic/output/data ᶜ | 0.42 | +7% | 0% | +2% |
| complexLogic/output/dispose | 49.4 | +1% | 0% | 🟢 **−26%** |
| complexLogic/output/toJSON | 80.5 | −2% | −1% | −3% |
| expressions/answer/first | 728 | 0% | −3% | 🟢 **−23%** |
| expressions/answer/next3 | 1572 | −2% | −2% | 🟢 **−16%** |
| expressions/load/model | 7674 | 0% | 0% | −5% |
| large/load/design | 571 | −1% | −1% | +2% |
| large/load/model | 1057 | 0% | −1% | −4% |
| large/output/data ᶜ | 0.07 | 0% | 0% | 0% |
| large/output/dispose | 47.8 | +4% | +6% | −2% |
| large/output/toJSON | 112 | 0% | +2% | −4% |
| manyPages/load/model | 1117 | 0% | 0% | 0% |
| manyPages/pages/last ᶜ | 14.9 | +6% | +2% | −11% |
| manyPages/pages/locale | 24.3 | +2% | −1% | +5% |
| manyPages/pages/next10 | 56 | −1% | 0% | −1% |
| manyPages/pages/prev | 38.6 | +1% | 0% | −1% |
| manyPages/pages/preview | 1541 | 0% | 0% | −4% |
| manyPages/pages/validate | 64.8 | +4% | +2% | +2% |
| records-10k/load/data | 940 | 0% | +1% | 🟢 **−26%** |
| records-10k/load/model | 82.3 | 0% | +1% | −1% |
| records-10k/output/data ᶜ | 0.1 | 0% | 0% | +10% |
| records-10k/output/dispose ᶜ | 9.05 | −9% | +2% | −10% |
| records-10k/output/toJSON | 35.7 | +2% | +4% | −1% |
| records-10k/records/add-row@orders | 212 | 0% | −4% | 🟢 **−20%** |
| records-10k/records/edit-cell@orders | 338 | 0% | −8% | 🟢 **−22%** |
| records-10k/records/filter-change@orders | 316 | 0% | −9% | 🟢 **−20%** |
| records-10k/records/filter-clear@orders | 372 | 0% | 🟢 **−11%** | 🟢 **−24%** |
| records-10k/records/filter-set@orders | 423 | −1% | 🟢 **−10%** | 🟢 **−20%** |
| records-10k/records/first-visit@orders | 540 | +1% | 🟢 **−11%** | 🟢 **−21%** |
| records-10k/records/last@orders | 232 | 0% | −5% | 🟢 **−28%** |
| records-10k/records/next@orders | 228 | 0% | 🟢 **−11%** | 🟢 **−29%** |
| records-10k/records/prev@orders | 230 | −1% | −3% | 🟢 **−26%** |
| records-10k/records/remove-row@orders | 477 | −1% | −8% | 🟢 **−22%** |
| records-10k/records/sort-1@orders | 132 | +2% | −4% | 🟢 **−28%** |
| records-10k/records/sort-3@orders | 306 | 0% | −2% | 🟢 **−21%** |
| records-10k/records/sort-reverse@orders | 251 | +1% | −2% | 🟢 **−23%** |
| records-1k/load/data | 149 | 0% | +2% | 🟢 **−19%** |
| records-1k/load/model | 62.1 | +1% | 0% | +1% |
| records-1k/records/filter-set@orders | 315 | +2% | 🟢 **−16%** | 🟢 **−19%** |
| records-1k/records/next@orders | 66.4 | 0% | 🟢 **−29%** | 🟢 **−35%** |
| records-1k/records/next@ordersPanel | 27 | 0% | −1% | 0% |
| records-1k/records/sort-1@orders | 78.3 | +1% | 🟢 **−11%** | 🟢 **−22%** |
| records-1k/records/sort-1@ordersPanel | 19.6 | +1% | −5% | −2% |
| records-plain/records/next@panelsPaged | 19.6 | −4% | +2% | +2% |
| records-plain/records/sort-1@orders30 | 28.4 | +4% | 🟢 **−18%** | 🟢 **−20%** |
| records-plain/records/sort-1@ordersPaged | 19 | −2% | 🟢 **−15%** | −12% |
| records-plain/records/sort-1@panels30 | 33.6 | +2% | −5% | +1% |
| records-plain/records/sort-1@panelsPaged | 38.9 | +1% | +1% | +3% |
| records-walk/answer/panels | 24.7 | −1% | 0% | 🟢 **−67%** |
| records-walk/answer/rows | 21.2 | 0% | −8% | 🟢 **−77%** |
| slotForm/answer/cell | 520 | 0% | +1% | 🟢 **−88%** |
| slotForm/answer/count-off | 1221 | 0% | +8% | n/a¹ |
| slotForm/answer/count-on | 963 | −1% | +4% | n/a¹ |
| slotForm/answer/count-up | 789 | 0% | +3% | 🟢 **−85%** |
| slotForm/answer/row-cell | 592 | +2% | 0% | 🟢 **−87%** |
| slotForm/answer/screen | 120 | −1% | +3% | 🟢 **−55%** |
| slotForm/answer/shared-name | 565 | +1% | 0% | 🟢 **−91%** |
| slotForm/answer/slot-question | 535 | +1% | +1% | 🟢 **−51%** |
| slotForm/answer/type | 454 | 0% | 0% | 🟢 **−45%** |
| slotForm/load/data | 941 | −2% | +1% | n/a² |
| slotForm/load/data-again | 1154 | 0% | +4% | n/a¹ |
| slotForm/load/merge | 326 | −1% | +2% | 🟢 **−56%** |
| slotForm/load/model | 1703 | −1% | 0% | 🟢 **−36%** |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/records/filter-clear@orders | −11% | −13%..−8% | −9% | −10% | −10% | −12% | −10% | 🟢 |
| records-10k/records/filter-set@orders | −10% | −11%..−8% | −10% | −9% | −11% | −9% | −9% | 🟢 |
| records-10k/records/first-visit@orders | −11% | −14%..−6% | −10% | −12% | −8% | −11% | −10% | 🟢 |
| records-10k/records/next@orders | −11% | −16%..−4% | −14% | −8% | −12% | −7% | −10% | 🟢 |
| records-1k/records/filter-set@orders | −16% | −18%..−14% | −16% | −18% | −16% | −16% | −16% | 🟢 |
| records-1k/records/next@orders | −29% | −31%..−26% | −29% | −29% | −31% | −28% | −28% | 🟢 |
| records-1k/records/sort-1@orders | −11% | −14%..−6% | −10% | −7% | −12% | −11% | −11% | 🟢 |
| records-plain/records/sort-1@orders30 | −18% | −20%..−17% | −19% | −18% | −18% | −19% | −20% | 🟢 |
| records-plain/records/sort-1@ordersPaged | −15% | −21%..−10% | −14% | −18% | −12% | −15% | −19% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −51% | −55%..−49% | −51% | −51% | −51% | −54% | −53% | 🟢 |
| calculations/answer/next3 | −52% | −58%..−47% | −53% | −48% | −54% | −53% | −55% | 🟢 |
| calculations/load/model | −22% | −22%..−21% | −22% | −21% | −21% | −21% | −21% | 🟢 |
| complexLogic/answer/first | −39% | −43%..−35% | −38% | −41% | −38% | −37% | −41% | 🟢 |
| complexLogic/answer/next3 | −29% | −35%..−25% | −34% | −29% | −29% | −31% | −28% | 🟢 |
| complexLogic/load/design | −27% | −29%..−24% | −26% | −29% | −26% | −27% | −27% | 🟢 |
| complexLogic/load/model | −26% | −27%..−24% | −26% | −25% | −26% | −25% | −26% | 🟢 |
| complexLogic/output/dispose | −26% | −35%..−12% | −23% | −32% | −27% | −17% | −23% | 🟢 |
| expressions/answer/first | −23% | −34%..−2% | −18% | −17% | −33% | −15% | −15% | 🟢 |
| expressions/answer/next3 | −16% | −22%..−9% | −13% | −12% | −19% | −18% | −16% | 🟢 |
| records-10k/load/data | −26% | −28%..−23% | −26% | −26% | −25% | −27% | −24% | 🟢 |
| records-10k/records/add-row@orders | −20% | −22%..−19% | −21% | −20% | −20% | −21% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −24%..−19% | −20% | −22% | −21% | −22% | −24% | 🟢 |
| records-10k/records/filter-change@orders | −20% | −25%..−15% | −19% | −19% | −20% | −19% | −25% | 🟢 |
| records-10k/records/filter-clear@orders | −24% | −25%..−23% | −25% | −24% | −24% | −23% | −24% | 🟢 |
| records-10k/records/filter-set@orders | −20% | −22%..−17% | −18% | −20% | −20% | −21% | −20% | 🟢 |
| records-10k/records/first-visit@orders | −21% | −24%..−17% | −20% | −23% | −18% | −21% | −20% | 🟢 |
| records-10k/records/last@orders | −28% | −31%..−23% | −27% | −29% | −27% | −25% | −29% | 🟢 |
| records-10k/records/next@orders | −29% | −32%..−26% | −29% | −28% | −32% | −29% | −29% | 🟢 |
| records-10k/records/prev@orders | −26% | −31%..−20% | −27% | −28% | −27% | −21% | −26% | 🟢 |
| records-10k/records/remove-row@orders | −22% | −23%..−21% | −22% | −22% | −21% | −22% | −21% | 🟢 |
| records-10k/records/sort-1@orders | −28% | −30%..−24% | −26% | −28% | −26% | −27% | −28% | 🟢 |
| records-10k/records/sort-3@orders | −21% | −23%..−20% | −21% | −22% | −22% | −22% | −21% | 🟢 |
| records-10k/records/sort-reverse@orders | −23% | −28%..−20% | −23% | −23% | −22% | −26% | −26% | 🟢 |
| records-1k/load/data | −19% | −22%..−14% | −17% | −16% | −20% | −18% | −21% | 🟢 |
| records-1k/records/filter-set@orders | −19% | −24%..−13% | −22% | −18% | −19% | −17% | −15% | 🟢 |
| records-1k/records/next@orders | −35% | −37%..−33% | −36% | −35% | −33% | −34% | −36% | 🟢 |
| records-1k/records/sort-1@orders | −22% | −27%..−19% | −22% | −21% | −25% | −25% | −22% | 🟢 |
| records-plain/records/sort-1@orders30 | −20% | −24%..−14% | −21% | −22% | −16% | −18% | −18% | 🟢 |
| records-plain/records/sort-1@ordersPaged | −12% | −21%..−5% | −8% | −17% | −17% | −12% | −13% | 🔴 |
| records-walk/answer/panels | −67% | −68%..−66% | −67% | −67% | −67% | −67% | −67% | 🟢 |
| records-walk/answer/rows | −77% | −79%..−76% | −78% | −78% | −77% | −77% | −78% | 🟢 |
| slotForm/answer/cell | −88% | −89%..−88% | −89% | −89% | −88% | −88% | −89% | 🟢 |
| slotForm/answer/count-up | −85% | −86%..−85% | −86% | −85% | −85% | −85% | −86% | 🟢 |
| slotForm/answer/row-cell | −87% | −88%..−85% | −86% | −87% | −87% | −87% | −87% | 🟢 |
| slotForm/answer/screen | −55% | −56%..−52% | −55% | −54% | −54% | −55% | −53% | 🟢 |
| slotForm/answer/shared-name | −91% | −92%..−90% | −91% | −91% | −91% | −92% | −91% | 🟢 |
| slotForm/answer/slot-question | −51% | −52%..−50% | −52% | −51% | −51% | −52% | −51% | 🟢 |
| slotForm/answer/type | −45% | −46%..−44% | −45% | −46% | −44% | −45% | −45% | 🟢 |
| slotForm/load/merge | −56% | −57%..−55% | −56% | −56% | −56% | −57% | −56% | 🟢 |
| slotForm/load/model | −36% | −38%..−34% | −36% | −35% | −36% | −37% | −35% | 🟢 |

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
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2334 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/row-cell (30D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3197 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 134 (work)
- slotForm/answer/shared-name (30D): conditionRuns 9299 → 1105 (work), expressionRuns 25178 → 2161 (work), conditionsPasses 29 → 7 (work), surveyWrites 22 → 7 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1608 (work)
- slotForm/answer/type (30D): expressionRuns 1240 → 640 (work)
- slotForm/load/data (7D): surveyWrites 79 → 95 (work)
- slotForm/load/data-again (7D): surveyWrites 79 → 95 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 988 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3300 (work), rowsCreated 120 → 6 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
