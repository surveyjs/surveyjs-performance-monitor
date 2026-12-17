# survey-library · core · 17.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/49947388445

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 21.8 | 0% | −1% | 🟢 **−61%** |
| calculations/answer/next3 | 130 | 0% | −2% | 🟢 **−51%** |
| calculations/load/model | 208 | 0% | 0% | 🟢 **−22%** |
| complexLogic/answer/first | 161 | −1% | −13% | 🟢 **−39%** |
| complexLogic/answer/next3 | 484 | −2% | 🟢 **−14%** | 🟢 **−28%** |
| complexLogic/load/design | 903 | +1% | 🟢 **−28%** | 🟢 **−28%** |
| complexLogic/load/model | 1606 | 0% | 🟢 **−26%** | 🟢 **−27%** |
| complexLogic/output/data ᶜ | 0.39 | −3% | −3% | +3% |
| complexLogic/output/dispose | 43.9 | −1% | 🟢 **−27%** | 🟢 **−24%** |
| complexLogic/output/toJSON | 105 | 0% | −5% | −9% |
| expressions/answer/first | 791 | −1% | −2% | 🟢 **−12%** |
| expressions/answer/next3 | 2315 | −3% | −1% | −7% |
| expressions/load/model | 6419 | 0% | −2% | −2% |
| large/load/design | 444 | +1% | +1% | +4% |
| large/load/model | 696 | +1% | +1% | −7% |
| large/output/data ᶜ | 0.07 | 0% | 0% | 0% |
| large/output/dispose | 63 | −1% | −2% | −5% |
| large/output/toJSON | 146 | −1% | +1% | 🟢 **−11%** |
| manyPages/load/model | 748 | −1% | +2% | −5% |
| manyPages/pages/last ᶜ | 14.1 | −2% | +2% | +2% |
| manyPages/pages/locale | 28.1 | −2% | −7% | −4% |
| manyPages/pages/next10 | 63.3 | +1% | 0% | +1% |
| manyPages/pages/prev | 31 | +2% | +2% | +1% |
| manyPages/pages/preview | 1133 | −1% | −1% | −1% |
| manyPages/pages/validate | 74 | +6% | −1% | −1% |
| records-10k/load/data | 905 | 0% | +1% | 🟢 **−56%** |
| records-10k/load/model | 83.8 | 0% | +1% | 🟢 **−32%** |
| records-10k/output/data ᶜ | 0.06 | 0% | 0% | 0% |
| records-10k/output/dispose ᶜ | 10.3 | −2% | +6% | +21% |
| records-10k/output/toJSON | 25.8 | +5% | +2% | −5% |
| records-10k/records/add-row@orders | 216 | 0% | +3% | 🟢 **−20%** |
| records-10k/records/edit-cell@orders | 500 | +2% | +2% | 🟢 **−16%** |
| records-10k/records/filter-change@orders | 337 | 0% | +1% | 🟢 **−13%** |
| records-10k/records/filter-clear@orders | 319 | −2% | +1% | 🟢 **−18%** |
| records-10k/records/filter-set@orders | 357 | 0% | +2% | −13% |
| records-10k/records/first-visit@orders | 459 | 0% | +1% | 🟢 **−14%** |
| records-10k/records/last@orders | 127 | −2% | +4% | 🟢 **−24%** |
| records-10k/records/next@orders | 151 | 0% | +2% | 🟢 **−21%** |
| records-10k/records/prev@orders | 134 | 0% | +4% | 🟢 **−23%** |
| records-10k/records/remove-row@orders | 746 | 0% | +2% | 🟢 **−53%** |
| records-10k/records/sort-1@orders | 134 | 0% | +1% | 🟢 **−24%** |
| records-10k/records/sort-3@orders | 233 | 0% | 0% | 🟢 **−19%** |
| records-10k/records/sort-reverse@orders | 226 | −1% | +1% | 🟢 **−22%** |
| records-1k/load/data | 199 | 0% | −4% | 🟢 **−29%** |
| records-1k/load/model | 55.4 | −1% | 0% | 🟢 **−35%** |
| records-1k/records/filter-set@orders | 375 | +1% | 0% | 🟢 **−11%** |
| records-1k/records/next@orders | 107 | +2% | +2% | −8% |
| records-1k/records/next@ordersPanel | 18.9 | 0% | 0% | +5% |
| records-1k/records/sort-1@orders | 68.5 | +2% | +2% | 🟢 **−12%** |
| records-1k/records/sort-1@ordersPanel | 37.3 | +1% | −1% | +2% |
| records-plain/records/next@panelsPaged | 34.4 | +3% | +1% | +5% |
| records-plain/records/sort-1@orders30 | 28 | +1% | 0% | −8% |
| records-plain/records/sort-1@ordersPaged | 22.7 | −4% | +3% | +2% |
| records-plain/records/sort-1@panels30 | 33.2 | +4% | +4% | +3% |
| records-plain/records/sort-1@panelsPaged | 38.1 | +3% | +7% | +4% |
| records-walk/answer/panels | 13 | −1% | −4% | 🟢 **−67%** |
| records-walk/answer/rows | 31 | −1% | 0% | 🟢 **−73%** |
| slotForm/answer/cell | 516 | −2% | 🟢 **−21%** | 🟢 **−87%** |
| slotForm/answer/count-off | 632 | +1% | 🟢 **−21%** | 🟢 **−82%** |
| slotForm/answer/count-on | 1073 | 0% | 🟢 **−22%** | n/a¹ |
| slotForm/answer/count-up | 517 | 0% | 🟢 **−27%** | 🟢 **−88%** |
| slotForm/answer/row-cell | 906 | 0% | 🟢 **−22%** | 🟢 **−85%** |
| slotForm/answer/screen | 128 | +1% | 🟢 **−25%** | 🟢 **−51%** |
| slotForm/answer/shared-name | 695 | −1% | 🟢 **−23%** | 🟢 **−90%** |
| slotForm/answer/slot-question | 336 | +1% | 🟢 **−21%** | 🟢 **−48%** |
| slotForm/answer/type | 372 | +1% | 🟢 **−30%** | 🟢 **−43%** |
| slotForm/load/data | 872 | −1% | 🟢 **−34%** | n/a² |
| slotForm/load/data-again | 709 | +1% | 🟢 **−31%** | 🟢 **−96%** |
| slotForm/load/merge | 325 | 0% | 🟢 **−27%** | 🟢 **−55%** |
| slotForm/load/model | 2760 | −3% | 🟢 **−26%** | 🟢 **−30%** |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −13% | −22%..−1% | −14% | −14% | −15% | −3% | −13% | 🔴 |
| complexLogic/answer/next3 | −14% | −18%..−9% | −13% | −14% | −16% | −11% | −12% | 🟢 |
| complexLogic/load/design | −28% | −30%..−27% | −29% | −29% | −28% | −29% | −29% | 🟢 |
| complexLogic/load/model | −26% | −27%..−24% | −27% | −25% | −26% | −25% | −27% | 🟢 |
| complexLogic/output/dispose | −27% | −40%..−15% | −33% | −31% | −27% | −34% | −18% | 🟢 |
| slotForm/answer/cell | −21% | −23%..−19% | −21% | −22% | −22% | −20% | −21% | 🟢 |
| slotForm/answer/count-off | −21% | −26%..−14% | −22% | −17% | −25% | −19% | −19% | 🟢 |
| slotForm/answer/count-on | −22% | −26%..−18% | −20% | −23% | −21% | −25% | −21% | 🟢 |
| slotForm/answer/count-up | −27% | −29%..−24% | −27% | −28% | −26% | −28% | −25% | 🟢 |
| slotForm/answer/row-cell | −22% | −24%..−19% | −21% | −23% | −24% | −21% | −21% | 🟢 |
| slotForm/answer/screen | −25% | −31%..−14% | −19% | −26% | −28% | −18% | −24% | 🟢 |
| slotForm/answer/shared-name | −23% | −25%..−21% | −25% | −22% | −24% | −22% | −24% | 🟢 |
| slotForm/answer/slot-question | −21% | −25%..−17% | −20% | −22% | −24% | −19% | −21% | 🟢 |
| slotForm/answer/type | −30% | −37%..−25% | −27% | −32% | −35% | −31% | −30% | 🟢 |
| slotForm/load/data | −34% | −35%..−33% | −33% | −34% | −33% | −34% | −34% | 🟢 |
| slotForm/load/data-again | −31% | −32%..−29% | −29% | −31% | −30% | −31% | −31% | 🟢 |
| slotForm/load/merge | −27% | −31%..−24% | −26% | −29% | −29% | −27% | −26% | 🟢 |
| slotForm/load/model | −26% | −30%..−22% | −24% | −29% | −24% | −27% | −27% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −61% | −63%..−60% | −60% | −62% | −62% | −62% | −62% | 🟢 |
| calculations/answer/next3 | −51% | −54%..−45% | −49% | −51% | −47% | −48% | −52% | 🟢 |
| calculations/load/model | −22% | −26%..−19% | −22% | −25% | −22% | −22% | −22% | 🟢 |
| complexLogic/answer/first | −39% | −44%..−32% | −38% | −40% | −34% | −42% | −37% | 🟢 |
| complexLogic/answer/next3 | −28% | −31%..−26% | −28% | −27% | −30% | −27% | −29% | 🟢 |
| complexLogic/load/design | −28% | −29%..−27% | −29% | −28% | −27% | −28% | −29% | 🟢 |
| complexLogic/load/model | −27% | −29%..−25% | −26% | −28% | −28% | −27% | −26% | 🟢 |
| complexLogic/output/dispose | −24% | −30%..−17% | −23% | −19% | −27% | −27% | −24% | 🟢 |
| expressions/answer/first | −12% | −15%..−6% | −10% | −13% | −8% | −11% | −12% | 🟢 |
| large/output/toJSON | −11% | −17%..−4% | −11% | −15% | −7% | −9% | −11% | 🟢 |
| records-10k/load/data | −56% | −57%..−54% | −55% | −56% | −56% | −56% | −55% | 🟢 |
| records-10k/load/model | −32% | −35%..−30% | −31% | −32% | −32% | −33% | −34% | 🟢 |
| records-10k/records/add-row@orders | −20% | −22%..−17% | −19% | −21% | −18% | −21% | −20% | 🟢 |
| records-10k/records/edit-cell@orders | −16% | −19%..−14% | −17% | −16% | −18% | −15% | −17% | 🟢 |
| records-10k/records/filter-change@orders | −13% | −16%..−10% | −12% | −13% | −15% | −11% | −14% | 🟢 |
| records-10k/records/filter-clear@orders | −18% | −22%..−14% | −19% | −14% | −19% | −19% | −18% | 🟢 |
| records-10k/records/filter-set@orders | −13% | −22%..0% | −4% | −16% | −17% | −7% | −13% | 🔴 |
| records-10k/records/first-visit@orders | −14% | −17%..−9% | −13% | −12% | −16% | −14% | −11% | 🟢 |
| records-10k/records/last@orders | −24% | −28%..−22% | −23% | −27% | −24% | −26% | −24% | 🟢 |
| records-10k/records/next@orders | −21% | −24%..−17% | −21% | −23% | −20% | −21% | −18% | 🟢 |
| records-10k/records/prev@orders | −23% | −26%..−18% | −21% | −23% | −24% | −19% | −23% | 🟢 |
| records-10k/records/remove-row@orders | −53% | −54%..−52% | −53% | −53% | −52% | −53% | −53% | 🟢 |
| records-10k/records/sort-1@orders | −24% | −25%..−21% | −23% | −25% | −23% | −23% | −22% | 🟢 |
| records-10k/records/sort-3@orders | −19% | −22%..−16% | −21% | −20% | −18% | −18% | −18% | 🟢 |
| records-10k/records/sort-reverse@orders | −22% | −26%..−18% | −23% | −18% | −23% | −23% | −22% | 🟢 |
| records-1k/load/data | −29% | −32%..−24% | −29% | −26% | −31% | −28% | −27% | 🟢 |
| records-1k/load/model | −35% | −38%..−30% | −31% | −35% | −36% | −35% | −35% | 🟢 |
| records-1k/records/filter-set@orders | −11% | −13%..−7% | −9% | −12% | −9% | −11% | −9% | 🟢 |
| records-1k/records/sort-1@orders | −12% | −15%..−8% | −10% | −12% | −13% | −14% | −11% | 🟢 |
| records-walk/answer/panels | −67% | −70%..−64% | −65% | −69% | −67% | −67% | −67% | 🟢 |
| records-walk/answer/rows | −73% | −74%..−72% | −73% | −73% | −73% | −72% | −73% | 🟢 |
| slotForm/answer/cell | −87% | −87%..−86% | −86% | −87% | −87% | −86% | −87% | 🟢 |
| slotForm/answer/count-off | −82% | −83%..−81% | −82% | −82% | −82% | −82% | −82% | 🟢 |
| slotForm/answer/count-up | −88% | −88%..−88% | −88% | −88% | −88% | −88% | −88% | 🟢 |
| slotForm/answer/row-cell | −85% | −85%..−85% | −85% | −85% | −85% | −85% | −85% | 🟢 |
| slotForm/answer/screen | −51% | −55%..−47% | −53% | −49% | −49% | −52% | −52% | 🟢 |
| slotForm/answer/shared-name | −90% | −90%..−90% | −90% | −90% | −90% | −90% | −90% | 🟢 |
| slotForm/answer/slot-question | −48% | −50%..−47% | −49% | −48% | −50% | −48% | −49% | 🟢 |
| slotForm/answer/type | −43% | −50%..−36% | −46% | −47% | −44% | −41% | −39% | 🟢 |
| slotForm/load/data-again | −96% | −96%..−95% | −96% | −96% | −96% | −96% | −96% | 🟢 |
| slotForm/load/merge | −55% | −58%..−53% | −57% | −54% | −56% | −56% | −55% | 🟢 |
| slotForm/load/model | −30% | −32%..−27% | −28% | −31% | −31% | −28% | −31% | 🟢 |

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
- slotForm/load/data-again (30D): conditionRuns 25525 → 1977 (work), expressionRuns 65152 → 1928 (work), conditionsPasses 67 → 3 (work), surveyWrites 214 → 79 (work)
- slotForm/load/merge (7D): expressionRuns 1136 → 988 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 988 (work)
- slotForm/load/model (7D): expressionRuns 3740 → 3300 (work), rowsCreated 120 → 6 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3300 (work), rowsCreated 120 → 6 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
