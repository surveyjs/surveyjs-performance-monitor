# survey-library · core · 02.12.2026 01:18 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46786070855

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 22.7 | +3% | 🟢 **−53%** | 🟢 **−61%** |
| calculations/answer/next3 | 56.8 | +4% | 🟢 **−56%** | 🟢 **−67%** |
| calculations/load/model | 453 | −1% | 🟢 **−21%** | 🟢 **−18%** |
| complexLogic/answer/first | 294 | 🟢 **−29%** | 🟢 **−30%** | 🟢 **−26%** |
| complexLogic/answer/next3 | 460 | 🟢 **−14%** | 🟢 **−21%** | 🟢 **−17%** |
| complexLogic/load/design | 2009 | −1% | 0% | +3% |
| complexLogic/load/model | 2179 | −3% | −3% | +3% |
| complexLogic/output/data ᶜ | 0.48 | +2% | +4% | +4% |
| complexLogic/output/dispose | 50.6 | +5% | +5% | +18% |
| complexLogic/output/toJSON | 71.6 | −2% | −4% | 0% |
| expressions/answer/first | 1054 | −7% | 🟢 **−18%** | −4% |
| expressions/answer/next3 | 1390 | −5% | 🟢 **−15%** | −7% |
| expressions/load/model | 7548 | +2% | −4% | −2% |
| large/load/design | 580 | +1% | +2% | 🔴 **+10%** |
| large/load/model | 694 | +1% | −2% | 🟢 **−11%** |
| large/output/data ᶜ | 0.07 | 0% | 0% | 0% |
| large/output/dispose | 48 | +3% | −1% | +8% |
| large/output/toJSON | 147 | −1% | −3% | −8% |
| manyPages/load/model | 685 | +2% | 0% | −1% |
| manyPages/pages/last ᶜ | 8.49 | −28% | +9% | −1% |
| manyPages/pages/locale | 25.5 | −1% | −8% | +6% |
| manyPages/pages/next10 | 78.4 | 0% | −2% | +1% |
| manyPages/pages/prev | 38.3 | −1% | 0% | +1% |
| manyPages/pages/preview | 1232 | −2% | −3% | +3% |
| manyPages/pages/validate | 79.5 | −2% | +4% | +6% |
| records-10k/load/data | 680 | −3% | −1% | 🟢 **−38%** |
| records-10k/load/model | 80.3 | +2% | −3% | 🟢 **−35%** |
| records-10k/output/data ᶜ | 0.12 | −8% | +8% | −8% |
| records-10k/output/dispose ᶜ | 10.1 | +1% | −6% | +22% |
| records-10k/output/toJSON | 22 | +4% | 0% | 0% |
| records-10k/records/add-row@orders | 470 | −9% | −7% | −5% |
| records-10k/records/edit-cell@orders | 571 | −6% | −5% | −3% |
| records-10k/records/filter-change@orders | 502 | 0% | +2% | −9% |
| records-10k/records/filter-clear@orders | 391 | 0% | 0% | 🟢 **−11%** |
| records-10k/records/filter-set@orders | 394 | +1% | 0% | 🟢 **−10%** |
| records-10k/records/first-visit@orders | 414 | 0% | +1% | −8% |
| records-10k/records/last@orders | 325 | +1% | +2% | 🟢 **−52%** |
| records-10k/records/next@orders | 371 | 0% | +3% | 🟢 **−51%** |
| records-10k/records/prev@orders | 216 | +1% | +9% | 🟢 **−55%** |
| records-10k/records/remove-row@orders | 574 | −3% | −3% | 🟢 **−42%** |
| records-10k/records/sort-1@orders | 183 | 0% | +4% | 🟢 **−57%** |
| records-10k/records/sort-3@orders | 294 | 0% | +3% | 🟢 **−48%** |
| records-10k/records/sort-reverse@orders | 302 | +1% | +3% | 🟢 **−52%** |
| records-1k/load/data | 308 | −5% | −3% | 🟢 **−12%** |
| records-1k/load/model | 59.3 | +1% | −4% | 🟢 **−34%** |
| records-1k/records/filter-set@orders | 250 | 0% | −2% | 🟢 **−19%** |
| records-1k/records/next@orders | 73.9 | +1% | 0% | 🟢 **−78%** |
| records-1k/records/next@ordersPanel | 35.8 | +1% | +1% | 🟢 **−74%** |
| records-1k/records/sort-1@orders | 58.6 | −3% | 0% | 🟢 **−81%** |
| records-1k/records/sort-1@ordersPanel | 24.1 | −1% | +1% | 🟢 **−65%** |
| records-plain/records/next@panelsPaged | 31.6 | +2% | +1% | 🟢 **−64%** |
| records-plain/records/sort-1@orders30 | 34.9 | −3% | −1% | 🟢 **−87%** |
| records-plain/records/sort-1@ordersPaged | 23.1 | −3% | −1% | 🟢 **−79%** |
| records-plain/records/sort-1@panels30 | 37 | 0% | −3% | 🟢 **−65%** |
| records-plain/records/sort-1@panelsPaged | 20.4 | −1% | −1% | 🟢 **−54%** |
| records-walk/answer/panels | 12.1 | +8% | 🟢 **−73%** | 🟢 **−71%** |
| records-walk/answer/rows | 30.8 | +1% | 🟢 **−75%** | 🟢 **−72%** |
| slotForm/answer/cell | 674 | 🟢 **−40%** | 🟢 **−85%** | 🟢 **−85%** |
| slotForm/answer/count-off | 1407 | 🟢 **−38%** | n/a¹ | n/a¹ |
| slotForm/answer/count-on | 838 | 🟢 **−29%** | 🟢 **−51%** | 🟢 **−56%** |
| slotForm/answer/count-up | 794 | 🟢 **−32%** | 🟢 **−83%** | 🟢 **−83%** |
| slotForm/answer/row-cell | 850 | 🟢 **−30%** | 🟢 **−82%** | 🟢 **−82%** |
| slotForm/answer/screen | 242 | 🟢 **−37%** | 🟢 **−40%** | 🟢 **−36%** |
| slotForm/answer/shared-name | 776 | 🟢 **−37%** | 🟢 **−88%** | 🟢 **−88%** |
| slotForm/answer/slot-question | 473 | 🟢 **−37%** | 🟢 **−39%** | 🟢 **−39%** |
| slotForm/answer/type | 454 | −3% | 🟢 **−22%** | 🟢 **−19%** |
| slotForm/load/data | 1648 | 🟢 **−15%** | n/a² | n/a² |
| slotForm/load/data-again | 1155 | 🟢 **−19%** | 🟢 **−93%** | 🟢 **−93%** |
| slotForm/load/merge | 586 | 🟢 **−39%** | 🟢 **−43%** | 🟢 **−41%** |
| slotForm/load/model | 3663 | −2% | −8% | −5% |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −29% | −32%..−27% | −28% | −30% | −29% | −29% | −31% | 🟢 |
| complexLogic/answer/next3 | −14% | −18%..−9% | −11% | −17% | −13% | −15% | −14% | 🟢 |
| slotForm/answer/cell | −40% | −43%..−36% | −42% | −39% | −40% | −38% | −39% | 🟢 |
| slotForm/answer/count-off | −38% | −39%..−36% | −37% | −37% | −38% | −38% | −39% | 🟢 |
| slotForm/answer/count-on | −29% | −32%..−27% | −28% | −30% | −31% | −29% | −29% | 🟢 |
| slotForm/answer/count-up | −32% | −35%..−29% | −32% | −33% | −33% | −34% | −30% | 🟢 |
| slotForm/answer/row-cell | −30% | −33%..−28% | −32% | −31% | −31% | −29% | −31% | 🟢 |
| slotForm/answer/screen | −37% | −44%..−31% | −36% | −40% | −42% | −35% | −35% | 🟢 |
| slotForm/answer/shared-name | −37% | −39%..−35% | −36% | −38% | −38% | −36% | −38% | 🟢 |
| slotForm/answer/slot-question | −37% | −39%..−35% | −38% | −36% | −38% | −37% | −38% | 🟢 |
| slotForm/load/data | −15% | −20%..−11% | −15% | −13% | −16% | −15% | −19% | 🟢 |
| slotForm/load/data-again | −19% | −20%..−18% | −20% | −19% | −18% | −19% | −19% | 🟢 |
| slotForm/load/merge | −39% | −42%..−37% | −41% | −39% | −37% | −40% | −41% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −53% | −56%..−51% | −54% | −54% | −52% | −54% | −52% | 🟢 |
| calculations/answer/next3 | −56% | −60%..−51% | −58% | −54% | −54% | −55% | −57% | 🟢 |
| calculations/load/model | −21% | −25%..−18% | −24% | −20% | −22% | −20% | −21% | 🟢 |
| complexLogic/answer/first | −30% | −34%..−26% | −33% | −29% | −31% | −28% | −30% | 🟢 |
| complexLogic/answer/next3 | −21% | −25%..−17% | −22% | −22% | −22% | −18% | −19% | 🟢 |
| expressions/answer/first | −18% | −19%..−17% | −17% | −18% | −18% | −18% | −18% | 🟢 |
| expressions/answer/next3 | −15% | −23%..−9% | −20% | −15% | −11% | −18% | −16% | 🟢 |
| records-walk/answer/panels | −73% | −74%..−71% | −73% | −72% | −73% | −72% | −73% | 🟢 |
| records-walk/answer/rows | −75% | −76%..−75% | −75% | −75% | −76% | −76% | −76% | 🟢 |
| slotForm/answer/cell | −85% | −85%..−84% | −85% | −85% | −85% | −85% | −85% | 🟢 |
| slotForm/answer/count-on | −51% | −53%..−50% | −50% | −51% | −52% | −52% | −51% | 🟢 |
| slotForm/answer/count-up | −83% | −84%..−83% | −83% | −83% | −83% | −83% | −83% | 🟢 |
| slotForm/answer/row-cell | −82% | −82%..−81% | −82% | −82% | −82% | −81% | −82% | 🟢 |
| slotForm/answer/screen | −40% | −44%..−35% | −38% | −40% | −42% | −40% | −36% | 🟢 |
| slotForm/answer/shared-name | −88% | −88%..−87% | −88% | −87% | −88% | −87% | −88% | 🟢 |
| slotForm/answer/slot-question | −39% | −41%..−37% | −38% | −40% | −39% | −40% | −38% | 🟢 |
| slotForm/answer/type | −22% | −31%..−13% | −27% | −20% | −27% | −16% | −23% | 🟢 |
| slotForm/load/data-again | −93% | −94%..−93% | −93% | −94% | −93% | −93% | −93% | 🟢 |
| slotForm/load/merge | −43% | −45%..−41% | −41% | −43% | −44% | −43% | −43% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −61% | −63%..−58% | −62% | −62% | −60% | −60% | −60% | 🟢 |
| calculations/answer/next3 | −67% | −68%..−66% | −67% | −66% | −67% | −67% | −67% | 🟢 |
| calculations/load/model | −18% | −19%..−16% | −19% | −18% | −17% | −17% | −17% | 🟢 |
| complexLogic/answer/first | −26% | −35%..−14% | −19% | −28% | −32% | −21% | −27% | 🟢 |
| complexLogic/answer/next3 | −17% | −21%..−12% | −18% | −17% | −15% | −14% | −19% | 🟢 |
| complexLogic/output/dispose | +18% | +2%..+29% | +19% | +22% | +12% | +5% | +15% | 🔴 |
| large/load/design | +10% | +5%..+22% | +7% | +16% | +15% | +11% | +17% | 🟢 |
| large/load/model | −11% | −12%..−9% | −10% | −11% | −12% | −10% | −10% | 🟢 |
| records-10k/load/data | −38% | −39%..−38% | −38% | −38% | −38% | −38% | −38% | 🟢 |
| records-10k/load/model | −35% | −38%..−31% | −33% | −34% | −38% | −35% | −34% | 🟢 |
| records-10k/records/filter-clear@orders | −11% | −13%..−10% | −11% | −13% | −12% | −11% | −11% | 🟢 |
| records-10k/records/filter-set@orders | −10% | −12%..−7% | −10% | −8% | −9% | −11% | −9% | 🟢 |
| records-10k/records/last@orders | −52% | −54%..−51% | −51% | −52% | −53% | −52% | −53% | 🟢 |
| records-10k/records/next@orders | −51% | −51%..−49% | −50% | −50% | −51% | −50% | −50% | 🟢 |
| records-10k/records/prev@orders | −55% | −57%..−54% | −54% | −56% | −54% | −56% | −56% | 🟢 |
| records-10k/records/remove-row@orders | −42% | −43%..−41% | −42% | −42% | −42% | −43% | −41% | 🟢 |
| records-10k/records/sort-1@orders | −57% | −58%..−56% | −58% | −57% | −57% | −57% | −57% | 🟢 |
| records-10k/records/sort-3@orders | −48% | −49%..−47% | −49% | −49% | −48% | −48% | −48% | 🟢 |
| records-10k/records/sort-reverse@orders | −52% | −54%..−51% | −53% | −51% | −53% | −52% | −53% | 🟢 |
| records-1k/load/data | −12% | −15%..−8% | −10% | −9% | −12% | −14% | −13% | 🟢 |
| records-1k/load/model | −34% | −37%..−30% | −31% | −33% | −36% | −33% | −35% | 🟢 |
| records-1k/records/filter-set@orders | −19% | −21%..−18% | −18% | −19% | −20% | −19% | −20% | 🟢 |
| records-1k/records/next@orders | −78% | −79%..−78% | −78% | −78% | −78% | −78% | −79% | 🟢 |
| records-1k/records/next@ordersPanel | −74% | −75%..−73% | −73% | −74% | −74% | −73% | −74% | 🟢 |
| records-1k/records/sort-1@orders | −81% | −81%..−80% | −81% | −80% | −81% | −81% | −81% | 🟢 |
| records-1k/records/sort-1@ordersPanel | −65% | −66%..−64% | −65% | −64% | −65% | −64% | −65% | 🟢 |
| records-plain/records/next@panelsPaged | −64% | −65%..−62% | −63% | −64% | −63% | −64% | −63% | 🟢 |
| records-plain/records/sort-1@orders30 | −87% | −87%..−87% | −87% | −87% | −87% | −87% | −87% | 🟢 |
| records-plain/records/sort-1@ordersPaged | −79% | −79%..−78% | −79% | −79% | −79% | −78% | −78% | 🟢 |
| records-plain/records/sort-1@panels30 | −65% | −67%..−63% | −66% | −66% | −65% | −63% | −64% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −54% | −56%..−51% | −52% | −55% | −55% | −53% | −55% | 🟢 |
| records-walk/answer/panels | −71% | −74%..−68% | −71% | −73% | −70% | −71% | −70% | 🟢 |
| records-walk/answer/rows | −72% | −73%..−71% | −73% | −72% | −72% | −73% | −72% | 🟢 |
| slotForm/answer/cell | −85% | −86%..−84% | −85% | −85% | −84% | −85% | −84% | 🟢 |
| slotForm/answer/count-on | −56% | −58%..−54% | −56% | −56% | −55% | −55% | −58% | 🟢 |
| slotForm/answer/count-up | −83% | −83%..−82% | −83% | −82% | −83% | −83% | −83% | 🟢 |
| slotForm/answer/row-cell | −82% | −82%..−81% | −81% | −82% | −82% | −82% | −82% | 🟢 |
| slotForm/answer/screen | −36% | −40%..−30% | −36% | −35% | −38% | −32% | −34% | 🟢 |
| slotForm/answer/shared-name | −88% | −88%..−87% | −87% | −88% | −88% | −88% | −87% | 🟢 |
| slotForm/answer/slot-question | −39% | −40%..−37% | −39% | −38% | −39% | −39% | −38% | 🟢 |
| slotForm/answer/type | −19% | −29%..−8% | −24% | −23% | −22% | −14% | −13% | 🟢 |
| slotForm/load/data-again | −93% | −93%..−93% | −93% | −93% | −93% | −93% | −93% | 🟢 |
| slotForm/load/merge | −41% | −45%..−38% | −43% | −40% | −41% | −41% | −43% | 🟢 |

