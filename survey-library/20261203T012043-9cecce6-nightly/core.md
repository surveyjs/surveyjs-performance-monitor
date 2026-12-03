# survey-library · core · 03.12.2026 01:20 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47010723395

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 23 | +2% | 🟢 **−54%** | 🟢 **−60%** |
| calculations/answer/next3 | 112 | +3% | 🟢 **−48%** | 🟢 **−53%** |
| calculations/load/model | 209 | +4% | 🟢 **−25%** | 🟢 **−21%** |
| complexLogic/answer/first | 178 | 0% | 🟢 **−31%** | 🟢 **−30%** |
| complexLogic/answer/next3 | 431 | +1% | 🟢 **−23%** | 🟢 **−17%** |
| complexLogic/load/design | 1271 | +1% | −2% | +4% |
| complexLogic/load/model | 2795 | 0% | −3% | 0% |
| complexLogic/output/data ᶜ | 0.36 | +3% | +6% | +6% |
| complexLogic/output/dispose | 52.8 | −1% | −3% | 🔴 **+11%** |
| complexLogic/output/toJSON | 85 | +1% | −1% | 0% |
| expressions/answer/first | 751 | 0% | 🟢 **−21%** | −9% |
| expressions/answer/next3 | 1633 | +4% | 🟢 **−14%** | −6% |
| expressions/load/model | 5742 | 0% | −4% | −4% |
| large/load/design | 657 | −1% | +1% | +9% |
| large/load/model | 699 | 0% | −2% | 🟢 **−12%** |
| large/output/data ᶜ | 0.07 | 0% | −7% | 0% |
| large/output/dispose | 63.1 | +1% | −2% | −1% |
| large/output/toJSON | 97.1 | −3% | −2% | 🟢 **−13%** |
| manyPages/load/model | 925 | +1% | +1% | −3% |
| manyPages/pages/last ᶜ | 10.9 | −1% | −2% | +1% |
| manyPages/pages/locale | 21.4 | 0% | 0% | +4% |
| manyPages/pages/next10 | 82 | −1% | 0% | 0% |
| manyPages/pages/prev | 26.3 | −2% | −1% | +1% |
| manyPages/pages/preview | 1179 | −1% | −2% | +2% |
| manyPages/pages/validate | 83.1 | −4% | +3% | +8% |
| records-10k/load/data | 666 | 0% | −1% | 🟢 **−45%** |
| records-10k/load/model | 79.7 | 0% | −3% | 🟢 **−36%** |
| records-10k/output/data ᶜ | 0.11 | 0% | 0% | +5% |
| records-10k/output/dispose ᶜ | 9.8 | +1% | +5% | +15% |
| records-10k/output/toJSON | 21.6 | −4% | +1% | −6% |
| records-10k/records/add-row@orders | 467 | −1% | −6% | −5% |
| records-10k/records/edit-cell@orders | 521 | +1% | −5% | −3% |
| records-10k/records/filter-change@orders | 395 | −1% | +1% | 🟢 **−11%** |
| records-10k/records/filter-clear@orders | 388 | 0% | 0% | 🟢 **−13%** |
| records-10k/records/filter-set@orders | 399 | 0% | +1% | 🟢 **−11%** |
| records-10k/records/first-visit@orders | 402 | −1% | +1% | 🟢 **−9%** |
| records-10k/records/last@orders | 178 | −2% | +4% | 🟢 **−58%** |
| records-10k/records/next@orders | 197 | 0% | +4% | 🟢 **−57%** |
| records-10k/records/prev@orders | 208 | +3% | +2% | 🟢 **−57%** |
| records-10k/records/remove-row@orders | 594 | −1% | −1% | 🟢 **−50%** |
| records-10k/records/sort-1@orders | 180 | −2% | +5% | 🟢 **−58%** |
| records-10k/records/sort-3@orders | 296 | +1% | +3% | 🟢 **−48%** |
| records-10k/records/sort-reverse@orders | 186 | −2% | +3% | 🟢 **−57%** |
| records-1k/load/data | 180 | +2% | −2% | 🟢 **−13%** |
| records-1k/load/model | 61.8 | +3% | 0% | 🟢 **−33%** |
| records-1k/records/filter-set@orders | 251 | 0% | −1% | 🟢 **−20%** |
| records-1k/records/next@orders | 72.3 | −2% | +1% | 🟢 **−79%** |
| records-1k/records/next@ordersPanel | 22.3 | +1% | 0% | 🟢 **−72%** |
| records-1k/records/sort-1@orders | 60.9 | −1% | −1% | 🟢 **−81%** |
| records-1k/records/sort-1@ordersPanel | 36.7 | +1% | −3% | 🟢 **−65%** |
| records-plain/records/next@panelsPaged | 19.5 | −1% | +3% | 🟢 **−65%** |
| records-plain/records/sort-1@orders30 | 34.1 | 0% | −4% | 🟢 **−87%** |
| records-plain/records/sort-1@ordersPaged | 28.2 | 0% | 0% | 🟢 **−77%** |
| records-plain/records/sort-1@panels30 | 35.3 | +4% | 0% | 🟢 **−65%** |
| records-plain/records/sort-1@panelsPaged | 21.6 | −2% | +7% | 🟢 **−54%** |
| records-walk/answer/panels | 12.9 | −5% | 🟢 **−72%** | 🟢 **−70%** |
| records-walk/answer/rows | 14.8 | 0% | 🟢 **−79%** | 🟢 **−77%** |
| slotForm/answer/cell | 650 | 0% | 🟢 **−83%** | 🟢 **−82%** |
| slotForm/answer/count-off | 852 | −2% | 🟢 **−74%** | 🟢 **−76%** |
| slotForm/answer/count-on | 810 | 0% | 🟢 **−52%** | 🟢 **−56%** |
| slotForm/answer/count-up | 781 | 0% | 🟢 **−81%** | 🟢 **−80%** |
| slotForm/answer/row-cell | 838 | 0% | 🟢 **−82%** | 🟢 **−82%** |
| slotForm/answer/screen | 232 | +1% | 🟢 **−40%** | 🟢 **−37%** |
| slotForm/answer/shared-name | 929 | 0% | 🟢 **−86%** | 🟢 **−86%** |
| slotForm/answer/slot-question | 476 | −1% | 🟢 **−39%** | 🟢 **−39%** |
| slotForm/answer/type | 608 | −1% | 🟢 **−22%** | 🟢 **−21%** |
| slotForm/load/data | 1257 | −3% | n/a¹ | n/a¹ |
| slotForm/load/data-again | 1051 | 0% | 🟢 **−94%** | 🟢 **−93%** |
| slotForm/load/merge | 355 | 0% | 🟢 **−38%** | 🟢 **−36%** |
| slotForm/load/model | 2495 | +1% | −8% | −5% |

