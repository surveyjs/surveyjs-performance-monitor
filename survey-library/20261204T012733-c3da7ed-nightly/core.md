# survey-library · core · 04.12.2026 01:27 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47243594995

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 28 | −1% | 🟢 **−48%** | 🟢 **−49%** |
| calculations/answer/next3 | 96 | −4% | 🟢 **−54%** | 🟢 **−59%** |
| calculations/load/model | 384 | 0% | 🟢 **−23%** | 🟢 **−19%** |
| complexLogic/answer/first | 195 | −1% | 🟢 **−33%** | 🟢 **−27%** |
| complexLogic/answer/next3 | 454 | 0% | 🟢 **−16%** | 🟢 **−16%** |
| complexLogic/load/design | 2093 | −1% | +1% | +3% |
| complexLogic/load/model | 2045 | 0% | −5% | 0% |
| complexLogic/output/data ᶜ | 0.57 | 0% | 0% | +2% |
| complexLogic/output/dispose | 64 | −1% | +7% | +13% |
| complexLogic/output/toJSON | 72.4 | −1% | −2% | +1% |
| expressions/answer/first | 894 | −1% | 🟢 **−9%** | −1% |
| expressions/answer/next3 | 1615 | −2% | +1% | −6% |
| expressions/load/model | 7345 | 0% | +1% | −4% |
| large/load/design | 780 | 0% | +1% | +7% |
| large/load/model | 1088 | 0% | +1% | 🟢 **−11%** |
| large/output/data ᶜ | 0.07 | 0% | 0% | −12% |
| large/output/dispose | 53.6 | −6% | +3% | +2% |
| large/output/toJSON | 98.4 | −2% | 0% | 🟢 **−11%** |
| manyPages/load/model | 751 | +1% | +3% | −3% |
| manyPages/pages/last ᶜ | 13.8 | 0% | 0% | +1% |
| manyPages/pages/locale | 25.8 | 0% | −1% | −6% |
| manyPages/pages/next10 | 78.6 | −1% | +1% | +2% |
| manyPages/pages/prev | 27.7 | +2% | 0% | −1% |
| manyPages/pages/preview | 953 | −2% | 0% | +4% |
| manyPages/pages/validate | 96 | 0% | −1% | +4% |
| records-10k/load/data | 1092 | 🟢 **−13%** | 🟢 **−15%** | 🟢 **−47%** |
| records-10k/load/model | 63.4 | −1% | +4% | 🟢 **−32%** |
| records-10k/output/data ᶜ | 0.08 | 0% | 0% | +13% |
| records-10k/output/dispose ᶜ | 9.61 | +1% | +2% | +2% |
| records-10k/output/toJSON | 34.4 | +2% | 0% | 0% |
| records-10k/records/add-row@orders | 421 | +1% | −7% | −4% |
| records-10k/records/edit-cell@orders | 510 | 0% | −5% | −4% |
| records-10k/records/filter-change@orders | 380 | −1% | −3% | 🟢 **−12%** |
| records-10k/records/filter-clear@orders | 639 | −1% | −1% | 🟢 **−13%** |
| records-10k/records/filter-set@orders | 683 | −1% | 0% | 🟢 **−11%** |
| records-10k/records/first-visit@orders | 413 | 0% | +1% | 🟢 **−9%** |
| records-10k/records/last@orders | 244 | −4% | −3% | 🟢 **−55%** |
| records-10k/records/next@orders | 204 | −5% | −4% | 🟢 **−54%** |
| records-10k/records/prev@orders | 193 | −5% | −1% | 🟢 **−58%** |
| records-10k/records/remove-row@orders | 944 | −2% | −5% | 🟢 **−49%** |
| records-10k/records/sort-1@orders | 254 | 0% | −3% | 🟢 **−53%** |
| records-10k/records/sort-3@orders | 288 | −1% | −3% | 🟢 **−50%** |
| records-10k/records/sort-reverse@orders | 256 | −3% | −3% | 🟢 **−53%** |
| records-1k/load/data | 162 | −10% | 🟢 **−11%** | 🟢 **−20%** |
| records-1k/load/model | 79.9 | +1% | +2% | 🟢 **−36%** |
| records-1k/records/filter-set@orders | 298 | 0% | +1% | 🟢 **−21%** |
| records-1k/records/next@orders | 71 | +4% | 0% | 🟢 **−77%** |
| records-1k/records/next@ordersPanel | 38.1 | 0% | +1% | 🟢 **−70%** |
| records-1k/records/sort-1@orders | 55.1 | −2% | +2% | 🟢 **−80%** |
| records-1k/records/sort-1@ordersPanel | 23 | +2% | −2% | 🟢 **−66%** |
| records-plain/records/next@panelsPaged | 35.3 | +3% | +4% | 🟢 **−61%** |
| records-plain/records/sort-1@orders30 | 53.3 | −1% | −5% | 🟢 **−86%** |
| records-plain/records/sort-1@ordersPaged | 28.8 | −2% | −3% | 🟢 **−76%** |
| records-plain/records/sort-1@panels30 | 35.9 | −2% | +1% | 🟢 **−65%** |
| records-plain/records/sort-1@panelsPaged | 28.3 | +1% | +3% | 🟢 **−50%** |
| records-walk/answer/panels | 18.8 | −6% | 🟢 **−67%** | 🟢 **−66%** |
| records-walk/answer/rows | 17.4 | −2% | 🟢 **−74%** | 🟢 **−73%** |
| slotForm/answer/cell | 987 | 0% | 🟢 **−83%** | 🟢 **−83%** |
| slotForm/answer/count-off | 1324 | −1% | 🟢 **−76%** | n/a¹ |
| slotForm/answer/count-on | 809 | −2% | 🟢 **−52%** | 🟢 **−56%** |
| slotForm/answer/count-up | 1120 | −1% | 🟢 **−81%** | 🟢 **−81%** |
| slotForm/answer/row-cell | 832 | 0% | 🟢 **−82%** | 🟢 **−82%** |
| slotForm/answer/screen | 160 | +2% | 🟢 **−35%** | 🟢 **−34%** |
| slotForm/answer/shared-name | 957 | −1% | 🟢 **−86%** | 🟢 **−86%** |
| slotForm/answer/slot-question | 592 | −1% | 🟢 **−35%** | 🟢 **−35%** |
| slotForm/answer/type | 457 | −2% | 🟢 **−17%** | 🟢 **−20%** |
| slotForm/load/data | 1994 | 0% | n/a² | n/a² |
| slotForm/load/data-again | 1036 | 0% | 🟢 **−93%** | 🟢 **−94%** |
| slotForm/load/merge | 356 | −2% | 🟢 **−40%** | 🟢 **−41%** |
| slotForm/load/model | 3831 | −1% | −6% | −6% |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/data | −13% | −16%..−11% | −12% | −14% | −14% | −11% | −14% | 🟢 |
| records-1k/load/data | −10% | −24%..+4% | −11% | −22% | −8% | −6% | −6% | 🔴 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −48% | −50%..−44% | −47% | −46% | −46% | −49% | −48% | 🟢 |
| calculations/answer/next3 | −54% | −58%..−49% | −56% | −52% | −54% | −51% | −54% | 🟢 |
| calculations/load/model | −23% | −25%..−20% | −23% | −24% | −22% | −21% | −24% | 🟢 |
| complexLogic/answer/first | −33% | −35%..−31% | −34% | −34% | −33% | −32% | −32% | 🟢 |
| complexLogic/answer/next3 | −16% | −17%..−15% | −17% | −16% | −15% | −16% | −16% | 🟢 |
| expressions/answer/first | −9% | −15%..−5% | −12% | −9% | −13% | −6% | −10% | 🟢 |
| records-10k/load/data | −15% | −16%..−14% | −15% | −15% | −15% | −14% | −15% | 🟢 |
| records-1k/load/data | −11% | −14%..−8% | −9% | −10% | −12% | −13% | −11% | 🟢 |
| records-walk/answer/panels | −67% | −68%..−65% | −67% | −66% | −67% | −66% | −67% | 🟢 |
| records-walk/answer/rows | −74% | −77%..−72% | −76% | −75% | −76% | −74% | −72% | 🟢 |
| slotForm/answer/cell | −83% | −83%..−82% | −82% | −83% | −83% | −83% | −83% | 🟢 |
| slotForm/answer/count-off | −76% | −76%..−75% | −76% | −76% | −76% | −76% | −76% | 🟢 |
| slotForm/answer/count-on | −52% | −55%..−48% | −54% | −53% | −52% | −51% | −50% | 🟢 |
| slotForm/answer/count-up | −81% | −82%..−80% | −81% | −81% | −81% | −80% | −81% | 🟢 |
| slotForm/answer/row-cell | −82% | −82%..−81% | −82% | −81% | −82% | −82% | −81% | 🟢 |
| slotForm/answer/screen | −35% | −40%..−29% | −31% | −33% | −35% | −37% | −37% | 🟢 |
| slotForm/answer/shared-name | −86% | −86%..−85% | −86% | −86% | −86% | −86% | −86% | 🟢 |
| slotForm/answer/slot-question | −35% | −36%..−33% | −35% | −34% | −35% | −36% | −35% | 🟢 |
| slotForm/answer/type | −17% | −21%..−12% | −17% | −13% | −18% | −19% | −17% | 🟢 |
| slotForm/load/data-again | −93% | −94%..−93% | −94% | −93% | −93% | −93% | −93% | 🟢 |
| slotForm/load/merge | −40% | −43%..−38% | −42% | −40% | −39% | −40% | −40% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −49% | −55%..−41% | −52% | −48% | −52% | −47% | −44% | 🟢 |
| calculations/answer/next3 | −59% | −60%..−57% | −58% | −58% | −59% | −59% | −59% | 🟢 |
| calculations/load/model | −19% | −20%..−18% | −19% | −19% | −19% | −18% | −19% | 🟢 |
| complexLogic/answer/first | −27% | −29%..−26% | −28% | −28% | −27% | −28% | −26% | 🟢 |
| complexLogic/answer/next3 | −16% | −20%..−10% | −13% | −16% | −19% | −15% | −14% | 🟢 |
| complexLogic/output/dispose | +13% | −4%..+37% | +32% | +16% | +11% | +12% | +5% | 🔴 |
| large/load/model | −11% | −13%..−9% | −10% | −12% | −11% | −11% | −11% | 🟢 |
| large/output/toJSON | −11% | −17%..−4% | −11% | −7% | −15% | −12% | −10% | 🟢 |
| records-10k/load/data | −47% | −48%..−46% | −47% | −48% | −48% | −47% | −48% | 🟢 |
| records-10k/load/model | −32% | −36%..−31% | −34% | −32% | −34% | −33% | −34% | 🟢 |
| records-10k/records/filter-change@orders | −12% | −16%..−4% | −10% | −10% | −16% | −10% | −8% | 🟢 |
| records-10k/records/filter-clear@orders | −13% | −16%..−9% | −13% | −13% | −15% | −12% | −11% | 🟢 |
| records-10k/records/filter-set@orders | −11% | −12%..−7% | −9% | −9% | −9% | −12% | −10% | 🟢 |
| records-10k/records/first-visit@orders | −9% | −11%..−7% | −9% | −9% | −11% | −9% | −8% | 🟢 |
| records-10k/records/last@orders | −55% | −56%..−54% | −55% | −55% | −56% | −54% | −55% | 🟢 |
| records-10k/records/next@orders | −54% | −55%..−53% | −54% | −54% | −53% | −53% | −54% | 🟢 |
| records-10k/records/prev@orders | −58% | −66%..−47% | −58% | −59% | −53% | −53% | −63% | 🟢 |
| records-10k/records/remove-row@orders | −49% | −51%..−47% | −49% | −50% | −48% | −48% | −49% | 🟢 |
| records-10k/records/sort-1@orders | −53% | −55%..−52% | −54% | −54% | −53% | −54% | −53% | 🟢 |
| records-10k/records/sort-3@orders | −50% | −52%..−48% | −51% | −50% | −51% | −50% | −49% | 🟢 |
| records-10k/records/sort-reverse@orders | −53% | −54%..−52% | −53% | −53% | −52% | −53% | −53% | 🟢 |
| records-1k/load/data | −20% | −22%..−17% | −21% | −20% | −18% | −20% | −20% | 🟢 |
| records-1k/load/model | −36% | −38%..−32% | −37% | −34% | −34% | −35% | −35% | 🟢 |
| records-1k/records/filter-set@orders | −21% | −23%..−20% | −23% | −22% | −21% | −22% | −22% | 🟢 |
| records-1k/records/next@orders | −77% | −78%..−75% | −77% | −77% | −78% | −76% | −76% | 🟢 |
| records-1k/records/next@ordersPanel | −70% | −71%..−69% | −71% | −70% | −70% | −71% | −70% | 🟢 |
| records-1k/records/sort-1@orders | −80% | −81%..−79% | −80% | −79% | −80% | −81% | −81% | 🟢 |
| records-1k/records/sort-1@ordersPanel | −66% | −70%..−62% | −63% | −67% | −65% | −65% | −68% | 🟢 |
| records-plain/records/next@panelsPaged | −61% | −62%..−60% | −60% | −61% | −61% | −61% | −60% | 🟢 |
| records-plain/records/sort-1@orders30 | −86% | −86%..−86% | −86% | −86% | −86% | −86% | −86% | 🟢 |
| records-plain/records/sort-1@ordersPaged | −76% | −77%..−75% | −76% | −77% | −76% | −76% | −76% | 🟢 |
| records-plain/records/sort-1@panels30 | −65% | −68%..−63% | −67% | −64% | −65% | −65% | −65% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −50% | −51%..−48% | −50% | −48% | −51% | −50% | −49% | 🟢 |
| records-walk/answer/panels | −66% | −67%..−66% | −66% | −66% | −67% | −66% | −67% | 🟢 |
| records-walk/answer/rows | −73% | −76%..−69% | −72% | −74% | −73% | −70% | −75% | 🟢 |
| slotForm/answer/cell | −83% | −84%..−83% | −83% | −83% | −83% | −84% | −83% | 🟢 |
| slotForm/answer/count-on | −56% | −57%..−55% | −57% | −56% | −56% | −56% | −55% | 🟢 |
| slotForm/answer/count-up | −81% | −82%..−81% | −81% | −81% | −81% | −82% | −81% | 🟢 |
| slotForm/answer/row-cell | −82% | −82%..−81% | −82% | −82% | −82% | −81% | −82% | 🟢 |
| slotForm/answer/screen | −34% | −38%..−29% | −35% | −31% | −36% | −33% | −32% | 🟢 |
| slotForm/answer/shared-name | −86% | −87%..−86% | −86% | −86% | −86% | −87% | −86% | 🟢 |
| slotForm/answer/slot-question | −35% | −40%..−32% | −34% | −39% | −34% | −36% | −37% | 🟢 |
| slotForm/answer/type | −20% | −25%..−14% | −23% | −21% | −16% | −18% | −20% | 🟢 |
| slotForm/load/data-again | −94% | −94%..−93% | −94% | −94% | −94% | −93% | −93% | 🟢 |
| slotForm/load/merge | −41% | −44%..−38% | −40% | −43% | −41% | −40% | −39% | 🟢 |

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
- records-10k/load/data (1D): expressionRuns 60746 → 40756 (work)
- records-10k/load/data (7D): conditionRuns 40040 → 20030 (work), expressionRuns 60770 → 40756 (work)
- records-10k/load/data (30D): conditionRuns 40085 → 20030 (work), expressionRuns 60860 → 40756 (work)
- records-10k/load/model (7D): expressionRuns 120 → 116 (work)
- records-10k/load/model (30D): expressionRuns 120 → 116 (work)
- records-10k/records/add-row@orders (1D): expressionRuns 20529 → 20129 (work)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work)
- records-10k/records/edit-cell@orders (1D): expressionRuns 20784 → 20184 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/prev@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/remove-row@orders (1D): expressionRuns 40592 → 40192 (work)
- records-10k/records/remove-row@orders (7D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40192 (work)
- records-10k/records/remove-row@orders (30D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40192 (work)
- records-10k/records/sort-1@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-3@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-reverse@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/data (1D): expressionRuns 6746 → 4756 (work)
- records-1k/load/data (7D): conditionRuns 4040 → 2030 (work), expressionRuns 6770 → 4756 (work)
- records-1k/load/data (30D): conditionRuns 4085 → 2030 (work), expressionRuns 6860 → 4756 (work)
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
