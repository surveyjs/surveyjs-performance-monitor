# survey-library · core · 18.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50198085837

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 26.5 | +3% | −1% | 🟢 **−49%** |
| calculations/answer/next3 | 69.4 | −1% | +5% | 🟢 **−60%** |
| calculations/load/model | 439 | 0% | 0% | 🟢 **−18%** |
| complexLogic/answer/first | 201 | +1% | 🟢 **−12%** | 🟢 **−40%** |
| complexLogic/answer/next3 | 598 | 0% | 🟢 **−12%** | 🟢 **−29%** |
| complexLogic/load/design | 950 | +3% | 🟢 **−24%** | 🟢 **−25%** |
| complexLogic/load/model | 2621 | 0% | 🟢 **−21%** | 🟢 **−24%** |
| complexLogic/output/data ᶜ | 0.35 | −3% | 0% | +3% |
| complexLogic/output/dispose | 36.3 | −3% | 🟢 **−28%** | 🟢 **−24%** |
| complexLogic/output/toJSON | 80.2 | −1% | −6% | −10% |
| expressions/answer/first | 857 | 0% | +1% | 🟢 **−14%** |
| expressions/answer/next3 | 1640 | 0% | 0% | 🟢 **−14%** |
| expressions/load/model | 5903 | −1% | 0% | −4% |
| large/load/design | 803 | −1% | −1% | +6% |
| large/load/model | 881 | +1% | 0% | −1% |
| large/output/data ᶜ | 0.08 | 0% | 0% | 0% |
| large/output/dispose | 54.1 | 0% | −2% | 0% |
| large/output/toJSON | 120 | 0% | −1% | 🟢 **−13%** |
| manyPages/load/model | 876 | +1% | 0% | +3% |
| manyPages/pages/last ᶜ | 11.7 | +10% | −1% | +4% |
| manyPages/pages/locale | 32.2 | +1% | −3% | +2% |
| manyPages/pages/next10 | 64.6 | 0% | −1% | +1% |
| manyPages/pages/prev | 38.1 | +2% | 0% | +1% |
| manyPages/pages/preview | 1131 | −1% | 0% | −1% |
| manyPages/pages/validate | 66.5 | +6% | +4% | +3% |
| records-10k/load/data | 936 | 0% | +2% | 🟢 **−55%** |
| records-10k/load/model | 113 | −1% | +3% | 🟢 **−31%** |
| records-10k/output/data ᶜ | 0.12 | 0% | 0% | 0% |
| records-10k/output/dispose ᶜ | 9.52 | −3% | +15% | −2% |
| records-10k/output/toJSON | 26.3 | +3% | −4% | −2% |
| records-10k/records/add-row@orders | 299 | −2% | +3% | 🟢 **−21%** |
| records-10k/records/edit-cell@orders | 491 | 0% | 0% | 🟢 **−17%** |
| records-10k/records/filter-change@orders | 435 | −1% | +1% | 🟢 **−15%** |
| records-10k/records/filter-clear@orders | 517 | +1% | +1% | 🟢 **−16%** |
| records-10k/records/filter-set@orders | 581 | 0% | +1% | 🟢 **−14%** |
| records-10k/records/first-visit@orders | 332 | −1% | +2% | 🟢 **−13%** |
| records-10k/records/last@orders | 124 | −1% | +1% | 🟢 **−27%** |
| records-10k/records/next@orders | 148 | 0% | +2% | 🟢 **−21%** |
| records-10k/records/prev@orders | 245 | −1% | +2% | 🟢 **−23%** |
| records-10k/records/remove-row@orders | 502 | 0% | +2% | 🟢 **−55%** |
| records-10k/records/sort-1@orders | 134 | −3% | 0% | 🟢 **−23%** |
| records-10k/records/sort-3@orders | 176 | +2% | +1% | 🟢 **−17%** |
| records-10k/records/sort-reverse@orders | 193 | −1% | +1% | 🟢 **−24%** |
| records-1k/load/data | 279 | +1% | −4% | 🟢 **−24%** |
| records-1k/load/model | 103 | 0% | 0% | 🟢 **−34%** |
| records-1k/records/filter-set@orders | 377 | +2% | +1% | −9% |
| records-1k/records/next@orders | 64.9 | −1% | +1% | −7% |
| records-1k/records/next@ordersPanel | 36.6 | −1% | +2% | +2% |
| records-1k/records/sort-1@orders | 60.2 | 0% | −1% | 🟢 **−12%** |
| records-1k/records/sort-1@ordersPanel | 36.8 | −1% | 0% | +1% |
| records-plain/records/next@panelsPaged | 36.6 | +2% | +3% | +7% |
| records-plain/records/sort-1@orders30 | 37.2 | +2% | 0% | −5% |
| records-plain/records/sort-1@ordersPaged | 22.8 | 0% | +3% | −2% |
| records-plain/records/sort-1@panels30 | 37.7 | +2% | +3% | −1% |
| records-plain/records/sort-1@panelsPaged | 33.7 | +1% | +3% | −4% |
| records-walk/answer/panels | 11.1 | 0% | −5% | 🟢 **−74%** |
| records-walk/answer/rows | 26.3 | 0% | −1% | 🟢 **−75%** |
| slotForm/answer/cell | 883 | −1% | 🟢 **−21%** | n/a¹ |
| slotForm/answer/count-off | 1324 | +1% | 🟢 **−12%** | n/a¹ |
| slotForm/answer/count-on | 567 | 0% | 🟢 **−25%** | 🟢 **−70%** |
| slotForm/answer/count-up | 589 | −1% | 🟢 **−24%** | 🟢 **−88%** |
| slotForm/answer/row-cell | 663 | +2% | 🟢 **−23%** | 🟢 **−84%** |
| slotForm/answer/screen | 126 | −1% | 🟢 **−22%** | 🟢 **−43%** |
| slotForm/answer/shared-name | 928 | 0% | 🟢 **−22%** | n/a¹ |
| slotForm/answer/slot-question | 559 | +1% | 🟢 **−20%** | 🟢 **−52%** |
| slotForm/answer/type | 240 | +9% | 🟢 **−36%** | 🟢 **−46%** |
| slotForm/load/data | 862 | 0% | 🟢 **−34%** | n/a² |
| slotForm/load/data-again | 683 | 0% | 🟢 **−31%** | 🟢 **−95%** |
| slotForm/load/merge | 325 | −1% | 🟢 **−28%** | 🟢 **−57%** |
| slotForm/load/model | 2537 | 0% | 🟢 **−28%** | 🟢 **−33%** |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −12% | −13%..−8% | −12% | −11% | −10% | −8% | −11% | 🟢 |
| complexLogic/answer/next3 | −12% | −13%..−9% | −12% | −11% | −12% | −11% | −9% | 🟢 |
| complexLogic/load/design | −24% | −26%..−23% | −24% | −24% | −25% | −24% | −25% | 🟢 |
| complexLogic/load/model | −21% | −23%..−20% | −21% | −23% | −21% | −22% | −21% | 🟢 |
| complexLogic/output/dispose | −28% | −35%..−15% | −30% | −30% | −20% | −20% | −27% | 🟢 |
| slotForm/answer/cell | −21% | −23%..−19% | −21% | −20% | −21% | −20% | −22% | 🟢 |
| slotForm/answer/count-off | −12% | −32%..−5% | −27% | −17% | −9% | −22% | −22% | 🟢 |
| slotForm/answer/count-on | −25% | −29%..−19% | −27% | −21% | −27% | −23% | −25% | 🟢 |
| slotForm/answer/count-up | −24% | −25%..−22% | −24% | −25% | −23% | −24% | −24% | 🟢 |
| slotForm/answer/row-cell | −23% | −28%..−16% | −23% | −20% | −18% | −23% | −26% | 🟢 |
| slotForm/answer/screen | −22% | −25%..−14% | −18% | −19% | −16% | −21% | −24% | 🟢 |
| slotForm/answer/shared-name | −22% | −25%..−20% | −22% | −22% | −23% | −21% | −24% | 🟢 |
| slotForm/answer/slot-question | −20% | −22%..−19% | −20% | −21% | −20% | −22% | −21% | 🟢 |
| slotForm/answer/type | −36% | −49%..−17% | −30% | −45% | −29% | −39% | −28% | 🟢 |
| slotForm/load/data | −34% | −34%..−34% | −34% | −34% | −34% | −34% | −34% | 🟢 |
| slotForm/load/data-again | −31% | −33%..−29% | −33% | −31% | −30% | −31% | −30% | 🟢 |
| slotForm/load/merge | −28% | −31%..−23% | −29% | −27% | −24% | −26% | −28% | 🟢 |
| slotForm/load/model | −28% | −29%..−27% | −28% | −29% | −28% | −27% | −28% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −49% | −56%..−43% | −50% | −48% | −47% | −55% | −49% | 🟢 |
| calculations/answer/next3 | −60% | −64%..−56% | −59% | −61% | −62% | −62% | −58% | 🟢 |
| calculations/load/model | −18% | −21%..−15% | −18% | −15% | −18% | −18% | −19% | 🟢 |
| complexLogic/answer/first | −40% | −44%..−35% | −37% | −40% | −43% | −41% | −39% | 🟢 |
| complexLogic/answer/next3 | −29% | −29%..−27% | −29% | −28% | −28% | −28% | −28% | 🟢 |
| complexLogic/load/design | −25% | −33%..−16% | −25% | −24% | −32% | −23% | −21% | 🟢 |
| complexLogic/load/model | −24% | −25%..−23% | −24% | −24% | −23% | −24% | −24% | 🟢 |
| complexLogic/output/dispose | −24% | −31%..−17% | −23% | −23% | −27% | −28% | −20% | 🟢 |
| expressions/answer/first | −14% | −17%..−11% | −14% | −12% | −15% | −13% | −15% | 🟢 |
| expressions/answer/next3 | −14% | −18%..−10% | −12% | −14% | −16% | −17% | −13% | 🟢 |
| large/output/toJSON | −13% | −19%..−7% | −15% | −14% | −15% | −9% | −11% | 🟢 |
| records-10k/load/data | −55% | −57%..−53% | −53% | −55% | −54% | −55% | −56% | 🟢 |
| records-10k/load/model | −31% | −33%..−30% | −31% | −32% | −32% | −30% | −31% | 🟢 |
| records-10k/records/add-row@orders | −21% | −24%..−18% | −22% | −21% | −19% | −20% | −22% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −20%..−14% | −16% | −15% | −17% | −18% | −19% | 🟢 |
| records-10k/records/filter-change@orders | −15% | −16%..−13% | −15% | −14% | −16% | −15% | −14% | 🟢 |
| records-10k/records/filter-clear@orders | −16% | −18%..−14% | −16% | −15% | −17% | −15% | −17% | 🟢 |
| records-10k/records/filter-set@orders | −14% | −16%..−12% | −13% | −15% | −15% | −13% | −14% | 🟢 |
| records-10k/records/first-visit@orders | −13% | −18%..−9% | −14% | −16% | −11% | −15% | −12% | 🟢 |
| records-10k/records/last@orders | −27% | −31%..−22% | −27% | −25% | −24% | −26% | −30% | 🟢 |
| records-10k/records/next@orders | −21% | −25%..−19% | −24% | −22% | −23% | −20% | −21% | 🟢 |
| records-10k/records/prev@orders | −23% | −28%..−19% | −25% | −21% | −22% | −24% | −26% | 🟢 |
| records-10k/records/remove-row@orders | −55% | −57%..−53% | −55% | −55% | −54% | −54% | −56% | 🟢 |
| records-10k/records/sort-1@orders | −23% | −27%..−21% | −26% | −24% | −24% | −22% | −23% | 🟢 |
| records-10k/records/sort-3@orders | −17% | −22%..−13% | −13% | −19% | −19% | −18% | −18% | 🟢 |
| records-10k/records/sort-reverse@orders | −24% | −24%..−22% | −24% | −23% | −23% | −23% | −23% | 🟢 |
| records-1k/load/data | −24% | −28%..−21% | −25% | −22% | −26% | −25% | −23% | 🟢 |
| records-1k/load/model | −34% | −37%..−31% | −36% | −34% | −34% | −32% | −35% | 🟢 |
| records-1k/records/sort-1@orders | −12% | −15%..−6% | −14% | −9% | −10% | −9% | −11% | 🟢 |
| records-walk/answer/panels | −74% | −77%..−71% | −76% | −74% | −74% | −75% | −72% | 🟢 |
| records-walk/answer/rows | −75% | −76%..−74% | −75% | −76% | −75% | −76% | −75% | 🟢 |
| slotForm/answer/count-on | −70% | −73%..−65% | −70% | −70% | −71% | −68% | −67% | 🟢 |
| slotForm/answer/count-up | −88% | −88%..−87% | −88% | −88% | −88% | −87% | −87% | 🟢 |
| slotForm/answer/row-cell | −84% | −85%..−81% | −84% | −82% | −84% | −83% | −81% | 🟢 |
| slotForm/answer/screen | −43% | −47%..−43% | −45% | −45% | −46% | −43% | −45% | 🟢 |
| slotForm/answer/slot-question | −52% | −52%..−51% | −52% | −52% | −51% | −51% | −52% | 🟢 |
| slotForm/answer/type | −46% | −49%..−43% | −46% | −44% | −48% | −48% | −47% | 🟢 |
| slotForm/load/data-again | −95% | −96%..−95% | −95% | −95% | −96% | −96% | −96% | 🟢 |
| slotForm/load/merge | −57% | −58%..−56% | −58% | −57% | −57% | −56% | −57% | 🟢 |
| slotForm/load/model | −33% | −36%..−29% | −32% | −33% | −29% | −33% | −34% | 🟢 |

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
- slotForm/answer/count-off (7D): expressionRuns 4034 → 3322 (work)
- slotForm/answer/count-on (7D): expressionRuns 3975 → 3323 (work)
- slotForm/answer/count-on (30D): conditionRuns 5950 → 3788 (work), expressionRuns 6892 → 3323 (work), conditionsPasses 7 → 5 (work), surveyWrites 55 → 71 (work)
- slotForm/answer/count-up (7D): expressionRuns 2810 → 2334 (work)
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2334 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/row-cell (7D): expressionRuns 3833 → 3197 (work)
- slotForm/answer/row-cell (30D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3197 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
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
