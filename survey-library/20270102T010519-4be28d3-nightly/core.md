# survey-library · core · 02.01.2027 01:05 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/53227023369

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 31.9 | +2% | +3% | 0% |
| calculations/answer/next3 | 88.4 | +1% | −1% | +5% |
| calculations/load/model | 217 | −3% | −2% | +2% |
| complexLogic/answer/first | 159 | −4% | 0% | 🟢 **−14%** |
| complexLogic/answer/next3 | 395 | +1% | +2% | 🟢 **−15%** |
| complexLogic/load/design | 1606 | 0% | 0% | 🟢 **−22%** |
| complexLogic/load/model | 2054 | 0% | −1% | 🟢 **−25%** |
| complexLogic/output/data ᶜ | 0.33 | 0% | +3% | −3% |
| complexLogic/output/dispose | 47.8 | −2% | 0% | 🟢 **−28%** |
| complexLogic/output/toJSON | 82.4 | +4% | +1% | −5% |
| expressions/answer/first | 913 | −1% | +1% | +3% |
| expressions/answer/next3 | 2236 | 0% | +4% | 0% |
| expressions/load/model | 7652 | 0% | 0% | 0% |
| large/load/design | 809 | −1% | −2% | +4% |
| large/load/model | 846 | +1% | 0% | +6% |
| large/output/data ᶜ | 0.08 | 0% | 0% | −11% |
| large/output/dispose | 45.3 | −2% | +1% | +1% |
| large/output/toJSON | 95.1 | 0% | −1% | +1% |
| manyPages/load/model | 1148 | −1% | −1% | +3% |
| manyPages/pages/last ᶜ | 11.2 | 0% | −1% | −3% |
| manyPages/pages/locale | 32.1 | +1% | −3% | −1% |
| manyPages/pages/next10 | 61 | −2% | +1% | 0% |
| manyPages/pages/prev | 38.6 | +1% | +1% | 0% |
| manyPages/pages/preview | 1133 | +1% | +2% | −2% |
| manyPages/pages/validate | 107 | −4% | +2% | +6% |
| records-10k/load/data | 928 | 0% | +1% | 🟢 **−26%** |
| records-10k/load/model | 62.2 | +2% | +2% | +7% |
| records-10k/output/data ᶜ | 0.12 | −8% | 0% | 0% |
| records-10k/output/dispose ᶜ | 8.11 | −3% | −5% | 0% |
| records-10k/output/toJSON | 33.8 | +1% | −2% | +3% |
| records-10k/records/add-row@orders | 381 | 0% | 0% | 🟢 **−18%** |
| records-10k/records/edit-cell@orders | 450 | −1% | +1% | 🟢 **−19%** |
| records-10k/records/filter-change@orders | 303 | 0% | 0% | 🟢 **−23%** |
| records-10k/records/filter-clear@orders | 383 | +1% | +1% | 🟢 **−23%** |
| records-10k/records/filter-set@orders | 303 | 0% | +1% | 🟢 **−22%** |
| records-10k/records/first-visit@orders | 315 | +3% | +2% | 🟢 **−22%** |
| records-10k/records/last@orders | 158 | +1% | +2% | 🟢 **−30%** |
| records-10k/records/next@orders | 219 | 0% | 0% | 🟢 **−34%** |
| records-10k/records/prev@orders | 149 | −1% | +2% | 🟢 **−32%** |
| records-10k/records/remove-row@orders | 465 | +1% | +1% | 🟢 **−21%** |
| records-10k/records/sort-1@orders | 235 | 0% | +1% | 🟢 **−32%** |
| records-10k/records/sort-3@orders | 160 | −1% | +2% | 🟢 **−28%** |
| records-10k/records/sort-reverse@orders | 129 | +1% | +3% | 🟢 **−31%** |
| records-1k/load/data | 156 | +1% | +2% | 🟢 **−15%** |
| records-1k/load/model | 75.5 | +1% | −8% | +3% |
| records-1k/records/filter-set@orders | 205 | −3% | +7% | 🟢 **−12%** |
| records-1k/records/next@orders | 67 | +1% | +3% | 🟢 **−34%** |
| records-1k/records/next@ordersPanel | 22.5 | 0% | +1% | −2% |
| records-1k/records/sort-1@orders | 45.8 | −5% | +4% | 🟢 **−21%** |
| records-1k/records/sort-1@ordersPanel | 28.3 | −3% | +3% | −3% |
| records-plain/records/next@panelsPaged | 19.7 | −4% | +3% | −1% |
| records-plain/records/sort-1@orders30 | 48.2 | +2% | +5% | 🟢 **−11%** |
| records-plain/records/sort-1@ordersPaged | 35.4 | 0% | 0% | −9% |
| records-plain/records/sort-1@panels30 | 42.8 | +1% | +5% | −1% |
| records-plain/records/sort-1@panelsPaged | 28.8 | +1% | +2% | +1% |
| records-walk/answer/panels | 13.4 | −1% | +1% | −4% |
| records-walk/answer/rows | 19.8 | −3% | +2% | +5% |
| slotForm/answer/cell | 489 | 0% | 0% | 🟢 **−20%** |
| slotForm/answer/count-off | 1186 | 0% | 0% | 🟢 **−16%** |
| slotForm/answer/count-on | 837 | −1% | +2% | 🟢 **−20%** |
| slotForm/answer/count-up | 988 | 0% | 0% | 🟢 **−22%** |
| slotForm/answer/row-cell | 636 | +1% | +1% | 🟢 **−24%** |
| slotForm/answer/screen | 202 | +1% | 0% | 🟢 **−16%** |
| slotForm/answer/shared-name | 988 | 0% | 0% | 🟢 **−23%** |
| slotForm/answer/slot-question | 357 | +1% | +1% | 🟢 **−24%** |
| slotForm/answer/type | 401 | +1% | +4% | 🟢 **−27%** |
| slotForm/load/data | 1328 | −1% | +2% | 🟢 **−30%** |
| slotForm/load/data-again | 1163 | 0% | +2% | 🟢 **−23%** |
| slotForm/load/merge | 446 | +1% | +2% | 🟢 **−21%** |
| slotForm/load/model | 2265 | 0% | +1% | 🟢 **−29%** |

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −14% | −20%..−8% | −19% | −12% | −15% | −11% | −14% | 🟢 |
| complexLogic/answer/next3 | −15% | −19%..−11% | −15% | −16% | −13% | −13% | −18% | 🟢 |
| complexLogic/load/design | −22% | −23%..−20% | −22% | −21% | −21% | −22% | −22% | 🟢 |
| complexLogic/load/model | −25% | −27%..−24% | −25% | −25% | −26% | −24% | −26% | 🟢 |
| complexLogic/output/dispose | −28% | −40%..−12% | −33% | −31% | −28% | −30% | −15% | 🟢 |
| records-10k/load/data | −26% | −27%..−25% | −26% | −25% | −27% | −26% | −26% | 🟢 |
| records-10k/records/add-row@orders | −18% | −21%..−14% | −18% | −19% | −15% | −18% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −19% | −22%..−17% | −21% | −18% | −20% | −20% | −19% | 🟢 |
| records-10k/records/filter-change@orders | −23% | −26%..−20% | −21% | −23% | −25% | −22% | −22% | 🟢 |
| records-10k/records/filter-clear@orders | −23% | −25%..−21% | −24% | −21% | −23% | −24% | −23% | 🟢 |
| records-10k/records/filter-set@orders | −22% | −24%..−21% | −23% | −24% | −23% | −22% | −22% | 🟢 |
| records-10k/records/first-visit@orders | −22% | −27%..−18% | −24% | −19% | −25% | −23% | −23% | 🟢 |
| records-10k/records/last@orders | −30% | −34%..−26% | −28% | −31% | −29% | −32% | −33% | 🟢 |
| records-10k/records/next@orders | −34% | −36%..−30% | −33% | −34% | −32% | −35% | −32% | 🟢 |
| records-10k/records/prev@orders | −32% | −37%..−26% | −31% | −29% | −32% | −31% | −36% | 🟢 |
| records-10k/records/remove-row@orders | −21% | −24%..−19% | −23% | −20% | −22% | −21% | −20% | 🟢 |
| records-10k/records/sort-1@orders | −32% | −36%..−25% | −27% | −29% | −33% | −33% | −33% | 🟢 |
| records-10k/records/sort-3@orders | −28% | −30%..−24% | −28% | −26% | −27% | −29% | −26% | 🟢 |
| records-10k/records/sort-reverse@orders | −31% | −36%..−25% | −30% | −34% | −27% | −29% | −32% | 🟢 |
| records-1k/load/data | −15% | −18%..−9% | −17% | −12% | −13% | −14% | −12% | 🟢 |
| records-1k/records/filter-set@orders | −12% | −17%..−3% | −14% | −13% | −12% | −8% | −6% | 🟢 |
| records-1k/records/next@orders | −34% | −38%..−30% | −34% | −34% | −38% | −34% | −32% | 🟢 |
| records-1k/records/sort-1@orders | −21% | −26%..−16% | −18% | −25% | −21% | −21% | −21% | 🟢 |
| records-plain/records/sort-1@orders30 | −11% | −14%..−6% | −8% | −11% | −10% | −10% | −13% | 🟢 |
| slotForm/answer/cell | −20% | −24%..−17% | −20% | −20% | −19% | −23% | −22% | 🟢 |
| slotForm/answer/count-off | −16% | −17%..−16% | −17% | −17% | −17% | −16% | −16% | 🟢 |
| slotForm/answer/count-on | −20% | −23%..−17% | −20% | −21% | −20% | −22% | −18% | 🟢 |
| slotForm/answer/count-up | −22% | −24%..−21% | −23% | −24% | −23% | −22% | −22% | 🟢 |
| slotForm/answer/row-cell | −24% | −27%..−22% | −25% | −24% | −24% | −24% | −26% | 🟢 |
| slotForm/answer/screen | −16% | −20%..−11% | −19% | −15% | −14% | −14% | −15% | 🟢 |
| slotForm/answer/shared-name | −23% | −31%..−14% | −23% | −23% | −18% | −22% | −29% | 🟢 |
| slotForm/answer/slot-question | −24% | −28%..−20% | −24% | −24% | −27% | −23% | −23% | 🟢 |
| slotForm/answer/type | −27% | −31%..−24% | −30% | −27% | −27% | −26% | −27% | 🟢 |
| slotForm/load/data | −30% | −33%..−27% | −29% | −29% | −29% | −32% | −31% | 🟢 |
| slotForm/load/data-again | −23% | −26%..−21% | −25% | −25% | −23% | −22% | −23% | 🟢 |
| slotForm/load/merge | −21% | −22%..−19% | −20% | −20% | −21% | −22% | −21% | 🟢 |
| slotForm/load/model | −29% | −31%..−23% | −29% | −25% | −29% | −29% | −26% | 🟢 |

