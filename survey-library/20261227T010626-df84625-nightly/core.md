# survey-library · core · 27.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52035619972

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 40.9 | −3% | +9% | 🟢 **−50%** |
| calculations/answer/next3 | 81.3 | +2% | −4% | 🟢 **−44%** |
| calculations/load/model | 219 | 0% | +2% | 🟢 **−22%** |
| complexLogic/answer/first | 156 | −1% | +1% | 🟢 **−43%** |
| complexLogic/answer/next3 | 605 | −1% | 0% | 🟢 **−26%** |
| complexLogic/load/design | 1266 | +1% | +4% | 🟢 **−23%** |
| complexLogic/load/model | 1836 | 0% | +1% | 🟢 **−28%** |
| complexLogic/output/data ᶜ | 0.55 | −2% | −4% | −7% |
| complexLogic/output/dispose | 39.1 | −1% | −6% | 🟢 **−29%** |
| complexLogic/output/toJSON | 80.9 | −1% | −1% | −6% |
| expressions/answer/first | 744 | +3% | 0% | −9% |
| expressions/answer/next3 | 1499 | −1% | +1% | −3% |
| expressions/load/model | 6086 | −1% | 0% | +4% |
| large/load/design | 464 | 0% | +5% | +7% |
| large/load/model | 940 | 0% | +4% | +6% |
| large/output/data ᶜ | 0.07 | 0% | −12% | 0% |
| large/output/dispose | 49.1 | 0% | +2% | +4% |
| large/output/toJSON | 113 | +2% | −2% | +2% |
| manyPages/load/model | 788 | −1% | +5% | +7% |
| manyPages/pages/last ᶜ | 20.4 | −1% | +10% | +8% |
| manyPages/pages/locale | 34.4 | −1% | +4% | +1% |
| manyPages/pages/next10 | 64.6 | −1% | +1% | +1% |
| manyPages/pages/prev | 32.3 | +1% | 0% | −1% |
| manyPages/pages/preview | 862 | 0% | −1% | −3% |
| manyPages/pages/validate | 81.8 | +2% | +9% | +5% |
| records-10k/load/data | 701 | 0% | −2% | 🟢 **−28%** |
| records-10k/load/model | 119 | +2% | +2% | +6% |
| records-10k/output/data ᶜ | 0.09 | 0% | 0% | 0% |
| records-10k/output/dispose ᶜ | 9.48 | +11% | +12% | −9% |
| records-10k/output/toJSON | 19.1 | −4% | −2% | +2% |
| records-10k/records/add-row@orders | 301 | 0% | −1% | 🟢 **−24%** |
| records-10k/records/edit-cell@orders | 415 | +2% | −2% | 🟢 **−20%** |
| records-10k/records/filter-change@orders | 515 | −1% | −2% | 🟢 **−23%** |
| records-10k/records/filter-clear@orders | 484 | 0% | 0% | 🟢 **−25%** |
| records-10k/records/filter-set@orders | 398 | 0% | −4% | 🟢 **−23%** |
| records-10k/records/first-visit@orders | 531 | 0% | −3% | 🟢 **−22%** |
| records-10k/records/last@orders | 169 | 0% | −6% | 🟢 **−33%** |
| records-10k/records/next@orders | 189 | −2% | −4% | 🟢 **−34%** |
| records-10k/records/prev@orders | 191 | −3% | −3% | 🟢 **−31%** |
| records-10k/records/remove-row@orders | 437 | +1% | −2% | 🟢 **−23%** |
| records-10k/records/sort-1@orders | 206 | −1% | −3% | 🟢 **−30%** |
| records-10k/records/sort-3@orders | 255 | +1% | −4% | 🟢 **−27%** |
| records-10k/records/sort-reverse@orders | 238 | +1% | −4% | 🟢 **−30%** |
| records-1k/load/data | 213 | 0% | +1% | 🟢 **−20%** |
| records-1k/load/model | 96.9 | +2% | +3% | +3% |
| records-1k/records/filter-set@orders | 183 | +2% | +2% | 🟢 **−16%** |
| records-1k/records/next@orders | 62.3 | −2% | −3% | 🟢 **−37%** |
| records-1k/records/next@ordersPanel | 35.8 | 0% | −2% | −3% |
| records-1k/records/sort-1@orders | 43 | −1% | −1% | 🟢 **−23%** |
| records-1k/records/sort-1@ordersPanel | 27.3 | 0% | −1% | −6% |
| records-plain/records/next@panelsPaged | 19.7 | −3% | 0% | +3% |
| records-plain/records/sort-1@orders30 | 48.1 | −1% | +1% | 🟢 **−18%** |
| records-plain/records/sort-1@ordersPaged | 35.6 | 0% | −1% | 🟢 **−11%** |
| records-plain/records/sort-1@panels30 | 38.6 | 0% | +1% | −2% |
| records-plain/records/sort-1@panelsPaged | 29.3 | +2% | −3% | +2% |
| records-walk/answer/panels | 14.2 | +1% | +1% | 🟢 **−67%** |
| records-walk/answer/rows | 15.4 | −1% | +12% | 🟢 **−78%** |
| slotForm/answer/cell | 914 | 0% | −2% | n/a¹ |
| slotForm/answer/count-off | 923 | +2% | 0% | 🟢 **−79%** |
| slotForm/answer/count-on | 664 | +2% | −4% | 🟢 **−56%** |
| slotForm/answer/count-up | 773 | +1% | +1% | 🟢 **−85%** |
| slotForm/answer/row-cell | 901 | 0% | −3% | 🟢 **−84%** |
| slotForm/answer/screen | 192 | −1% | +3% | 🟢 **−47%** |
| slotForm/answer/shared-name | 722 | +1% | −1% | 🟢 **−89%** |
| slotForm/answer/slot-question | 611 | +1% | −3% | 🟢 **−50%** |
| slotForm/answer/type | 320 | +1% | 0% | 🟢 **−41%** |
| slotForm/load/data | 1356 | 0% | −2% | n/a² |
| slotForm/load/data-again | 876 | 0% | −1% | 🟢 **−95%** |
| slotForm/load/merge | 345 | 0% | +5% | 🟢 **−55%** |
| slotForm/load/model | 1974 | 0% | −1% | 🟢 **−32%** |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −50% | −58%..−37% | −48% | −55% | −51% | −45% | −42% | 🟢 |
| calculations/answer/next3 | −44% | −51%..−35% | −38% | −42% | −42% | −48% | −46% | 🟢 |
| calculations/load/model | −22% | −22%..−20% | −21% | −22% | −20% | −22% | −21% | 🟢 |
| complexLogic/answer/first | −43% | −45%..−41% | −43% | −43% | −44% | −42% | −41% | 🟢 |
| complexLogic/answer/next3 | −26% | −29%..−24% | −28% | −25% | −25% | −26% | −27% | 🟢 |
| complexLogic/load/design | −23% | −30%..−16% | −27% | −23% | −25% | −23% | −18% | 🟢 |
| complexLogic/load/model | −28% | −33%..−24% | −27% | −27% | −27% | −30% | −31% | 🟢 |
| complexLogic/output/dispose | −29% | −36%..−20% | −25% | −28% | −29% | −34% | −24% | 🟢 |
| records-10k/load/data | −28% | −29%..−26% | −28% | −27% | −28% | −26% | −27% | 🟢 |
| records-10k/records/add-row@orders | −24% | −27%..−20% | −25% | −24% | −21% | −23% | −24% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −24%..−17% | −21% | −22% | −19% | −22% | −18% | 🟢 |
| records-10k/records/filter-change@orders | −23% | −24%..−21% | −23% | −22% | −22% | −23% | −23% | 🟢 |
| records-10k/records/filter-clear@orders | −25% | −28%..−21% | −24% | −24% | −26% | −27% | −23% | 🟢 |
| records-10k/records/filter-set@orders | −23% | −26%..−20% | −24% | −22% | −24% | −21% | −23% | 🟢 |
| records-10k/records/first-visit@orders | −22% | −27%..−19% | −22% | −21% | −26% | −23% | −22% | 🟢 |
| records-10k/records/last@orders | −33% | −34%..−30% | −32% | −33% | −32% | −31% | −33% | 🟢 |
| records-10k/records/next@orders | −34% | −37%..−31% | −32% | −34% | −34% | −36% | −33% | 🟢 |
| records-10k/records/prev@orders | −31% | −33%..−27% | −31% | −30% | −31% | −28% | −32% | 🟢 |
| records-10k/records/remove-row@orders | −23% | −26%..−21% | −25% | −23% | −23% | −23% | −22% | 🟢 |
| records-10k/records/sort-1@orders | −30% | −31%..−29% | −30% | −30% | −30% | −30% | −29% | 🟢 |
| records-10k/records/sort-3@orders | −27% | −29%..−24% | −27% | −28% | −25% | −26% | −25% | 🟢 |
| records-10k/records/sort-reverse@orders | −30% | −33%..−28% | −32% | −29% | −30% | −31% | −32% | 🟢 |
| records-1k/load/data | −20% | −23%..−18% | −21% | −20% | −21% | −20% | −19% | 🟢 |
| records-1k/records/filter-set@orders | −16% | −21%..−11% | −16% | −17% | −14% | −14% | −19% | 🟢 |
| records-1k/records/next@orders | −37% | −39%..−35% | −37% | −38% | −36% | −36% | −38% | 🟢 |
| records-1k/records/sort-1@orders | −23% | −29%..−18% | −25% | −20% | −26% | −21% | −26% | 🟢 |
| records-plain/records/sort-1@orders30 | −18% | −28%..−9% | −26% | −17% | −16% | −19% | −17% | 🟢 |
| records-plain/records/sort-1@ordersPaged | −11% | −15%..−7% | −11% | −8% | −10% | −13% | −13% | 🟢 |
| records-walk/answer/panels | −67% | −69%..−65% | −67% | −68% | −67% | −68% | −66% | 🟢 |
| records-walk/answer/rows | −78% | −79%..−76% | −78% | −77% | −78% | −77% | −77% | 🟢 |
| slotForm/answer/count-off | −79% | −80%..−79% | −79% | −80% | −79% | −79% | −79% | 🟢 |
| slotForm/answer/count-on | −56% | −58%..−54% | −58% | −57% | −56% | −55% | −56% | 🟢 |
| slotForm/answer/count-up | −85% | −85%..−84% | −85% | −85% | −85% | −85% | −84% | 🟢 |
| slotForm/answer/row-cell | −84% | −84%..−84% | −84% | −84% | −84% | −84% | −84% | 🟢 |
| slotForm/answer/screen | −47% | −50%..−44% | −46% | −49% | −47% | −46% | −48% | 🟢 |
| slotForm/answer/shared-name | −89% | −90%..−88% | −89% | −89% | −89% | −89% | −89% | 🟢 |
| slotForm/answer/slot-question | −50% | −53%..−47% | −50% | −51% | −51% | −48% | −50% | 🟢 |
| slotForm/answer/type | −41% | −42%..−40% | −42% | −41% | −41% | −41% | −41% | 🟢 |
| slotForm/load/data-again | −95% | −95%..−95% | −95% | −95% | −95% | −95% | −95% | 🟢 |
| slotForm/load/merge | −55% | −57%..−53% | −56% | −55% | −56% | −53% | −55% | 🟢 |
| slotForm/load/model | −32% | −33%..−31% | −33% | −33% | −32% | −32% | −32% | 🟢 |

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
- slotForm/answer/row-cell (30D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3197 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 134 (work)
- slotForm/answer/shared-name (30D): conditionRuns 9299 → 1105 (work), expressionRuns 25178 → 2161 (work), conditionsPasses 29 → 7 (work), surveyWrites 22 → 7 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1608 (work)
- slotForm/answer/type (30D): expressionRuns 1240 → 640 (work)
- slotForm/load/data (7D): surveyWrites 95 → 80 (work)
- slotForm/load/data-again (30D): conditionRuns 25525 → 1977 (work), expressionRuns 65152 → 1928 (work), conditionsPasses 67 → 3 (work), surveyWrites 214 → 95 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 988 (work)
- slotForm/load/model (7D): expressionRuns 3300 → 3296 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3296 (work), rowsCreated 120 → 6 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
