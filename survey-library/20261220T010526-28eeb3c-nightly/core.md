# survey-library · core · 20.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/50562896656

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 27.6 | −1% | −2% | 🟢 **−50%** |
| calculations/answer/next3 | 55.2 | +6% | −2% | 🟢 **−59%** |
| calculations/load/model | 296 | +1% | +1% | 🟢 **−23%** |
| complexLogic/answer/first | 152 | +1% | +3% | 🟢 **−44%** |
| complexLogic/answer/next3 | 375 | +5% | −2% | 🟢 **−27%** |
| complexLogic/load/design | 1202 | +1% | −1% | 🟢 **−23%** |
| complexLogic/load/model | 2009 | +1% | −1% | 🟢 **−26%** |
| complexLogic/output/data ᶜ | 0.37 | −15% | 0% | +3% |
| complexLogic/output/dispose | 39.3 | −2% | +1% | 🟢 **−29%** |
| complexLogic/output/toJSON | 63.6 | −2% | −1% | 🟢 **−11%** |
| expressions/answer/first | 1036 | 0% | +1% | 🟢 **−20%** |
| expressions/answer/next3 | 1579 | −1% | −2% | 🟢 **−15%** |
| expressions/load/model | 7486 | 0% | +1% | −3% |
| large/load/design | 446 | −1% | 0% | +2% |
| large/load/model | 687 | 0% | 0% | −1% |
| large/output/data ᶜ | 0.07 | 0% | −12% | 0% |
| large/output/dispose | 38.7 | +3% | −2% | −5% |
| large/output/toJSON | 113 | 0% | −1% | −1% |
| manyPages/load/model | 851 | 0% | 0% | +2% |
| manyPages/pages/last ᶜ | 13.8 | 0% | 0% | 0% |
| manyPages/pages/locale | 30.8 | −2% | −1% | −1% |
| manyPages/pages/next10 | 74.8 | −1% | 0% | −1% |
| manyPages/pages/prev | 38.1 | −1% | +1% | 0% |
| manyPages/pages/preview | 1475 | 0% | +1% | −5% |
| manyPages/pages/validate | 102 | −4% | +2% | +1% |
| records-10k/load/data | 515 | 0% | +3% | 🟢 **−25%** |
| records-10k/load/model | 62.8 | +1% | −4% | +2% |
| records-10k/output/data ᶜ | 0.06 | 0% | 0% | 0% |
| records-10k/output/dispose ᶜ | 10.6 | +1% | −2% | +7% |
| records-10k/output/toJSON | 34.2 | −2% | 0% | −1% |
| records-10k/records/add-row@orders | 215 | 0% | −1% | 🟢 **−20%** |
| records-10k/records/edit-cell@orders | 354 | +1% | −7% | 🟢 **−20%** |
| records-10k/records/filter-change@orders | 305 | 0% | 🟢 **−12%** | 🟢 **−21%** |
| records-10k/records/filter-clear@orders | 296 | 0% | 🟢 **−11%** | 🟢 **−21%** |
| records-10k/records/filter-set@orders | 302 | 0% | 🟢 **−12%** | 🟢 **−22%** |
| records-10k/records/first-visit@orders | 317 | +1% | 🟢 **−12%** | 🟢 **−21%** |
| records-10k/records/last@orders | 176 | +1% | −5% | 🟢 **−26%** |
| records-10k/records/next@orders | 135 | +2% | 🟢 **−10%** | 🟢 **−30%** |
| records-10k/records/prev@orders | 131 | 0% | −2% | 🟢 **−26%** |
| records-10k/records/remove-row@orders | 764 | 0% | −6% | 🟢 **−23%** |
| records-10k/records/sort-1@orders | 142 | +2% | −1% | 🟢 **−24%** |
| records-10k/records/sort-3@orders | 228 | +1% | −2% | 🟢 **−23%** |
| records-10k/records/sort-reverse@orders | 250 | +1% | −1% | 🟢 **−25%** |
| records-1k/load/data | 151 | −1% | +2% | 🟢 **−19%** |
| records-1k/load/model | 108 | +1% | +1% | 0% |
| records-1k/records/filter-set@orders | 201 | −1% | 🟢 **−18%** | 🟢 **−20%** |
| records-1k/records/next@orders | 48.8 | 0% | 🟢 **−26%** | 🟢 **−34%** |
| records-1k/records/next@ordersPanel | 34.7 | −1% | −1% | −2% |
| records-1k/records/sort-1@orders | 48 | −1% | 🟢 **−13%** | 🟢 **−20%** |
| records-1k/records/sort-1@ordersPanel | 35.2 | −1% | −6% | −5% |
| records-plain/records/next@panelsPaged | 18.2 | 0% | −2% | +2% |
| records-plain/records/sort-1@orders30 | 26.6 | +1% | 🟢 **−26%** | 🟢 **−25%** |
| records-plain/records/sort-1@ordersPaged | 35 | 0% | −11% | −9% |
| records-plain/records/sort-1@panels30 | 32.7 | +4% | −4% | −2% |
| records-plain/records/sort-1@panelsPaged | 34.9 | 0% | −2% | +2% |
| records-walk/answer/panels | 24 | −2% | +1% | 🟢 **−68%** |
| records-walk/answer/rows | 17.1 | −1% | −7% | 🟢 **−77%** |
| slotForm/answer/cell | 670 | −5% | +2% | 🟢 **−86%** |
| slotForm/answer/count-off | 665 | +1% | +3% | 🟢 **−83%** |
| slotForm/answer/count-on | 1117 | 0% | +5% | n/a¹ |
| slotForm/answer/count-up | 915 | +1% | +3% | 🟢 **−85%** |
| slotForm/answer/row-cell | 1102 | 0% | +4% | n/a¹ |
| slotForm/answer/screen | 119 | +3% | +1% | 🟢 **−55%** |
| slotForm/answer/shared-name | 720 | +1% | 0% | 🟢 **−90%** |
| slotForm/answer/slot-question | 341 | 0% | −2% | 🟢 **−54%** |
| slotForm/answer/type | 422 | −3% | 0% | 🟢 **−45%** |
| slotForm/load/data | 947 | +1% | +5% | n/a² |
| slotForm/load/data-again | 744 | 0% | +4% | 🟢 **−95%** |
| slotForm/load/merge | 333 | +1% | 0% | 🟢 **−58%** |
| slotForm/load/model | 2642 | +1% | 0% | 🟢 **−34%** |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/records/filter-change@orders | −12% | −13%..−10% | −11% | −12% | −12% | −12% | −10% | 🟢 |
| records-10k/records/filter-clear@orders | −11% | −14%..−7% | −10% | −9% | −10% | −10% | −13% | 🟢 |
| records-10k/records/filter-set@orders | −12% | −15%..−9% | −11% | −12% | −10% | −13% | −14% | 🟢 |
| records-10k/records/first-visit@orders | −12% | −16%..−8% | −13% | −12% | −14% | −9% | −14% | 🟢 |
| records-10k/records/next@orders | −10% | −15%..−8% | −10% | −11% | −11% | −14% | −12% | 🟢 |
| records-1k/records/filter-set@orders | −18% | −21%..−15% | −16% | −17% | −18% | −18% | −20% | 🟢 |
| records-1k/records/next@orders | −26% | −27%..−24% | −27% | −25% | −26% | −25% | −26% | 🟢 |
| records-1k/records/sort-1@orders | −13% | −20%..−5% | −13% | −11% | −18% | −9% | −14% | 🟢 |
| records-plain/records/sort-1@orders30 | −26% | −28%..−24% | −27% | −26% | −25% | −24% | −26% | 🟢 |
| records-plain/records/sort-1@ordersPaged | −11% | −16%..−1% | −10% | −5% | −5% | −12% | −13% | 🔴 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −50% | −52%..−48% | −50% | −51% | −49% | −49% | −50% | 🟢 |
| calculations/answer/next3 | −59% | −62%..−57% | −58% | −60% | −59% | −59% | −61% | 🟢 |
| calculations/load/model | −23% | −26%..−21% | −24% | −24% | −24% | −24% | −21% | 🟢 |
| complexLogic/answer/first | −44% | −48%..−38% | −39% | −45% | −46% | −43% | −44% | 🟢 |
| complexLogic/answer/next3 | −27% | −34%..−15% | −23% | −21% | −20% | −30% | −30% | 🟢 |
| complexLogic/load/design | −23% | −25%..−21% | −22% | −24% | −24% | −24% | −23% | 🟢 |
| complexLogic/load/model | −26% | −27%..−24% | −26% | −26% | −26% | −25% | −25% | 🟢 |
| complexLogic/output/dispose | −29% | −35%..−18% | −27% | −30% | −29% | −29% | −20% | 🟢 |
| complexLogic/output/toJSON | −11% | −17%..−7% | −17% | −12% | −10% | −10% | −11% | 🟢 |
| expressions/answer/first | −20% | −27%..−14% | −17% | −24% | −19% | −20% | −24% | 🟢 |
| expressions/answer/next3 | −15% | −20%..−7% | −10% | −15% | −16% | −13% | −18% | 🟢 |
| records-10k/load/data | −25% | −27%..−23% | −25% | −26% | −23% | −25% | −25% | 🟢 |
| records-10k/records/add-row@orders | −20% | −22%..−18% | −20% | −21% | −21% | −19% | −20% | 🟢 |
| records-10k/records/edit-cell@orders | −20% | −22%..−19% | −21% | −20% | −20% | −20% | −20% | 🟢 |
| records-10k/records/filter-change@orders | −21% | −23%..−20% | −21% | −22% | −22% | −21% | −21% | 🟢 |
| records-10k/records/filter-clear@orders | −21% | −24%..−18% | −23% | −20% | −20% | −22% | −20% | 🟢 |
| records-10k/records/filter-set@orders | −22% | −24%..−19% | −20% | −23% | −21% | −22% | −22% | 🟢 |
| records-10k/records/first-visit@orders | −21% | −23%..−18% | −20% | −23% | −20% | −20% | −22% | 🟢 |
| records-10k/records/last@orders | −26% | −29%..−24% | −28% | −26% | −27% | −28% | −25% | 🟢 |
| records-10k/records/next@orders | −30% | −33%..−28% | −31% | −30% | −31% | −32% | −28% | 🟢 |
| records-10k/records/prev@orders | −26% | −28%..−22% | −24% | −23% | −26% | −26% | −27% | 🟢 |
| records-10k/records/remove-row@orders | −23% | −24%..−21% | −22% | −23% | −23% | −23% | −23% | 🟢 |
| records-10k/records/sort-1@orders | −24% | −30%..−16% | −19% | −20% | −27% | −23% | −26% | 🟢 |
| records-10k/records/sort-3@orders | −23% | −25%..−19% | −22% | −20% | −21% | −24% | −21% | 🟢 |
| records-10k/records/sort-reverse@orders | −25% | −29%..−20% | −26% | −24% | −28% | −23% | −23% | 🟢 |
| records-1k/load/data | −19% | −19%..−18% | −19% | −19% | −18% | −19% | −19% | 🟢 |
| records-1k/records/filter-set@orders | −20% | −23%..−15% | −21% | −21% | −18% | −19% | −17% | 🟢 |
| records-1k/records/next@orders | −34% | −36%..−31% | −33% | −32% | −35% | −35% | −34% | 🟢 |
| records-1k/records/sort-1@orders | −20% | −26%..−14% | −16% | −23% | −22% | −18% | −21% | 🟢 |
| records-plain/records/sort-1@orders30 | −25% | −30%..−17% | −20% | −25% | −24% | −28% | −23% | 🟢 |
| records-walk/answer/panels | −68% | −68%..−68% | −68% | −68% | −68% | −68% | −68% | 🟢 |
| records-walk/answer/rows | −77% | −78%..−76% | −77% | −78% | −78% | −76% | −77% | 🟢 |
| slotForm/answer/cell | −86% | −87%..−85% | −86% | −86% | −86% | −86% | −85% | 🟢 |
| slotForm/answer/count-off | −83% | −84%..−81% | −83% | −83% | −83% | −83% | −81% | 🟢 |
| slotForm/answer/count-up | −85% | −86%..−85% | −85% | −85% | −85% | −86% | −85% | 🟢 |
| slotForm/answer/screen | −55% | −57%..−53% | −54% | −54% | −57% | −56% | −55% | 🟢 |
| slotForm/answer/shared-name | −90% | −90%..−89% | −90% | −90% | −90% | −89% | −90% | 🟢 |
| slotForm/answer/slot-question | −54% | −58%..−51% | −57% | −54% | −55% | −53% | −54% | 🟢 |
| slotForm/answer/type | −45% | −48%..−42% | −46% | −44% | −45% | −47% | −45% | 🟢 |
| slotForm/load/data-again | −95% | −95%..−94% | −95% | −94% | −95% | −95% | −94% | 🟢 |
| slotForm/load/merge | −58% | −58%..−57% | −58% | −58% | −58% | −57% | −58% | 🟢 |
| slotForm/load/model | −34% | −35%..−32% | −34% | −34% | −33% | −33% | −34% | 🟢 |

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
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2334 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 134 (work)
- slotForm/answer/shared-name (30D): conditionRuns 9299 → 1105 (work), expressionRuns 25178 → 2161 (work), conditionsPasses 29 → 7 (work), surveyWrites 22 → 7 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1608 (work)
- slotForm/answer/type (30D): expressionRuns 1240 → 640 (work)
- slotForm/load/data (7D): surveyWrites 79 → 95 (work)
- slotForm/load/data-again (7D): surveyWrites 79 → 95 (work)
- slotForm/load/data-again (30D): conditionRuns 25525 → 1977 (work), expressionRuns 65152 → 1928 (work), conditionsPasses 67 → 3 (work), surveyWrites 214 → 95 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 988 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3300 (work), rowsCreated 120 → 6 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
