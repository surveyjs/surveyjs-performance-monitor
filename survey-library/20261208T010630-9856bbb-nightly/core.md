# survey-library · core · 08.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/47959664207

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 22.1 | −5% | +3% | 🟢 **−63%** |
| calculations/answer/next3 | 55.8 | +1% | 0% | 🟢 **−67%** |
| calculations/load/model | 206 | 0% | 0% | 🟢 **−23%** |
| complexLogic/answer/first | 196 | +1% | 🟢 **−28%** | 🟢 **−27%** |
| complexLogic/answer/next3 | 427 | −1% | −12% | 🟢 **−22%** |
| complexLogic/load/design | 1248 | +1% | +1% | 0% |
| complexLogic/load/model | 2190 | −1% | −3% | 0% |
| complexLogic/output/data ᶜ | 0.44 | −7% | 0% | +5% |
| complexLogic/output/dispose | 53.6 | −1% | +2% | +8% |
| complexLogic/output/toJSON | 73.4 | −6% | −1% | −4% |
| expressions/answer/first | 787 | +2% | −10% | 🟢 **−10%** |
| expressions/answer/next3 | 1683 | 0% | −3% | −6% |
| expressions/load/model | 5426 | +1% | +1% | −4% |
| large/load/design | 796 | 0% | 0% | +3% |
| large/load/model | 694 | 0% | +1% | 🟢 **−15%** |
| large/output/data ᶜ | 0.08 | 0% | 0% | +6% |
| large/output/dispose | 36.3 | −6% | −1% | +1% |
| large/output/toJSON | 91.2 | +2% | +3% | 🟢 **−13%** |
| manyPages/load/model | 752 | +1% | +2% | 🟢 **−9%** |
| manyPages/pages/last ᶜ | 8.2 | +2% | −9% | −15% |
| manyPages/pages/locale | 27.3 | −5% | +1% | −4% |
| manyPages/pages/next10 | 57.4 | 0% | −1% | −2% |
| manyPages/pages/prev | 25.9 | 0% | 0% | −1% |
| manyPages/pages/preview | 1132 | +1% | 0% | −2% |
| manyPages/pages/validate | 59 | −1% | +3% | 0% |
| records-10k/load/data | 681 | 🟢 **−15%** | 🟢 **−29%** | 🟢 **−59%** |
| records-10k/load/model | 62.7 | 0% | +6% | 🟢 **−35%** |
| records-10k/output/data ᶜ | 0.14 | 0% | 0% | +8% |
| records-10k/output/dispose ᶜ | 10.4 | +4% | +2% | +14% |
| records-10k/output/toJSON | 21.3 | −1% | 0% | −10% |
| records-10k/records/add-row@orders | 213 | 🟢 **−17%** | 🟢 **−23%** | 🟢 **−23%** |
| records-10k/records/edit-cell@orders | 284 | 🟢 **−13%** | 🟢 **−19%** | 🟢 **−17%** |
| records-10k/records/filter-change@orders | 340 | 🟢 **−13%** | 🟢 **−13%** | 🟢 **−13%** |
| records-10k/records/filter-clear@orders | 329 | 🟢 **−14%** | 🟢 **−15%** | 🟢 **−17%** |
| records-10k/records/filter-set@orders | 352 | 🟢 **−11%** | 🟢 **−14%** | 🟢 **−14%** |
| records-10k/records/first-visit@orders | 377 | 🟢 **−15%** | 🟢 **−14%** | 🟢 **−14%** |
| records-10k/records/last@orders | 121 | 🟢 **−24%** | 🟢 **−30%** | 🟢 **−28%** |
| records-10k/records/next@orders | 151 | 🟢 **−21%** | 🟢 **−26%** | 🟢 **−24%** |
| records-10k/records/prev@orders | 125 | 🟢 **−28%** | 🟢 **−28%** | 🟢 **−25%** |
| records-10k/records/remove-row@orders | 634 | 🟢 **−15%** | 🟢 **−20%** | 🟢 **−56%** |
| records-10k/records/sort-1@orders | 192 | 🟢 **−25%** | 🟢 **−28%** | 🟢 **−26%** |
| records-10k/records/sort-3@orders | 228 | 🟢 **−21%** | 🟢 **−24%** | 🟢 **−21%** |
| records-10k/records/sort-reverse@orders | 198 | 🟢 **−24%** | 🟢 **−27%** | 🟢 **−24%** |
| records-1k/load/data | 143 | 🟢 **−11%** | 🟢 **−22%** | 🟢 **−30%** |
| records-1k/load/model | 79.6 | +4% | +4% | 🟢 **−36%** |
| records-1k/records/filter-set@orders | 242 | −2% | −2% | −9% |
| records-1k/records/next@orders | 86.3 | 🟢 **−11%** | 🟢 **−11%** | −10% |
| records-1k/records/next@ordersPanel | 29.8 | −2% | +2% | 🟢 **−67%** |
| records-1k/records/sort-1@orders | 85.6 | 🟢 **−13%** | 🟢 **−13%** | 🟢 **−11%** |
| records-1k/records/sort-1@ordersPanel | 32.7 | −3% | −1% | 🟢 **−60%** |
| records-plain/records/next@panelsPaged | 21 | −3% | +2% | 🟢 **−62%** |
| records-plain/records/sort-1@orders30 | 49.9 | 0% | −2% | −10% |
| records-plain/records/sort-1@ordersPaged | 36.9 | −1% | −1% | −3% |
| records-plain/records/sort-1@panels30 | 30.8 | +1% | 0% | 🟢 **−57%** |
| records-plain/records/sort-1@panelsPaged | 21.5 | +1% | +2% | 🟢 **−48%** |
| records-walk/answer/panels | 25.5 | 0% | +3% | 🟢 **−67%** |
| records-walk/answer/rows | 15.5 | 0% | 0% | 🟢 **−78%** |
| slotForm/answer/cell | 1091 | 0% | 🟢 **−39%** | n/a¹ |
| slotForm/answer/count-off | 1420 | −1% | 🟢 **−39%** | n/a¹ |
| slotForm/answer/count-on | 1374 | +1% | 🟢 **−30%** | n/a¹ |
| slotForm/answer/count-up | 749 | −1% | 🟢 **−33%** | 🟢 **−84%** |
| slotForm/answer/row-cell | 856 | +1% | 🟢 **−25%** | 🟢 **−80%** |
| slotForm/answer/screen | 192 | 0% | 🟢 **−34%** | 🟢 **−36%** |
| slotForm/answer/shared-name | 701 | +3% | 🟢 **−39%** | 🟢 **−88%** |
| slotForm/answer/slot-question | 472 | −1% | 🟢 **−36%** | 🟢 **−41%** |
| slotForm/answer/type | 431 | 0% | −9% | 🟢 **−22%** |
| slotForm/load/data | 1984 | +2% | 🟢 **−17%** | n/a² |
| slotForm/load/data-again | 1040 | 0% | 🟢 **−20%** | 🟢 **−94%** |
| slotForm/load/merge | 371 | +1% | 🟢 **−37%** | 🟢 **−42%** |
| slotForm/load/model | 3702 | 0% | +1% | −7% |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/data | −15% | −16%..−14% | −15% | −15% | −15% | −16% | −15% | 🟢 |
| records-10k/records/add-row@orders | −17% | −20%..−16% | −18% | −19% | −16% | −19% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −13% | −16%..−12% | −15% | −14% | −14% | −13% | −14% | 🟢 |
| records-10k/records/filter-change@orders | −13% | −15%..−10% | −13% | −14% | −11% | −11% | −13% | 🟢 |
| records-10k/records/filter-clear@orders | −14% | −17%..−12% | −15% | −16% | −13% | −13% | −14% | 🟢 |
| records-10k/records/filter-set@orders | −11% | −14%..−7% | −9% | −12% | −10% | −13% | −10% | 🟢 |
| records-10k/records/first-visit@orders | −15% | −20%..−8% | −17% | −9% | −13% | −16% | −16% | 🟢 |
| records-10k/records/last@orders | −24% | −34%..−10% | −26% | −12% | −28% | −25% | −22% | 🟢 |
| records-10k/records/next@orders | −21% | −26%..−14% | −17% | −21% | −24% | −22% | −19% | 🟢 |
| records-10k/records/prev@orders | −28% | −33%..−21% | −22% | −28% | −27% | −29% | −29% | 🟢 |
| records-10k/records/remove-row@orders | −15% | −17%..−15% | −16% | −15% | −16% | −16% | −15% | 🟢 |
| records-10k/records/sort-1@orders | −25% | −28%..−21% | −24% | −26% | −26% | −23% | −23% | 🟢 |
| records-10k/records/sort-3@orders | −21% | −26%..−19% | −24% | −19% | −23% | −23% | −23% | 🟢 |
| records-10k/records/sort-reverse@orders | −24% | −26%..−21% | −25% | −24% | −24% | −22% | −24% | 🟢 |
| records-1k/load/data | −11% | −17%..−6% | −11% | −15% | −9% | −9% | −13% | 🟢 |
| records-1k/records/next@orders | −11% | −16%..−5% | −9% | −14% | −11% | −7% | −10% | 🟢 |
| records-1k/records/sort-1@orders | −13% | −18%..−8% | −10% | −11% | −13% | −15% | −15% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −28% | −35%..−22% | −24% | −33% | −28% | −29% | −29% | 🟢 |
| complexLogic/answer/next3 | −12% | −27%..+2% | −21% | −17% | −7% | −6% | −19% | 🔴 |
| records-10k/load/data | −29% | −32%..−27% | −29% | −29% | −32% | −29% | −28% | 🟢 |
| records-10k/records/add-row@orders | −23% | −25%..−21% | −24% | −22% | −22% | −23% | −24% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −21%..−17% | −18% | −20% | −19% | −19% | −20% | 🟢 |
| records-10k/records/filter-change@orders | −13% | −16%..−10% | −13% | −12% | −14% | −14% | −12% | 🟢 |
| records-10k/records/filter-clear@orders | −15% | −16%..−14% | −15% | −15% | −16% | −15% | −15% | 🟢 |
| records-10k/records/filter-set@orders | −14% | −16%..−11% | −14% | −12% | −12% | −14% | −14% | 🟢 |
| records-10k/records/first-visit@orders | −14% | −19%..−8% | −18% | −12% | −12% | −11% | −14% | 🟢 |
| records-10k/records/last@orders | −30% | −32%..−27% | −32% | −29% | −29% | −29% | −30% | 🟢 |
| records-10k/records/next@orders | −26% | −30%..−23% | −26% | −26% | −29% | −24% | −26% | 🟢 |
| records-10k/records/prev@orders | −28% | −34%..−24% | −27% | −26% | −32% | −31% | −30% | 🟢 |
| records-10k/records/remove-row@orders | −20% | −23%..−16% | −21% | −19% | −21% | −18% | −17% | 🟢 |
| records-10k/records/sort-1@orders | −28% | −29%..−25% | −28% | −26% | −26% | −28% | −29% | 🟢 |
| records-10k/records/sort-3@orders | −24% | −25%..−24% | −24% | −24% | −24% | −24% | −24% | 🟢 |
| records-10k/records/sort-reverse@orders | −27% | −28%..−24% | −26% | −27% | −25% | −27% | −26% | 🟢 |
| records-1k/load/data | −22% | −25%..−19% | −22% | −23% | −21% | −24% | −21% | 🟢 |
| records-1k/records/next@orders | −11% | −18%..−3% | −14% | −13% | −8% | −12% | −6% | 🟢 |
| records-1k/records/sort-1@orders | −13% | −21%..−5% | −12% | −11% | −13% | −20% | −11% | 🟢 |
| slotForm/answer/cell | −39% | −40%..−37% | −40% | −37% | −38% | −39% | −38% | 🟢 |
| slotForm/answer/count-off | −39% | −40%..−36% | −40% | −39% | −37% | −38% | −38% | 🟢 |
| slotForm/answer/count-on | −30% | −35%..−25% | −28% | −29% | −30% | −34% | −32% | 🟢 |
| slotForm/answer/count-up | −33% | −37%..−30% | −32% | −32% | −32% | −35% | −36% | 🟢 |
| slotForm/answer/row-cell | −25% | −33%..−16% | −30% | −24% | −20% | −28% | −22% | 🟢 |
| slotForm/answer/screen | −34% | −37%..−31% | −36% | −33% | −33% | −35% | −32% | 🟢 |
| slotForm/answer/shared-name | −39% | −41%..−37% | −41% | −39% | −39% | −38% | −38% | 🟢 |
| slotForm/answer/slot-question | −36% | −40%..−30% | −35% | −38% | −37% | −32% | −34% | 🟢 |
| slotForm/load/data | −17% | −18%..−16% | −16% | −17% | −17% | −17% | −17% | 🟢 |
| slotForm/load/data-again | −20% | −21%..−19% | −20% | −21% | −20% | −21% | −20% | 🟢 |
| slotForm/load/merge | −37% | −39%..−34% | −38% | −38% | −37% | −36% | −35% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −63% | −65%..−61% | −63% | −62% | −64% | −65% | −63% | 🟢 |
| calculations/answer/next3 | −67% | −69%..−65% | −67% | −68% | −67% | −66% | −67% | 🟢 |
| calculations/load/model | −23% | −25%..−21% | −24% | −23% | −23% | −21% | −24% | 🟢 |
| complexLogic/answer/first | −27% | −35%..−19% | −24% | −31% | −22% | −30% | −29% | 🟢 |
| complexLogic/answer/next3 | −22% | −31%..−12% | −26% | −23% | −14% | −23% | −24% | 🟢 |
| expressions/answer/first | −10% | −14%..−5% | −10% | −9% | −10% | −6% | −12% | 🟢 |
| large/load/model | −15% | −18%..−12% | −16% | −16% | −15% | −13% | −16% | 🟢 |
| large/output/toJSON | −13% | −16%..−10% | −15% | −13% | −12% | −13% | −12% | 🟢 |
| manyPages/load/model | −9% | −13%..−5% | −8% | −8% | −10% | −12% | −9% | 🟢 |
| records-10k/load/data | −59% | −59%..−58% | −59% | −58% | −58% | −59% | −59% | 🟢 |
| records-10k/load/model | −35% | −37%..−33% | −36% | −34% | −35% | −34% | −35% | 🟢 |
| records-10k/output/toJSON | −10% | −13%..−5% | −8% | −10% | −12% | −9% | −6% | 🔴 |
| records-10k/records/add-row@orders | −23% | −26%..−18% | −20% | −21% | −24% | −23% | −23% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −19%..−14% | −17% | −15% | −17% | −18% | −16% | 🟢 |
| records-10k/records/filter-change@orders | −13% | −14%..−12% | −13% | −13% | −12% | −13% | −14% | 🟢 |
| records-10k/records/filter-clear@orders | −17% | −19%..−15% | −17% | −16% | −17% | −16% | −18% | 🟢 |
| records-10k/records/filter-set@orders | −14% | −17%..−11% | −13% | −16% | −13% | −15% | −15% | 🟢 |
| records-10k/records/first-visit@orders | −14% | −17%..−10% | −14% | −14% | −15% | −11% | −13% | 🟢 |
| records-10k/records/last@orders | −28% | −30%..−26% | −29% | −27% | −28% | −27% | −27% | 🟢 |
| records-10k/records/next@orders | −24% | −28%..−20% | −24% | −27% | −23% | −21% | −25% | 🟢 |
| records-10k/records/prev@orders | −25% | −28%..−22% | −26% | −24% | −26% | −25% | −23% | 🟢 |
| records-10k/records/remove-row@orders | −56% | −58%..−54% | −56% | −56% | −55% | −56% | −57% | 🟢 |
| records-10k/records/sort-1@orders | −26% | −27%..−23% | −27% | −26% | −26% | −24% | −24% | 🟢 |
| records-10k/records/sort-3@orders | −21% | −22%..−20% | −21% | −21% | −22% | −21% | −20% | 🟢 |
| records-10k/records/sort-reverse@orders | −24% | −27%..−21% | −25% | −23% | −26% | −25% | −23% | 🟢 |
| records-1k/load/data | −30% | −31%..−28% | −29% | −30% | −29% | −28% | −31% | 🟢 |
| records-1k/load/model | −36% | −40%..−33% | −38% | −35% | −36% | −39% | −35% | 🟢 |
| records-1k/records/next@ordersPanel | −67% | −69%..−65% | −67% | −66% | −66% | −68% | −69% | 🟢 |
| records-1k/records/sort-1@orders | −11% | −14%..−9% | −11% | −11% | −14% | −10% | −12% | 🟢 |
| records-1k/records/sort-1@ordersPanel | −60% | −63%..−58% | −61% | −59% | −62% | −60% | −61% | 🟢 |
| records-plain/records/next@panelsPaged | −62% | −65%..−59% | −64% | −61% | −61% | −63% | −63% | 🟢 |
| records-plain/records/sort-1@panels30 | −57% | −60%..−51% | −56% | −59% | −55% | −57% | −53% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −48% | −51%..−45% | −47% | −48% | −51% | −46% | −48% | 🟢 |
| records-walk/answer/panels | −67% | −68%..−66% | −67% | −67% | −67% | −67% | −67% | 🟢 |
| records-walk/answer/rows | −78% | −79%..−76% | −78% | −78% | −77% | −77% | −77% | 🟢 |
| slotForm/answer/count-up | −84% | −85%..−83% | −85% | −84% | −84% | −84% | −84% | 🟢 |
| slotForm/answer/row-cell | −80% | −82%..−79% | −80% | −80% | −80% | −81% | −81% | 🟢 |
| slotForm/answer/screen | −36% | −37%..−35% | −36% | −36% | −35% | −36% | −37% | 🟢 |
| slotForm/answer/shared-name | −88% | −89%..−87% | −89% | −87% | −88% | −89% | −88% | 🟢 |
| slotForm/answer/slot-question | −41% | −45%..−36% | −38% | −40% | −43% | −40% | −42% | 🟢 |
| slotForm/answer/type | −22% | −26%..−18% | −24% | −21% | −22% | −25% | −20% | 🟢 |
| slotForm/load/data-again | −94% | −94%..−93% | −94% | −94% | −94% | −94% | −94% | 🟢 |
| slotForm/load/merge | −42% | −44%..−39% | −42% | −44% | −41% | −41% | −40% | 🟢 |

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
- records-10k/load/data (7D): conditionRuns 40040 → 20030 (work), expressionRuns 60770 → 40756 (work)
- records-10k/load/data (30D): conditionRuns 40085 → 20030 (work), expressionRuns 60860 → 40756 (work)
- records-10k/load/model (7D): expressionRuns 120 → 116 (work)
- records-10k/load/model (30D): expressionRuns 120 → 116 (work)
- records-10k/records/add-row@orders (7D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work)
- records-10k/records/edit-cell@orders (7D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/remove-row@orders (7D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40192 (work)
- records-10k/records/remove-row@orders (30D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40192 (work)
- records-1k/load/data (7D): conditionRuns 4040 → 2030 (work), expressionRuns 6770 → 4756 (work)
- records-1k/load/data (30D): conditionRuns 4085 → 2030 (work), expressionRuns 6860 → 4756 (work)
- records-1k/load/model (7D): expressionRuns 120 → 116 (work)
- records-1k/load/model (30D): expressionRuns 120 → 116 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work)
- records-1k/records/sort-1@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work)
- records-walk/answer/panels (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- records-walk/answer/rows (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- slotForm/answer/cell (7D): conditionRuns 1715 → 1067 (work), expressionRuns 3811 → 2525 (work)
- slotForm/answer/count-off (7D): conditionRuns 8235 → 3807 (work), expressionRuns 6005 → 4034 (work)
- slotForm/answer/count-on (7D): conditionRuns 6632 → 3788 (work), expressionRuns 4999 → 3975 (work)
- slotForm/answer/count-up (7D): conditionRuns 1530 → 1080 (work), expressionRuns 3837 → 2810 (work)
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2810 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/row-cell (7D): conditionRuns 1715 → 1391 (work), expressionRuns 4869 → 3833 (work)
- slotForm/answer/row-cell (30D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3833 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
- slotForm/answer/screen (7D): conditionRuns 162 → 100 (work), expressionRuns 323 → 254 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 254 (work)
- slotForm/answer/shared-name (7D): conditionRuns 1753 → 1105 (work), expressionRuns 4047 → 2757 (work)
- slotForm/answer/shared-name (30D): conditionRuns 9299 → 1105 (work), expressionRuns 25178 → 2757 (work), conditionsPasses 29 → 7 (work), surveyWrites 22 → 7 (work)
- slotForm/answer/slot-question (7D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1964 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1964 (work)
- slotForm/load/data (7D): conditionRuns 4845 → 2167 (work), expressionRuns 3445 → 2392 (work)
- slotForm/load/data-again (7D): conditionRuns 4845 → 1977 (work), expressionRuns 3369 → 2224 (work)
- slotForm/load/data-again (30D): conditionRuns 25525 → 1977 (work), expressionRuns 65152 → 2224 (work), conditionsPasses 67 → 3 (work), surveyWrites 214 → 167 (work)
- slotForm/load/merge (7D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 1136 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 1136 (work)
- slotForm/load/model (7D): expressionRuns 3779 → 3740 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3740 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
