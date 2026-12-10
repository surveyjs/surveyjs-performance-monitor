# survey-library · core · 10.12.2026 01:12 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48446444618

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 45.7 | −4% | 0% | 🟢 **−46%** |
| calculations/answer/next3 | 77.2 | −5% | −1% | 🟢 **−60%** |
| calculations/load/model | 210 | 0% | 0% | 🟢 **−23%** |
| complexLogic/answer/first | 188 | 0% | +1% | 🟢 **−30%** |
| complexLogic/answer/next3 | 450 | +1% | +1% | 🟢 **−19%** |
| complexLogic/load/design | 1978 | 0% | 0% | 0% |
| complexLogic/load/model | 2168 | −1% | +1% | −1% |
| complexLogic/output/data ᶜ | 0.34 | −3% | +3% | +3% |
| complexLogic/output/dispose | 45 | −2% | +1% | +9% |
| complexLogic/output/toJSON | 76.1 | −4% | +3% | −2% |
| expressions/answer/first | 890 | 0% | −3% | −4% |
| expressions/answer/next3 | 2159 | 0% | 0% | −14% |
| expressions/load/model | 7474 | 0% | 0% | −2% |
| large/load/design | 454 | −1% | −1% | +5% |
| large/load/model | 1236 | −1% | 0% | 🟢 **−13%** |
| large/output/data ᶜ | 0.07 | 0% | +14% | 0% |
| large/output/dispose | 44.5 | +4% | −1% | −4% |
| large/output/toJSON | 96.5 | −3% | +1% | 🟢 **−13%** |
| manyPages/load/model | 1212 | 0% | 0% | −3% |
| manyPages/pages/last ᶜ | 8.51 | −27% | +5% | 0% |
| manyPages/pages/locale | 24 | 0% | +1% | −3% |
| manyPages/pages/next10 | 54.7 | −1% | +1% | −1% |
| manyPages/pages/prev | 28.9 | +3% | −5% | 0% |
| manyPages/pages/preview | 1238 | −1% | +1% | +3% |
| manyPages/pages/validate | 62.5 | 0% | +1% | 0% |
| records-10k/load/data | 496 | −1% | 🟢 **−27%** | 🟢 **−60%** |
| records-10k/load/model | 79.6 | +1% | +1% | 🟢 **−36%** |
| records-10k/output/data ᶜ | 0.07 | 0% | 0% | 0% |
| records-10k/output/dispose ᶜ | 10.3 | +6% | −3% | −8% |
| records-10k/output/toJSON | 33 | +1% | 0% | 🟢 **−10%** |
| records-10k/records/add-row@orders | 218 | 0% | 🟢 **−17%** | 🟢 **−22%** |
| records-10k/records/edit-cell@orders | 282 | +2% | 🟢 **−13%** | 🟢 **−17%** |
| records-10k/records/filter-change@orders | 344 | −1% | 🟢 **−13%** | 🟢 **−13%** |
| records-10k/records/filter-clear@orders | 335 | +1% | 🟢 **−14%** | 🟢 **−16%** |
| records-10k/records/filter-set@orders | 340 | +1% | 🟢 **−14%** | 🟢 **−13%** |
| records-10k/records/first-visit@orders | 345 | −2% | 🟢 **−13%** | 🟢 **−13%** |
| records-10k/records/last@orders | 123 | 0% | 🟢 **−30%** | 🟢 **−27%** |
| records-10k/records/next@orders | 285 | +2% | 🟢 **−25%** | 🟢 **−22%** |
| records-10k/records/prev@orders | 129 | −2% | 🟢 **−29%** | 🟢 **−25%** |
| records-10k/records/remove-row@orders | 495 | 0% | 🟢 **−16%** | 🟢 **−57%** |
| records-10k/records/sort-1@orders | 190 | 0% | 🟢 **−28%** | 🟢 **−25%** |
| records-10k/records/sort-3@orders | 162 | 0% | 🟢 **−24%** | 🟢 **−23%** |
| records-10k/records/sort-reverse@orders | 130 | 0% | 🟢 **−28%** | 🟢 **−25%** |
| records-1k/load/data | 149 | +3% | 🟢 **−18%** | 🟢 **−24%** |
| records-1k/load/model | 98.6 | +1% | +2% | 🟢 **−33%** |
| records-1k/records/filter-set@orders | 355 | +1% | −2% | −7% |
| records-1k/records/next@orders | 110 | +3% | 🟢 **−13%** | 🟢 **−11%** |
| records-1k/records/next@ordersPanel | 36.8 | 0% | +2% | +2% |
| records-1k/records/sort-1@orders | 53.3 | −2% | −8% | 🟢 **−10%** |
| records-1k/records/sort-1@ordersPanel | 23.5 | +2% | +1% | +1% |
| records-plain/records/next@panelsPaged | 20 | 0% | 0% | +5% |
| records-plain/records/sort-1@orders30 | 55 | +3% | +1% | −6% |
| records-plain/records/sort-1@ordersPaged | 22.4 | −5% | −1% | −2% |
| records-plain/records/sort-1@panels30 | 35.9 | −2% | +2% | −2% |
| records-plain/records/sort-1@panelsPaged | 20.7 | −2% | 0% | 0% |
| records-walk/answer/panels | 12.3 | +4% | −11% | 🟢 **−71%** |
| records-walk/answer/rows | 14.8 | +1% | −2% | 🟢 **−78%** |
| slotForm/answer/cell | 1036 | −1% | 0% | n/a¹ |
| slotForm/answer/count-off | 1077 | 0% | −1% | 🟢 **−77%** |
| slotForm/answer/count-on | 822 | −1% | −1% | 🟢 **−57%** |
| slotForm/answer/count-up | 740 | −1% | 0% | 🟢 **−83%** |
| slotForm/answer/row-cell | 1790 | 0% | −2% | n/a¹ |
| slotForm/answer/screen | 143 | 0% | +1% | 🟢 **−38%** |
| slotForm/answer/shared-name | 1272 | 0% | +1% | n/a¹ |
| slotForm/answer/slot-question | 577 | +1% | −1% | 🟢 **−37%** |
| slotForm/answer/type | 526 | 0% | +3% | 🟢 **−17%** |
| slotForm/load/data | 1535 | 0% | 0% | n/a² |
| slotForm/load/data-again | 1030 | +1% | 0% | 🟢 **−94%** |
| slotForm/load/merge | 357 | −1% | +1% | 🟢 **−42%** |
| slotForm/load/model | 3697 | 0% | −1% | −6% |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| records-10k/load/data | −27% | −30%..−24% | −27% | −27% | −24% | −27% | −28% | 🟢 |
| records-10k/records/add-row@orders | −17% | −19%..−16% | −17% | −17% | −17% | −19% | −17% | 🟢 |
| records-10k/records/edit-cell@orders | −13% | −19%..−8% | −12% | −11% | −16% | −12% | −16% | 🟢 |
| records-10k/records/filter-change@orders | −13% | −18%..−9% | −14% | −13% | −11% | −17% | −14% | 🟢 |
| records-10k/records/filter-clear@orders | −14% | −16%..−13% | −14% | −16% | −15% | −14% | −14% | 🟢 |
| records-10k/records/filter-set@orders | −14% | −14%..−13% | −14% | −13% | −13% | −14% | −14% | 🟢 |
| records-10k/records/first-visit@orders | −13% | −16%..−11% | −14% | −15% | −15% | −14% | −12% | 🟢 |
| records-10k/records/last@orders | −30% | −33%..−27% | −28% | −31% | −30% | −29% | −32% | 🟢 |
| records-10k/records/next@orders | −25% | −32%..−19% | −27% | −29% | −22% | −28% | −23% | 🟢 |
| records-10k/records/prev@orders | −29% | −30%..−27% | −29% | −29% | −28% | −29% | −27% | 🟢 |
| records-10k/records/remove-row@orders | −16% | −18%..−15% | −16% | −16% | −17% | −17% | −16% | 🟢 |
| records-10k/records/sort-1@orders | −28% | −29%..−27% | −29% | −28% | −27% | −28% | −28% | 🟢 |
| records-10k/records/sort-3@orders | −24% | −27%..−21% | −23% | −25% | −25% | −22% | −25% | 🟢 |
| records-10k/records/sort-reverse@orders | −28% | −32%..−25% | −26% | −28% | −29% | −29% | −30% | 🟢 |
| records-1k/load/data | −18% | −22%..−15% | −16% | −18% | −20% | −20% | −20% | 🟢 |
| records-1k/records/next@orders | −13% | −16%..−9% | −13% | −12% | −14% | −10% | −13% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −46% | −52%..−41% | −51% | −46% | −44% | −47% | −45% | 🟢 |
| calculations/answer/next3 | −60% | −61%..−58% | −60% | −60% | −59% | −59% | −60% | 🟢 |
| calculations/load/model | −23% | −25%..−20% | −22% | −21% | −22% | −24% | −23% | 🟢 |
| complexLogic/answer/first | −30% | −40%..−19% | −27% | −38% | −29% | −25% | −31% | 🟢 |
| complexLogic/answer/next3 | −19% | −29%..−11% | −19% | −18% | −19% | −18% | −28% | 🟢 |
| complexLogic/output/dispose | +9% | −12%..+44% | +3% | +6% | +12% | +39% | +8% | 🔴 |
| expressions/answer/next3 | −14% | −24%..+8% | −5% | −22% | −6% | −10% | −4% | 🔴 |
| large/load/model | −13% | −15%..−11% | −14% | −13% | −13% | −12% | −12% | 🟢 |
| large/output/toJSON | −13% | −20%..−5% | −16% | −13% | −14% | −7% | −13% | 🟢 |
| records-10k/load/data | −60% | −62%..−57% | −60% | −59% | −58% | −60% | −61% | 🟢 |
| records-10k/load/model | −36% | −39%..−33% | −36% | −34% | −36% | −36% | −38% | 🟢 |
| records-10k/output/toJSON | −10% | −14%..−6% | −7% | −10% | −12% | −11% | −10% | 🟢 |
| records-10k/records/add-row@orders | −22% | −25%..−16% | −17% | −23% | −22% | −21% | −20% | 🟢 |
| records-10k/records/edit-cell@orders | −17% | −18%..−15% | −16% | −15% | −17% | −16% | −17% | 🟢 |
| records-10k/records/filter-change@orders | −13% | −14%..−12% | −14% | −13% | −13% | −13% | −13% | 🟢 |
| records-10k/records/filter-clear@orders | −16% | −18%..−14% | −17% | −16% | −16% | −17% | −14% | 🟢 |
| records-10k/records/filter-set@orders | −13% | −15%..−10% | −14% | −13% | −14% | −11% | −12% | 🟢 |
| records-10k/records/first-visit@orders | −13% | −16%..−9% | −13% | −10% | −15% | −13% | −12% | 🟢 |
| records-10k/records/last@orders | −27% | −29%..−24% | −26% | −28% | −25% | −27% | −27% | 🟢 |
| records-10k/records/next@orders | −22% | −27%..−17% | −21% | −23% | −21% | −19% | −25% | 🟢 |
| records-10k/records/prev@orders | −25% | −30%..−20% | −27% | −23% | −28% | −25% | −23% | 🟢 |
| records-10k/records/remove-row@orders | −57% | −57%..−56% | −57% | −57% | −56% | −56% | −56% | 🟢 |
| records-10k/records/sort-1@orders | −25% | −27%..−23% | −24% | −26% | −25% | −24% | −25% | 🟢 |
| records-10k/records/sort-3@orders | −23% | −25%..−21% | −24% | −22% | −24% | −22% | −24% | 🟢 |
| records-10k/records/sort-reverse@orders | −25% | −27%..−24% | −25% | −25% | −25% | −26% | −26% | 🟢 |
| records-1k/load/data | −24% | −28%..−21% | −22% | −27% | −25% | −24% | −24% | 🟢 |
| records-1k/load/model | −33% | −36%..−31% | −34% | −32% | −34% | −35% | −32% | 🟢 |
| records-1k/records/next@orders | −11% | −14%..−7% | −13% | −12% | −10% | −11% | −8% | 🟢 |
| records-1k/records/sort-1@orders | −10% | −15%..−4% | −7% | −9% | −12% | −6% | −12% | 🟢 |
| records-walk/answer/panels | −71% | −73%..−70% | −71% | −71% | −72% | −70% | −72% | 🟢 |
| records-walk/answer/rows | −78% | −79%..−76% | −77% | −78% | −77% | −78% | −78% | 🟢 |
| slotForm/answer/count-off | −77% | −78%..−77% | −77% | −77% | −78% | −78% | −77% | 🟢 |
| slotForm/answer/count-on | −57% | −58%..−56% | −58% | −58% | −56% | −57% | −57% | 🟢 |
| slotForm/answer/count-up | −83% | −85%..−82% | −84% | −84% | −83% | −83% | −83% | 🟢 |
| slotForm/answer/screen | −38% | −46%..−26% | −28% | −37% | −41% | −38% | −37% | 🟢 |
| slotForm/answer/slot-question | −37% | −37%..−36% | −37% | −36% | −37% | −37% | −36% | 🟢 |
| slotForm/answer/type | −17% | −19%..−14% | −17% | −16% | −16% | −15% | −18% | 🟢 |
| slotForm/load/data-again | −94% | −94%..−93% | −94% | −94% | −94% | −94% | −94% | 🟢 |
| slotForm/load/merge | −42% | −44%..−38% | −43% | −42% | −41% | −40% | −40% | 🟢 |