n/a:
- ¹ Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −54% | −58%..−49% | −52% | −54% | −52% | −55% | −57% | 🟢 |
| calculations/answer/next3 | −48% | −50%..−45% | −49% | −48% | −48% | −46% | −48% | 🟢 |
| calculations/load/model | −25% | −27%..−23% | −24% | −26% | −25% | −27% | −25% | 🟢 |
| complexLogic/answer/first | −31% | −37%..−26% | −34% | −35% | −33% | −28% | −30% | 🟢 |
| complexLogic/answer/next3 | −23% | −28%..−17% | −25% | −25% | −20% | −20% | −23% | 🟢 |
| expressions/answer/first | −21% | −25%..−16% | −20% | −22% | −24% | −18% | −22% | 🟢 |
| expressions/answer/next3 | −14% | −17%..−11% | −13% | −16% | −12% | −14% | −14% | 🟢 |
| records-walk/answer/panels | −72% | −74%..−70% | −71% | −73% | −71% | −72% | −73% | 🟢 |
| records-walk/answer/rows | −79% | −81%..−75% | −80% | −76% | −77% | −79% | −79% | 🟢 |
| slotForm/answer/cell | −83% | −84%..−82% | −83% | −82% | −83% | −83% | −83% | 🟢 |
| slotForm/answer/count-off | −74% | −78%..−70% | −77% | −74% | −73% | −73% | −73% | 🟢 |
| slotForm/answer/count-on | −52% | −54%..−51% | −52% | −53% | −53% | −52% | −51% | 🟢 |
| slotForm/answer/count-up | −81% | −82%..−79% | −81% | −82% | −80% | −81% | −80% | 🟢 |
| slotForm/answer/row-cell | −82% | −83%..−81% | −82% | −82% | −82% | −82% | −82% | 🟢 |
| slotForm/answer/screen | −40% | −45%..−35% | −37% | −43% | −40% | −39% | −41% | 🟢 |
| slotForm/answer/shared-name | −86% | −87%..−86% | −87% | −86% | −86% | −86% | −87% | 🟢 |
| slotForm/answer/slot-question | −39% | −40%..−38% | −39% | −39% | −40% | −39% | −39% | 🟢 |
| slotForm/answer/type | −22% | −25%..−22% | −23% | −24% | −24% | −24% | −22% | 🟢 |
| slotForm/load/data-again | −94% | −94%..−93% | −93% | −94% | −94% | −94% | −94% | 🟢 |
| slotForm/load/merge | −38% | −40%..−35% | −37% | −37% | −39% | −36% | −38% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −60% | −62%..−58% | −60% | −60% | −62% | −60% | −60% | 🟢 |
| calculations/answer/next3 | −53% | −55%..−52% | −53% | −52% | −54% | −54% | −54% | 🟢 |
| calculations/load/model | −21% | −24%..−19% | −22% | −22% | −22% | −20% | −23% | 🟢 |
| complexLogic/answer/first | −30% | −34%..−24% | −33% | −28% | −28% | −29% | −28% | 🟢 |
| complexLogic/answer/next3 | −17% | −21%..−14% | −19% | −16% | −19% | −18% | −15% | 🟢 |
| complexLogic/output/dispose | +11% | +9%..+18% | +13% | +10% | +13% | +15% | +16% | 🟢 |
| large/load/model | −12% | −13%..−11% | −12% | −11% | −12% | −12% | −12% | 🟢 |
| large/output/toJSON | −13% | −20%..−5% | −18% | −13% | −11% | −8% | −12% | 🟢 |
| records-10k/load/data | −45% | −46%..−44% | −45% | −44% | −46% | −46% | −45% | 🟢 |
| records-10k/load/model | −36% | −37%..−35% | −36% | −36% | −35% | −36% | −36% | 🟢 |
| records-10k/records/filter-change@orders | −11% | −12%..−10% | −11% | −11% | −11% | −10% | −11% | 🟢 |
| records-10k/records/filter-clear@orders | −13% | −14%..−11% | −13% | −12% | −12% | −12% | −12% | 🟢 |
| records-10k/records/filter-set@orders | −11% | −15%..−7% | −11% | −9% | −14% | −11% | −11% | 🟢 |
| records-10k/records/first-visit@orders | −9% | −13%..−7% | −12% | −8% | −9% | −10% | −10% | 🟢 |
| records-10k/records/last@orders | −58% | −58%..−57% | −58% | −58% | −58% | −58% | −57% | 🟢 |
| records-10k/records/next@orders | −57% | −58%..−55% | −57% | −57% | −56% | −56% | −58% | 🟢 |
| records-10k/records/prev@orders | −57% | −60%..−55% | −56% | −59% | −58% | −58% | −57% | 🟢 |
| records-10k/records/remove-row@orders | −50% | −51%..−49% | −50% | −51% | −49% | −50% | −50% | 🟢 |
| records-10k/records/sort-1@orders | −58% | −59%..−56% | −57% | −58% | −58% | −57% | −58% | 🟢 |
| records-10k/records/sort-3@orders | −48% | −50%..−47% | −48% | −48% | −49% | −49% | −48% | 🟢 |
| records-10k/records/sort-reverse@orders | −57% | −59%..−54% | −55% | −58% | −56% | −56% | −58% | 🟢 |
| records-1k/load/data | −13% | −17%..−8% | −10% | −16% | −13% | −13% | −11% | 🟢 |
| records-1k/load/model | −33% | −36%..−31% | −32% | −34% | −34% | −33% | −35% | 🟢 |
| records-1k/records/filter-set@orders | −20% | −22%..−18% | −20% | −20% | −21% | −21% | −19% | 🟢 |
| records-1k/records/next@orders | −79% | −79%..−78% | −79% | −79% | −79% | −78% | −79% | 🟢 |
| records-1k/records/next@ordersPanel | −72% | −74%..−70% | −72% | −73% | −72% | −70% | −71% | 🟢 |
| records-1k/records/sort-1@orders | −81% | −81%..−80% | −81% | −80% | −81% | −80% | −80% | 🟢 |
| records-1k/records/sort-1@ordersPanel | −65% | −66%..−63% | −64% | −64% | −65% | −65% | −65% | 🟢 |
| records-plain/records/next@panelsPaged | −65% | −68%..−63% | −65% | −68% | −66% | −65% | −65% | 🟢 |
| records-plain/records/sort-1@orders30 | −87% | −87%..−87% | −87% | −87% | −87% | −87% | −87% | 🟢 |
| records-plain/records/sort-1@ordersPaged | −77% | −78%..−75% | −76% | −76% | −77% | −76% | −77% | 🟢 |
| records-plain/records/sort-1@panels30 | −65% | −68%..−64% | −65% | −67% | −67% | −66% | −65% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −54% | −56%..−51% | −55% | −54% | −53% | −52% | −54% | 🟢 |
| records-walk/answer/panels | −70% | −71%..−67% | −68% | −70% | −69% | −70% | −70% | 🟢 |
| records-walk/answer/rows | −77% | −78%..−75% | −76% | −77% | −77% | −77% | −78% | 🟢 |
| slotForm/answer/cell | −82% | −83%..−82% | −82% | −83% | −82% | −83% | −82% | 🟢 |
| slotForm/answer/count-off | −76% | −77%..−75% | −76% | −76% | −75% | −76% | −76% | 🟢 |
| slotForm/answer/count-on | −56% | −57%..−55% | −56% | −56% | −55% | −57% | −56% | 🟢 |
| slotForm/answer/count-up | −80% | −81%..−79% | −79% | −80% | −80% | −80% | −80% | 🟢 |
| slotForm/answer/row-cell | −82% | −83%..−80% | −82% | −81% | −82% | −82% | −82% | 🟢 |
| slotForm/answer/screen | −37% | −39%..−35% | −36% | −38% | −38% | −37% | −37% | 🟢 |
| slotForm/answer/shared-name | −86% | −87%..−86% | −86% | −87% | −86% | −87% | −86% | 🟢 |
| slotForm/answer/slot-question | −39% | −40%..−37% | −40% | −39% | −39% | −38% | −38% | 🟢 |
| slotForm/answer/type | −21% | −25%..−17% | −20% | −22% | −24% | −19% | −20% | 🟢 |
| slotForm/load/data-again | −93% | −94%..−93% | −94% | −94% | −94% | −93% | −93% | 🟢 |
| slotForm/load/merge | −36% | −41%..−31% | −38% | −36% | −33% | −35% | −39% | 🟢 |