## Counters (information)
- calculations/answer/first (1D): expressionRuns 184 → 182 (work)
- calculations/answer/first (7D): expressionRuns 184 → 182 (work)
- calculations/answer/first (30D): expressionRuns 184 → 182 (work)
- calculations/answer/next3 (1D): expressionRuns 526 → 522 (work)
- calculations/answer/next3 (7D): expressionRuns 526 → 522 (work)
- calculations/answer/next3 (30D): expressionRuns 526 → 522 (work)
- calculations/load/model (1D): expressionRuns 2401 → 2208 (work)
- calculations/load/model (7D): expressionRuns 2401 → 2208 (work)
- calculations/load/model (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (1D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work)
- complexLogic/answer/first (7D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work)
- complexLogic/answer/next3 (1D): conditionRuns 546 → 319 (work), expressionRuns 487 → 268 (work)
- complexLogic/answer/next3 (7D): conditionRuns 546 → 319 (work), expressionRuns 487 → 268 (work)
- complexLogic/answer/next3 (30D): conditionRuns 546 → 319 (work), expressionRuns 487 → 268 (work)
- complexLogic/load/model (1D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/model (7D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- complexLogic/load/model (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/model (1D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/model (7D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- expressions/load/model (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- records-10k/load/data (1D): conditionRuns 40040 → 20030 (work), expressionRuns 60770 → 60746 (work)
- records-10k/load/data (7D): conditionRuns 40040 → 20030 (work), expressionRuns 60770 → 60746 (work)
- records-10k/load/data (30D): conditionRuns 40085 → 20030 (work), expressionRuns 60860 → 60746 (work)
- records-10k/load/model (1D): expressionRuns 120 → 116 (work)
- records-10k/load/model (7D): expressionRuns 120 → 116 (work)
- records-10k/load/model (30D): expressionRuns 120 → 116 (work)
- records-10k/records/add-row@orders (1D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20529 (work)
- records-10k/records/edit-cell@orders (1D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20784 (work)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/prev@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/remove-row@orders (1D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40592 (work)
- records-10k/records/remove-row@orders (7D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40592 (work)
- records-10k/records/remove-row@orders (30D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40592 (work)
- records-10k/records/sort-1@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-3@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-reverse@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/data (1D): conditionRuns 4040 → 2030 (work), expressionRuns 6770 → 6746 (work)
- records-1k/load/data (7D): conditionRuns 4040 → 2030 (work), expressionRuns 6770 → 6746 (work)
- records-1k/load/data (30D): conditionRuns 4085 → 2030 (work), expressionRuns 6860 → 6746 (work)
- records-1k/load/model (1D): expressionRuns 120 → 116 (work)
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
- slotForm/answer/cell (1D): conditionRuns 1715 → 1067 (work), expressionRuns 3811 → 2525 (work)
- slotForm/answer/cell (7D): conditionRuns 6860 → 1067 (work), expressionRuns 18052 → 2525 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/cell (30D): conditionRuns 6860 → 1067 (work), expressionRuns 18052 → 2525 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/count-off (1D): conditionRuns 8235 → 3807 (work), expressionRuns 6005 → 4034 (work)
- slotForm/answer/count-on (1D): conditionRuns 6632 → 3788 (work), expressionRuns 4999 → 3975 (work)
- slotForm/answer/count-on (7D): conditionRuns 5950 → 3788 (work), expressionRuns 6892 → 3975 (work), conditionsPasses 7 → 5 (work), surveyWrites 55 → 71 (work)
- slotForm/answer/count-on (30D): conditionRuns 5950 → 3788 (work), expressionRuns 6892 → 3975 (work), conditionsPasses 7 → 5 (work), surveyWrites 55 → 71 (work)
- slotForm/answer/count-up (1D): conditionRuns 1530 → 1080 (work), expressionRuns 3837 → 2810 (work)
- slotForm/answer/count-up (7D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2810 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2810 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/row-cell (1D): conditionRuns 1715 → 1391 (work), expressionRuns 4869 → 3833 (work)
- slotForm/answer/row-cell (7D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3833 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
- slotForm/answer/row-cell (30D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3833 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
- slotForm/answer/screen (1D): conditionRuns 162 → 100 (work), expressionRuns 323 → 254 (work)
- slotForm/answer/screen (7D): conditionRuns 162 → 100 (work), expressionRuns 323 → 254 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 254 (work)
- slotForm/answer/shared-name (1D): conditionRuns 1753 → 1105 (work), expressionRuns 4047 → 2757 (work)
- slotForm/answer/shared-name (7D): conditionRuns 9299 → 1105 (work), expressionRuns 25178 → 2757 (work), conditionsPasses 29 → 7 (work), surveyWrites 22 → 7 (work)
- slotForm/answer/shared-name (30D): conditionRuns 9299 → 1105 (work), expressionRuns 25178 → 2757 (work), conditionsPasses 29 → 7 (work), surveyWrites 22 → 7 (work)
- slotForm/answer/slot-question (1D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1964 (work)
- slotForm/answer/slot-question (7D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1964 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1964 (work)
- slotForm/load/data (1D): conditionRuns 4845 → 2167 (work), expressionRuns 3445 → 2392 (work)
- slotForm/load/data-again (1D): conditionRuns 4845 → 1977 (work), expressionRuns 3369 → 2224 (work)
- slotForm/load/data-again (7D): conditionRuns 25525 → 1977 (work), expressionRuns 65152 → 2224 (work), conditionsPasses 67 → 3 (work), surveyWrites 214 → 167 (work)
- slotForm/load/data-again (30D): conditionRuns 25525 → 1977 (work), expressionRuns 65152 → 2224 (work), conditionsPasses 67 → 3 (work), surveyWrites 214 → 167 (work)
- slotForm/load/merge (1D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 1136 (work)
- slotForm/load/merge (7D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 1136 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 1136 (work)
- slotForm/load/model (1D): expressionRuns 3779 → 3740 (work)
- slotForm/load/model (7D): expressionRuns 3779 → 3740 (work), surveyWrites 120 → 60 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3740 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