## Counters (information)
- records-10k/load/data (30D): expressionRuns 60746 → 40556 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 20053 → 20034 (work), expressionRuns 20529 → 20091 (work)
- records-10k/records/edit-cell@orders (30D): expressionRuns 20784 → 20184 (work)
- records-10k/records/remove-row@orders (30D): expressionRuns 40592 → 40192 (work)
- records-1k/load/data (30D): expressionRuns 6746 → 4556 (work)
- slotForm/answer/cell (30D): expressionRuns 2525 → 2049 (work)
- slotForm/answer/count-off (30D): expressionRuns 4034 → 3322 (work)
- slotForm/answer/count-on (30D): expressionRuns 3975 → 3323 (work)
- slotForm/answer/count-up (30D): expressionRuns 2810 → 2334 (work)
- slotForm/answer/row-cell (30D): expressionRuns 3833 → 3197 (work)
- slotForm/answer/screen (30D): expressionRuns 254 → 134 (work)
- slotForm/answer/shared-name (30D): expressionRuns 2757 → 2161 (work)
- slotForm/answer/slot-question (30D): expressionRuns 1964 → 1608 (work)
- slotForm/answer/type (30D): expressionRuns 1240 → 640 (work)
- slotForm/load/data (30D): expressionRuns 2392 → 2084 (work), rowsCreated 24 → 6 (work), surveyWrites 167 → 80 (work)
- slotForm/load/data-again (30D): expressionRuns 2224 → 1928 (work), surveyWrites 167 → 95 (work)
- slotForm/load/merge (30D): expressionRuns 1136 → 988 (work)
- slotForm/load/model (30D): expressionRuns 3740 → 3296 (work), rowsCreated 120 → 6 (work)

Δ = today / build − 1.
