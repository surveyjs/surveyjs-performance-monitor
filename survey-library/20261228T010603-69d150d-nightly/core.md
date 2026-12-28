# survey-library · core · 28.12.2026 01:06 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/52199679187

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 45.9 | −1% | 0% | 🟢 **−48%** |
| calculations/answer/next3 | 100 | −6% | −2% | 🟢 **−49%** |
| calculations/load/model | 446 | +1% | +5% | 🟢 **−16%** |
| complexLogic/answer/first | 166 | 0% | 0% | 🟢 **−44%** |
| complexLogic/answer/next3 | 406 | −4% | +1% | 🟢 **−28%** |
| complexLogic/load/design | 1279 | +1% | +4% | 🟢 **−20%** |
| complexLogic/load/model | 1573 | 0% | −1% | 🟢 **−28%** |
| complexLogic/output/data ᶜ | 0.55 | −2% | 0% | −2% |
| complexLogic/output/dispose | 33.3 | +2% | −5% | 🟢 **−29%** |
| complexLogic/output/toJSON | 64.6 | +1% | +1% | −7% |
| expressions/answer/first | 749 | −1% | +3% | −11% |
| expressions/answer/next3 | 1816 | +3% | +3% | −6% |
| expressions/load/model | 4496 | −4% | −2% | +3% |
| large/load/design | 839 | −1% | +8% | +8% |
| large/load/model | 1274 | +1% | +6% | +6% |
| large/output/data ᶜ | 0.07 | 0% | 0% | −14% |
| large/output/dispose | 52 | 0% | +5% | 0% |
| large/output/toJSON | 110 | 0% | +3% | −2% |
| manyPages/load/model | 1119 | 0% | +3% | +7% |
| manyPages/pages/last ᶜ | 8.25 | −1% | −1% | 0% |
| manyPages/pages/locale | 31.1 | +1% | −2% | −2% |
| manyPages/pages/next10 | 79.8 | 0% | +1% | +1% |
| manyPages/pages/prev | 26.2 | 0% | −2% | 0% |
| manyPages/pages/preview | 1536 | 0% | −1% | −3% |
| manyPages/pages/validate | 62.4 | +3% | 0% | +6% |
| records-10k/load/data | 505 | 0% | 0% | 🟢 **−26%** |
| records-10k/load/model | 87.8 | 0% | +2% | +6% |
| records-10k/output/data ᶜ | 0.08 | +13% | 0% | 0% |
| records-10k/output/dispose ᶜ | 9.95 | −1% | +1% | +3% |
| records-10k/output/toJSON | 21 | −2% | −1% | +6% |
| records-10k/records/add-row@orders | 240 | −3% | −2% | 🟢 **−22%** |
| records-10k/records/edit-cell@orders | 334 | −1% | +1% | 🟢 **−22%** |
| records-10k/records/filter-change@orders | 327 | +1% | −1% | 🟢 **−23%** |
| records-10k/records/filter-clear@orders | 371 | −1% | 0% | 🟢 **−26%** |
| records-10k/records/filter-set@orders | 401 | −2% | −1% | 🟢 **−24%** |
| records-10k/records/first-visit@orders | 397 | +1% | −3% | 🟢 **−23%** |
| records-10k/records/last@orders | 115 | 0% | −6% | 🟢 **−34%** |
| records-10k/records/next@orders | 130 | −1% | −4% | 🟢 **−35%** |
| records-10k/records/prev@orders | 117 | +3% | −4% | 🟢 **−35%** |
| records-10k/records/remove-row@orders | 758 | +1% | −2% | 🟢 **−24%** |
| records-10k/records/sort-1@orders | 238 | 0% | −5% | 🟢 **−31%** |
| records-10k/records/sort-3@orders | 192 | −2% | −6% | 🟢 **−27%** |
| records-10k/records/sort-reverse@orders | 144 | +1% | −4% | 🟢 **−29%** |
| records-1k/load/data | 145 | +1% | 0% | 🟢 **−23%** |
| records-1k/load/model | 85.6 | +4% | +7% | +8% |
| records-1k/records/filter-set@orders | 206 | +1% | +1% | 🟢 **−18%** |
| records-1k/records/next@orders | 47.7 | −3% | −3% | 🟢 **−36%** |
| records-1k/records/next@ordersPanel | 33.9 | +1% | −2% | −4% |
| records-1k/records/sort-1@orders | 80 | 0% | −1% | 🟢 **−24%** |
| records-1k/records/sort-1@ordersPanel | 22.2 | +1% | −2% | −5% |
| records-plain/records/next@panelsPaged | 19.4 | 0% | −4% | 0% |
| records-plain/records/sort-1@orders30 | 38.3 | −1% | +2% | 🟢 **−19%** |
| records-plain/records/sort-1@ordersPaged | 18.5 | −2% | 0% | −11% |
| records-plain/records/sort-1@panels30 | 42.3 | +1% | +1% | −4% |
| records-plain/records/sort-1@panelsPaged | 20.5 | −1% | −2% | +2% |
| records-walk/answer/panels | 22.6 | +2% | 0% | 🟢 **−68%** |
| records-walk/answer/rows | 16.9 | +2% | +7% | 🟢 **−74%** |
| slotForm/answer/cell | 867 | 0% | −2% | n/a¹ |
| slotForm/answer/count-off | 1042 | 0% | −1% | 🟢 **−80%** |
| slotForm/answer/count-on | 837 | +2% | −1% | 🟢 **−57%** |
| slotForm/answer/count-up | 1024 | −1% | 0% | n/a¹ |
| slotForm/answer/row-cell | 645 | −1% | −2% | 🟢 **−83%** |
| slotForm/answer/screen | 160 | −1% | +5% | 🟢 **−44%** |
| slotForm/answer/shared-name | 596 | 0% | −3% | 🟢 **−89%** |
| slotForm/answer/slot-question | 456 | +1% | −2% | 🟢 **−49%** |
| slotForm/answer/type | 263 | +2% | 0% | 🟢 **−45%** |
| slotForm/load/data | 1407 | 0% | −2% | n/a² |
| slotForm/load/data-again | 1197 | +2% | 0% | n/a¹ |
| slotForm/load/merge | 400 | −2% | +4% | 🟢 **−54%** |
| slotForm/load/model | 2062 | +1% | −1% | 🟢 **−32%** |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −48% | −53%..−45% | −52% | −47% | −48% | −48% | −50% | 🟢 |
| calculations/answer/next3 | −49% | −57%..−41% | −48% | −52% | −52% | −52% | −43% | 🟢 |
| calculations/load/model | −16% | −17%..−14% | −15% | −17% | −15% | −16% | −16% | 🟢 |
| complexLogic/answer/first | −44% | −46%..−41% | −44% | −42% | −45% | −43% | −44% | 🟢 |
| complexLogic/answer/next3 | −28% | −35%..−20% | −24% | −31% | −31% | −28% | −25% | 🟢 |
| complexLogic/load/design | −20% | −22%..−17% | −19% | −22% | −20% | −18% | −20% | 🟢 |
| complexLogic/load/model | −28% | −30%..−26% | −27% | −28% | −29% | −28% | −29% | 🟢 |
| complexLogic/output/dispose | −29% | −35%..−22% | −30% | −29% | −23% | −29% | −31% | 🟢 |
| expressions/answer/first | −11% | −19%..+2% | −16% | −2% | −7% | −11% | −8% | 🔴 |
| records-10k/load/data | −26% | −27%..−25% | −27% | −26% | −26% | −26% | −26% | 🟢 |
| records-10k/records/add-row@orders | −22% | −26%..−19% | −23% | −24% | −20% | −24% | −22% | 🟢 |
| records-10k/records/edit-cell@orders | −22% | −25%..−19% | −21% | −20% | −24% | −21% | −21% | 🟢 |
| records-10k/records/filter-change@orders | −23% | −27%..−19% | −23% | −26% | −23% | −23% | −20% | 🟢 |
| records-10k/records/filter-clear@orders | −26% | −29%..−23% | −24% | −27% | −27% | −26% | −26% | 🟢 |
| records-10k/records/filter-set@orders | −24% | −27%..−22% | −25% | −23% | −25% | −23% | −25% | 🟢 |
| records-10k/records/first-visit@orders | −23% | −24%..−21% | −23% | −24% | −22% | −22% | −23% | 🟢 |
| records-10k/records/last@orders | −34% | −36%..−32% | −33% | −34% | −35% | −35% | −33% | 🟢 |
| records-10k/records/next@orders | −35% | −39%..−30% | −33% | −33% | −33% | −38% | −34% | 🟢 |
| records-10k/records/prev@orders | −35% | −36%..−32% | −33% | −35% | −34% | −34% | −35% | 🟢 |
| records-10k/records/remove-row@orders | −24% | −26%..−23% | −25% | −25% | −24% | −24% | −25% | 🟢 |
| records-10k/records/sort-1@orders | −31% | −35%..−28% | −31% | −32% | −32% | −29% | −34% | 🟢 |
| records-10k/records/sort-3@orders | −27% | −31%..−22% | −30% | −27% | −25% | −24% | −27% | 🟢 |
| records-10k/records/sort-reverse@orders | −29% | −33%..−25% | −30% | −26% | −28% | −30% | −30% | 🟢 |
| records-1k/load/data | −23% | −26%..−22% | −23% | −24% | −23% | −23% | −25% | 🟢 |
| records-1k/records/filter-set@orders | −18% | −20%..−16% | −17% | −18% | −19% | −19% | −18% | 🟢 |
| records-1k/records/next@orders | −36% | −38%..−33% | −35% | −35% | −38% | −36% | −34% | 🟢 |
| records-1k/records/sort-1@orders | −24% | −30%..−18% | −26% | −23% | −22% | −23% | −28% | 🟢 |
| records-plain/records/sort-1@orders30 | −19% | −25%..−16% | −21% | −20% | −21% | −17% | −23% | 🟢 |
| records-plain/records/sort-1@ordersPaged | −11% | −18%..−6% | −9% | −16% | −14% | −11% | −11% | 🔴 |
| records-walk/answer/panels | −68% | −71%..−65% | −69% | −69% | −66% | −68% | −69% | 🟢 |
| records-walk/answer/rows | −74% | −78%..−71% | −72% | −73% | −75% | −75% | −76% | 🟢 |
| slotForm/answer/count-off | −80% | −80%..−79% | −79% | −80% | −80% | −80% | −80% | 🟢 |
| slotForm/answer/count-on | −57% | −58%..−56% | −56% | −57% | −58% | −57% | −58% | 🟢 |
| slotForm/answer/row-cell | −83% | −84%..−82% | −83% | −83% | −84% | −83% | −83% | 🟢 |
| slotForm/answer/screen | −44% | −47%..−41% | −43% | −45% | −44% | −47% | −43% | 🟢 |
| slotForm/answer/shared-name | −89% | −89%..−88% | −88% | −89% | −89% | −89% | −89% | 🟢 |
| slotForm/answer/slot-question | −49% | −51%..−48% | −50% | −50% | −50% | −49% | −49% | 🟢 |
| slotForm/answer/type | −45% | −49%..−41% | −45% | −41% | −46% | −44% | −46% | 🟢 |
| slotForm/load/merge | −54% | −56%..−53% | −53% | −55% | −54% | −55% | −55% | 🟢 |
| slotForm/load/model | −32% | −35%..−29% | −33% | −33% | −30% | −32% | −33% | 🟢 |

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
- slotForm/answer/row-cell (30D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3197 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 134 (work)
- slotForm/answer/shared-name (30D): conditionRuns 9299 → 1105 (work), expressionRuns 25178 → 2161 (work), conditionsPasses 29 → 7 (work), surveyWrites 22 → 7 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1608 (work)
- slotForm/answer/type (30D): expressionRuns 1240 → 640 (work)
- slotForm/load/data (7D): surveyWrites 95 → 80 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 988 (work)
- slotForm/load/model (7D): expressionRuns 3300 → 3296 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3296 (work), rowsCreated 120 → 6 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