## Counters (information)
- calculations/answer/first (7D): expressionRuns 184 → 182 (work)
- calculations/answer/first (30D): expressionRuns 184 → 182 (work)
- calculations/answer/next3 (7D): expressionRuns 526 → 522 (work)
- calculations/answer/next3 (30D): expressionRuns 526 → 522 (work)
- calculations/load/model (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/model (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work)
- complexLogic/answer/next3 (7D): conditionRuns 546 → 319 (work), expressionRuns 487 → 268 (work)
- complexLogic/answer/next3 (30D): conditionRuns 546 → 319 (work), expressionRuns 487 → 268 (work)
- complexLogic/load/model (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/model (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/model (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/model (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- records-10k/load/data (7D): conditionRuns 40040 → 20030 (work), expressionRuns 60770 → 60746 (work)
- records-10k/load/data (30D): conditionRuns 40085 → 20030 (work), expressionRuns 60860 → 60746 (work)
- records-10k/load/model (7D): expressionRuns 120 → 116 (work)
- records-10k/load/model (30D): expressionRuns 120 → 116 (work)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/prev@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/remove-row@orders (7D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40592 (work)
- records-10k/records/remove-row@orders (30D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40592 (work)
- records-10k/records/sort-1@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-3@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-reverse@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/data (7D): conditionRuns 4040 → 2030 (work), expressionRuns 6770 → 6746 (work)
- records-1k/load/data (30D): conditionRuns 4085 → 2030 (work), expressionRuns 6860 → 6746 (work)
- records-1k/load/model (7D): expressionRuns 120 → 116 (work)
- records-1k/load/model (30D): expressionRuns 120 → 116 (work)
- records-1k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 2050 → 2010 (work), rowsCreated 20 → 0 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work)
- records-1k/records/sort-1@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 2050 → 2010 (work), rowsCreated 20 → 0 (work)
- records-1k/records/sort-1@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work)
- records-plain/records/sort-1@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-1@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work)
- records-walk/answer/panels (7D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- records-walk/answer/panels (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- records-walk/answer/rows (7D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- records-walk/answer/rows (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- slotForm/answer/cell (7D): conditionRuns 6860 → 1067 (work), expressionRuns 18052 → 2525 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/cell (30D): conditionRuns 6860 → 1067 (work), expressionRuns 18052 → 2525 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/count-off (7D): conditionRuns 10298 → 3807 (work), expressionRuns 16430 → 4034 (work), conditionsPasses 17 → 6 (work), surveyWrites 63 → 73 (work)
- slotForm/answer/count-off (30D): conditionRuns 10298 → 3807 (work), expressionRuns 16430 → 4034 (work), conditionsPasses 17 → 6 (work), surveyWrites 63 → 73 (work)
- slotForm/answer/count-on (7D): conditionRuns 5950 → 3788 (work), expressionRuns 6892 → 3975 (work), conditionsPasses 7 → 5 (work), surveyWrites 55 → 71 (work)
- slotForm/answer/count-on (30D): conditionRuns 5950 → 3788 (work), expressionRuns 6892 → 3975 (work), conditionsPasses 7 → 5 (work), surveyWrites 55 → 71 (work)
- slotForm/answer/count-up (7D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2810 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2810 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/row-cell (7D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3833 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
- slotForm/answer/row-cell (30D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3833 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
- slotForm/answer/screen (7D): conditionRuns 162 → 100 (work), expressionRuns 323 → 254 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 254 (work)
- slotForm/answer/shared-name (7D): conditionRuns 9299 → 1105 (work), expressionRuns 25178 → 2757 (work), conditionsPasses 29 → 7 (work), surveyWrites 22 → 7 (work)
- slotForm/answer/shared-name (30D): conditionRuns 9299 → 1105 (work), expressionRuns 25178 → 2757 (work), conditionsPasses 29 → 7 (work), surveyWrites 22 → 7 (work)
- slotForm/answer/slot-question (7D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1964 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1964 (work)
- slotForm/load/data-again (7D): conditionRuns 25525 → 1977 (work), expressionRuns 65152 → 2224 (work), conditionsPasses 67 → 3 (work), surveyWrites 214 → 167 (work)
- slotForm/load/data-again (30D): conditionRuns 25525 → 1977 (work), expressionRuns 65152 → 2224 (work), conditionsPasses 67 → 3 (work), surveyWrites 214 → 167 (work)
- slotForm/load/merge (7D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 1136 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 1136 (work)
- slotForm/load/model (7D): expressionRuns 3779 → 3740 (work), surveyWrites 120 → 60 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3740 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