## Counters (information)
- calculations/answer/first (30D): expressionRuns 184 → 182 (work)
- calculations/answer/next3 (30D): expressionRuns 526 → 522 (work)
- calculations/load/model (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work)
- complexLogic/answer/next3 (30D): conditionRuns 546 → 319 (work), expressionRuns 487 → 268 (work)
- complexLogic/load/model (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/model (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- records-10k/load/data (7D): expressionRuns 60746 → 40756 (work)
- records-10k/load/data (30D): conditionRuns 40040 → 20030 (work), expressionRuns 60770 → 40756 (work)
- records-10k/load/model (30D): expressionRuns 120 → 116 (work)
- records-10k/records/add-row@orders (7D): expressionRuns 20529 → 20129 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work)
- records-10k/records/edit-cell@orders (7D): expressionRuns 20784 → 20184 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/remove-row@orders (7D): expressionRuns 40592 → 40192 (work)
- records-10k/records/remove-row@orders (30D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40192 (work)
- records-1k/load/data (7D): expressionRuns 6746 → 4756 (work)
- records-1k/load/data (30D): conditionRuns 4040 → 2030 (work), expressionRuns 6770 → 4756 (work)
- records-1k/load/model (30D): expressionRuns 120 → 116 (work)
- records-walk/answer/panels (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- records-walk/answer/rows (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- slotForm/answer/count-off (30D): conditionRuns 10298 → 3807 (work), expressionRuns 16430 → 4034 (work), conditionsPasses 17 → 6 (work), surveyWrites 63 → 73 (work)
- slotForm/answer/count-on (30D): conditionRuns 5950 → 3788 (work), expressionRuns 6892 → 3975 (work), conditionsPasses 7 → 5 (work), surveyWrites 55 → 71 (work)
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2810 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 254 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1964 (work)
- slotForm/load/data-again (30D): conditionRuns 25525 → 1977 (work), expressionRuns 65152 → 2224 (work), conditionsPasses 67 → 3 (work), surveyWrites 214 → 167 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 1136 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3740 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
