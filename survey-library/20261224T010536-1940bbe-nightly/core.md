# survey-library · core · 24.12.2026 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/51479083311

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 21.9 | −1% | −7% | 🟢 **−55%** |
| calculations/answer/next3 | 77.3 | +3% | −2% | 🟢 **−54%** |
| calculations/load/model | 301 | +3% | +1% | 🟢 **−24%** |
| complexLogic/answer/first | 251 | −1% | −1% | 🟢 **−39%** |
| complexLogic/answer/next3 | 352 | +2% | −1% | 🟢 **−30%** |
| complexLogic/load/design | 1638 | 0% | +1% | 🟢 **−23%** |
| complexLogic/load/model | 1607 | 0% | −1% | 🟢 **−29%** |
| complexLogic/output/data ᶜ | 0.32 | −6% | +6% | 0% |
| complexLogic/output/dispose | 32.2 | −1% | +4% | 🟢 **−29%** |
| complexLogic/output/toJSON | 78.5 | +1% | −1% | −7% |
| expressions/answer/first | 1097 | +2% | +1% | 🟢 **−21%** |
| expressions/answer/next3 | 1803 | 0% | −1% | 🟢 **−17%** |
| expressions/load/model | 4430 | −4% | +1% | −4% |
| large/load/design | 714 | +1% | 0% | +1% |
| large/load/model | 987 | 0% | −1% | +1% |
| large/output/data ᶜ | 0.07 | 0% | 0% | 0% |
| large/output/dispose | 53 | +3% | −1% | +1% |
| large/output/toJSON | 93.1 | +1% | +1% | −5% |
| manyPages/load/model | 740 | 0% | +1% | +1% |
| manyPages/pages/last ᶜ | 11.1 | 0% | −3% | 0% |
| manyPages/pages/locale | 25.6 | −3% | −2% | +1% |
| manyPages/pages/next10 | 59.4 | +2% | +1% | −2% |
| manyPages/pages/prev | 25.1 | 0% | −2% | −2% |
| manyPages/pages/preview | 855 | 0% | −1% | −4% |
| manyPages/pages/validate | 64 | +2% | +4% | +2% |
| records-10k/load/data | 921 | 0% | +3% | 🟢 **−26%** |
| records-10k/load/model | 116 | 0% | +1% | +1% |
| records-10k/output/data ᶜ | 0.06 | 0% | 0% | 0% |
| records-10k/output/dispose ᶜ | 8.31 | −1% | +2% | +3% |
| records-10k/output/toJSON | 25.9 | −2% | +3% | +4% |
| records-10k/records/add-row@orders | 263 | −1% | −3% | 🟢 **−20%** |
| records-10k/records/edit-cell@orders | 272 | 0% | −6% | 🟢 **−21%** |
| records-10k/records/filter-change@orders | 401 | −1% | 🟢 **−10%** | 🟢 **−20%** |
| records-10k/records/filter-clear@orders | 479 | 0% | 🟢 **−10%** | 🟢 **−23%** |
| records-10k/records/filter-set@orders | 419 | 0% | 🟢 **−11%** | 🟢 **−20%** |
| records-10k/records/first-visit@orders | 335 | −1% | −9% | 🟢 **−20%** |
| records-10k/records/last@orders | 175 | +1% | −3% | 🟢 **−27%** |
| records-10k/records/next@orders | 194 | +2% | 🟢 **−10%** | 🟢 **−30%** |
| records-10k/records/prev@orders | 179 | 0% | −4% | 🟢 **−27%** |
| records-10k/records/remove-row@orders | 711 | 0% | −7% | 🟢 **−22%** |
| records-10k/records/sort-1@orders | 163 | 0% | −2% | 🟢 **−24%** |
| records-10k/records/sort-3@orders | 304 | +1% | −3% | 🟢 **−22%** |
| records-10k/records/sort-reverse@orders | 193 | 0% | −1% | 🟢 **−24%** |
| records-1k/load/data | 187 | +1% | +6% | 🟢 **−17%** |
| records-1k/load/model | 65 | +2% | −1% | +2% |
| records-1k/records/filter-set@orders | 206 | −2% | 🟢 **−14%** | 🟢 **−19%** |
| records-1k/records/next@orders | 46.7 | 0% | 🟢 **−28%** | 🟢 **−34%** |
| records-1k/records/next@ordersPanel | 20.4 | −3% | −3% | −1% |
| records-1k/records/sort-1@orders | 64.9 | +1% | 🟢 **−13%** | 🟢 **−21%** |
| records-1k/records/sort-1@ordersPanel | 21.3 | −2% | −5% | −4% |
| records-plain/records/next@panelsPaged | 20.3 | −4% | +3% | +4% |
| records-plain/records/sort-1@orders30 | 26.7 | +2% | 🟢 **−25%** | 🟢 **−26%** |
| records-plain/records/sort-1@ordersPaged | 30.8 | 0% | 🟢 **−12%** | −8% |
| records-plain/records/sort-1@panels30 | 32.9 | +4% | −1% | −3% |
| records-plain/records/sort-1@panelsPaged | 28.2 | 0% | 0% | +5% |
| records-walk/answer/panels | 18.7 | +2% | −2% | 🟢 **−68%** |
| records-walk/answer/rows | 14.7 | +3% | −3% | 🟢 **−78%** |
| slotForm/answer/cell | 702 | +1% | +2% | 🟢 **−87%** |
| slotForm/answer/count-off | 872 | 0% | +8% | 🟢 **−81%** |
| slotForm/answer/count-on | 1104 | 0% | +4% | n/a¹ |
| slotForm/answer/count-up | 993 | −1% | +1% | n/a¹ |
| slotForm/answer/row-cell | 583 | −2% | +1% | 🟢 **−84%** |
| slotForm/answer/screen | 165 | −3% | 0% | 🟢 **−48%** |
| slotForm/answer/shared-name | 982 | +1% | +1% | n/a¹ |
| slotForm/answer/slot-question | 355 | +2% | 0% | 🟢 **−55%** |
| slotForm/answer/type | 382 | −2% | +3% | 🟢 **−43%** |
| slotForm/load/data | 777 | +1% | +3% | n/a² |
| slotForm/load/data-again | 888 | 0% | +2% | 🟢 **−95%** |
| slotForm/load/merge | 466 | +3% | +1% | n/a¹ |
| slotForm/load/model | 2458 | −1% | −1% | 🟢 **−35%** |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/records/filter-change@orders | −10% | −13%..−6% | −7% | −10% | −9% | −10% | −11% | 🟢 |
| records-10k/records/filter-clear@orders | −10% | −11%..−7% | −10% | −11% | −9% | −9% | −9% | 🟢 |
| records-10k/records/filter-set@orders | −11% | −11%..−10% | −10% | −11% | −11% | −11% | −10% | 🟢 |
| records-10k/records/next@orders | −10% | −14%..−6% | −12% | −10% | −10% | −7% | −11% | 🟢 |
| records-1k/records/filter-set@orders | −14% | −22%..−9% | −12% | −15% | −17% | −20% | −13% | 🟢 |
| records-1k/records/next@orders | −28% | −30%..−26% | −30% | −28% | −27% | −28% | −28% | 🟢 |
| records-1k/records/sort-1@orders | −13% | −18%..−9% | −13% | −17% | −12% | −14% | −13% | 🟢 |
| records-plain/records/sort-1@orders30 | −25% | −28%..−22% | −23% | −23% | −26% | −26% | −26% | 🟢 |
| records-plain/records/sort-1@ordersPaged | −12% | −14%..−9% | −13% | −13% | −10% | −11% | −11% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −55% | −57%..−54% | −56% | −56% | −55% | −56% | −54% | 🟢 |
| calculations/answer/next3 | −54% | −55%..−52% | −53% | −55% | −54% | −55% | −53% | 🟢 |
| calculations/load/model | −24% | −26%..−23% | −25% | −24% | −24% | −25% | −23% | 🟢 |
| complexLogic/answer/first | −39% | −42%..−37% | −40% | −40% | −41% | −38% | −38% | 🟢 |
| complexLogic/answer/next3 | −30% | −31%..−28% | −29% | −30% | −29% | −30% | −31% | 🟢 |
| complexLogic/load/design | −23% | −26%..−21% | −24% | −23% | −24% | −22% | −25% | 🟢 |
| complexLogic/load/model | −29% | −30%..−27% | −29% | −28% | −28% | −30% | −28% | 🟢 |
| complexLogic/output/dispose | −29% | −40%..−18% | −29% | −38% | −29% | −29% | −24% | 🟢 |
| expressions/answer/first | −21% | −25%..−16% | −17% | −22% | −20% | −24% | −21% | 🟢 |
| expressions/answer/next3 | −17% | −18%..−15% | −16% | −16% | −17% | −17% | −17% | 🟢 |
| records-10k/load/data | −26% | −27%..−24% | −27% | −26% | −25% | −25% | −26% | 🟢 |
| records-10k/records/add-row@orders | −20% | −22%..−19% | −21% | −20% | −19% | −20% | −21% | 🟢 |
| records-10k/records/edit-cell@orders | −21% | −27%..−14% | −23% | −25% | −18% | −17% | −19% | 🟢 |
| records-10k/records/filter-change@orders | −20% | −23%..−19% | −20% | −22% | −19% | −22% | −21% | 🟢 |
| records-10k/records/filter-clear@orders | −23% | −26%..−20% | −25% | −22% | −25% | −24% | −22% | 🟢 |
| records-10k/records/filter-set@orders | −20% | −22%..−18% | −19% | −20% | −21% | −22% | −20% | 🟢 |
| records-10k/records/first-visit@orders | −20% | −23%..−16% | −19% | −20% | −17% | −22% | −20% | 🟢 |
| records-10k/records/last@orders | −27% | −29%..−24% | −28% | −26% | −27% | −26% | −25% | 🟢 |
| records-10k/records/next@orders | −30% | −33%..−27% | −28% | −28% | −31% | −31% | −31% | 🟢 |
| records-10k/records/prev@orders | −27% | −30%..−23% | −28% | −25% | −27% | −29% | −26% | 🟢 |
| records-10k/records/remove-row@orders | −22% | −23%..−21% | −22% | −21% | −22% | −22% | −23% | 🟢 |
| records-10k/records/sort-1@orders | −24% | −28%..−20% | −23% | −23% | −22% | −25% | −27% | 🟢 |
| records-10k/records/sort-3@orders | −22% | −25%..−19% | −22% | −24% | −20% | −21% | −22% | 🟢 |
| records-10k/records/sort-reverse@orders | −24% | −26%..−23% | −24% | −24% | −24% | −26% | −24% | 🟢 |
| records-1k/load/data | −17% | −24%..−7% | −18% | −16% | −16% | −20% | −9% | 🟢 |
| records-1k/records/filter-set@orders | −19% | −24%..−10% | −16% | −12% | −21% | −20% | −17% | 🟢 |
| records-1k/records/next@orders | −34% | −37%..−31% | −34% | −35% | −32% | −33% | −36% | 🟢 |
| records-1k/records/sort-1@orders | −21% | −25%..−17% | −18% | −23% | −20% | −23% | −20% | 🟢 |
| records-plain/records/sort-1@orders30 | −26% | −31%..−20% | −22% | −28% | −27% | −25% | −28% | 🟢 |
| records-walk/answer/panels | −68% | −71%..−65% | −68% | −66% | −68% | −68% | −70% | 🟢 |
| records-walk/answer/rows | −78% | −80%..−76% | −78% | −77% | −79% | −79% | −77% | 🟢 |
| slotForm/answer/cell | −87% | −87%..−86% | −87% | −87% | −87% | −87% | −87% | 🟢 |
| slotForm/answer/count-off | −81% | −81%..−80% | −81% | −80% | −80% | −81% | −81% | 🟢 |
| slotForm/answer/row-cell | −84% | −84%..−83% | −84% | −84% | −84% | −84% | −84% | 🟢 |
| slotForm/answer/screen | −48% | −51%..−43% | −46% | −46% | −50% | −49% | −47% | 🟢 |
| slotForm/answer/slot-question | −55% | −57%..−52% | −55% | −55% | −53% | −55% | −55% | 🟢 |
| slotForm/answer/type | −43% | −45%..−41% | −43% | −42% | −44% | −42% | −44% | 🟢 |
| slotForm/load/data-again | −95% | −95%..−95% | −95% | −95% | −95% | −95% | −95% | 🟢 |
| slotForm/load/model | −35% | −38%..−30% | −32% | −32% | −36% | −35% | −35% | 🟢 |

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
- slotForm/answer/row-cell (30D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3197 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 134 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1608 (work)
- slotForm/answer/type (30D): expressionRuns 1240 → 640 (work)
- slotForm/load/data (1D): surveyWrites 95 → 80 (work)
- slotForm/load/data (7D): surveyWrites 79 → 80 (work)
- slotForm/load/data-again (7D): surveyWrites 79 → 95 (work)
- slotForm/load/data-again (30D): conditionRuns 25525 → 1977 (work), expressionRuns 65152 → 1928 (work), conditionsPasses 67 → 3 (work), surveyWrites 214 → 95 (work)
- slotForm/load/model (1D): expressionRuns 3300 → 3296 (work)
- slotForm/load/model (7D): expressionRuns 3300 → 3296 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3296 (work), rowsCreated 120 → 6 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
