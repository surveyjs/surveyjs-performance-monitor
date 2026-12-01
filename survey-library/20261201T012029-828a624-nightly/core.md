# survey-library · core · 01.12.2026 01:20 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/46552525451

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 23.1 | 🟢 **−53%** | 🟢 **−55%** | 🟢 **−60%** |
| calculations/answer/next3 | 106 | 🟢 **−52%** | 🟢 **−51%** | 🟢 **−58%** |
| calculations/load/model | 215 | 🟢 **−22%** | 🟢 **−24%** | 🟢 **−21%** |
| complexLogic/answer/first | 274 | −1% | −2% | +7% |
| complexLogic/answer/next3 | 505 | −4% | −7% | −8% |
| complexLogic/load/design | 1264 | +1% | −2% | +4% |
| complexLogic/load/model | 2287 | 0% | 0% | +6% |
| complexLogic/output/data ᶜ | 0.61 | +3% | +3% | +2% |
| complexLogic/output/dispose | 52.4 | −2% | −2% | +13% |
| complexLogic/output/toJSON | 72.9 | −1% | 0% | 0% |
| expressions/answer/first | 1166 | +1% | 🟢 **−11%** | +3% |
| expressions/answer/next3 | 2296 | −1% | 🟢 **−16%** | −3% |
| expressions/load/model | 7504 | 0% | −5% | −4% |
| large/load/design | 814 | +4% | +2% | 🔴 **+13%** |
| large/load/model | 1047 | 0% | −4% | 🟢 **−12%** |
| large/output/data ᶜ | 0.07 | 0% | −12% | −7% |
| large/output/dispose | 53.4 | +2% | 0% | +3% |
| large/output/toJSON | 94.8 | −2% | −6% | −10% |
| manyPages/load/model | 1166 | −1% | −1% | −3% |
| manyPages/pages/last ᶜ | 8.29 | +2% | −6% | +2% |
| manyPages/pages/locale | 28.2 | −2% | 0% | +1% |
| manyPages/pages/next10 | 77.8 | 0% | −1% | 0% |
| manyPages/pages/prev | 25.2 | +1% | +1% | +2% |
| manyPages/pages/preview | 932 | +1% | −2% | +5% |
| manyPages/pages/validate | 59.7 | +3% | −6% | +2% |
| records-10k/load/data | 978 | +1% | +1% | 🟢 **−30%** |
| records-10k/load/model | 111 | 0% | −3% | 🟢 **−33%** |
| records-10k/output/data ᶜ | 0.1 | 0% | 0% | 0% |
| records-10k/output/dispose ᶜ | 8.64 | −8% | +13% | −1% |
| records-10k/output/toJSON | 21 | 0% | −3% | −1% |
| records-10k/records/add-row@orders | 387 | 0% | +2% | +2% |
| records-10k/records/edit-cell@orders | 455 | +1% | +2% | +3% |
| records-10k/records/filter-change@orders | 388 | 0% | +1% | 🟢 **−9%** |
| records-10k/records/filter-clear@orders | 632 | 0% | +1% | 🟢 **−12%** |
| records-10k/records/filter-set@orders | 402 | 0% | +1% | 🟢 **−9%** |
| records-10k/records/first-visit@orders | 411 | +2% | +1% | −9% |
| records-10k/records/last@orders | 193 | +2% | +5% | 🟢 **−53%** |
| records-10k/records/next@orders | 203 | +1% | +2% | 🟢 **−57%** |
| records-10k/records/prev@orders | 179 | +3% | +5% | 🟢 **−58%** |
| records-10k/records/remove-row@orders | 1000 | +1% | 0% | 🟢 **−38%** |
| records-10k/records/sort-1@orders | 189 | +1% | +6% | 🟢 **−57%** |
| records-10k/records/sort-3@orders | 220 | +1% | +2% | 🟢 **−53%** |
| records-10k/records/sort-reverse@orders | 191 | 0% | +3% | 🟢 **−56%** |
| records-1k/load/data | 366 | +1% | +5% | −6% |
| records-1k/load/model | 62.8 | −2% | −4% | 🟢 **−34%** |
| records-1k/records/filter-set@orders | 251 | −1% | −1% | 🟢 **−18%** |
| records-1k/records/next@orders | 73.2 | −2% | 0% | 🟢 **−78%** |
| records-1k/records/next@ordersPanel | 22.5 | −6% | 0% | 🟢 **−72%** |
| records-1k/records/sort-1@orders | 56.5 | +1% | +3% | 🟢 **−79%** |
| records-1k/records/sort-1@ordersPanel | 38.2 | 0% | 0% | 🟢 **−67%** |
| records-plain/records/next@panelsPaged | 34.9 | −1% | +2% | 🟢 **−61%** |
| records-plain/records/sort-1@orders30 | 49.9 | −1% | +1% | 🟢 **−86%** |
| records-plain/records/sort-1@ordersPaged | 22.7 | 0% | +3% | 🟢 **−78%** |
| records-plain/records/sort-1@panels30 | 44.5 | +2% | +1% | 🟢 **−63%** |
| records-plain/records/sort-1@panelsPaged | 20.5 | +3% | 0% | 🟢 **−53%** |
| slotForm/answer/cell | 1650 | 🟢 **−73%** | n/a¹ | n/a¹ |
| slotForm/answer/count-off | 1426 | 🟢 **−62%** | 🟢 **−64%** | 🟢 **−66%** |
| slotForm/answer/count-on | 1162 | 🟢 **−29%** | 🟢 **−32%** | 🟢 **−37%** |
| slotForm/answer/count-up | 1029 | 🟢 **−72%** | 🟢 **−74%** | 🟢 **−73%** |
| slotForm/answer/row-cell | 1209 | 🟢 **−73%** | 🟢 **−74%** | 🟢 **−74%** |
| slotForm/answer/screen | 266 | +2% | −4% | +2% |
| slotForm/answer/shared-name | 1237 | 🟢 **−80%** | 🟢 **−80%** | 🟢 **−80%** |
| slotForm/answer/slot-question | 747 | 0% | −4% | −3% |
| slotForm/answer/type | 693 | −5% | 🟢 **−13%** | 🟢 **−11%** |
| slotForm/load/data | 2353 | n/a² | n/a² | n/a² |
| slotForm/load/data-again | 1456 | 🟢 **−91%** | 🟢 **−92%** | 🟢 **−92%** |
| slotForm/load/merge | 577 | −5% | −8% | −5% |
| slotForm/load/model | 3717 | −3% | −5% | −2% |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −53% | −59%..−46% | −52% | −53% | −50% | −58% | −52% | 🟢 |
| calculations/answer/next3 | −52% | −55%..−46% | −53% | −47% | −52% | −52% | −50% | 🟢 |
| calculations/load/model | −22% | −23%..−21% | −21% | −22% | −22% | −23% | −22% | 🟢 |
| slotForm/answer/cell | −73% | −73%..−72% | −73% | −73% | −72% | −73% | −73% | 🟢 |
| slotForm/answer/count-off | −62% | −63%..−62% | −62% | −62% | −62% | −63% | −63% | 🟢 |
| slotForm/answer/count-on | −29% | −30%..−26% | −27% | −29% | −27% | −28% | −28% | 🟢 |
| slotForm/answer/count-up | −72% | −73%..−71% | −72% | −72% | −73% | −72% | −72% | 🟢 |
| slotForm/answer/row-cell | −73% | −74%..−73% | −73% | −73% | −73% | −73% | −73% | 🟢 |
| slotForm/answer/shared-name | −80% | −80%..−79% | −80% | −80% | −79% | −80% | −80% | 🟢 |
| slotForm/load/data-again | −91% | −92%..−91% | −91% | −91% | −91% | −91% | −91% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −55% | −59%..−50% | −58% | −55% | −55% | −52% | −54% | 🟢 |
| calculations/answer/next3 | −51% | −56%..−48% | −51% | −50% | −52% | −51% | −55% | 🟢 |
| calculations/load/model | −24% | −25%..−22% | −23% | −23% | −23% | −24% | −24% | 🟢 |
| expressions/answer/first | −11% | −16%..−7% | −11% | −10% | −15% | −9% | −12% | 🟢 |
| expressions/answer/next3 | −16% | −26%..−2% | −24% | −14% | −13% | −11% | −11% | 🟢 |
| slotForm/answer/count-off | −64% | −65%..−63% | −65% | −64% | −65% | −64% | −65% | 🟢 |
| slotForm/answer/count-on | −32% | −34%..−30% | −32% | −32% | −32% | −33% | −31% | 🟢 |
| slotForm/answer/count-up | −74% | −76%..−72% | −74% | −74% | −73% | −76% | −73% | 🟢 |
| slotForm/answer/row-cell | −74% | −75%..−73% | −74% | −74% | −74% | −73% | −74% | 🟢 |
| slotForm/answer/shared-name | −80% | −81%..−80% | −80% | −81% | −81% | −80% | −80% | 🟢 |
| slotForm/answer/type | −13% | −18%..−9% | −15% | −16% | −11% | −11% | −14% | 🟢 |
| slotForm/load/data-again | −92% | −92%..−92% | −92% | −92% | −92% | −92% | −92% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −60% | −63%..−55% | −57% | −59% | −61% | −62% | −58% | 🟢 |
| calculations/answer/next3 | −58% | −59%..−55% | −57% | −56% | −57% | −57% | −59% | 🟢 |
| calculations/load/model | −21% | −23%..−19% | −20% | −21% | −22% | −22% | −20% | 🟢 |
| complexLogic/output/dispose | +13% | −7%..+43% | +8% | +13% | +17% | +5% | +37% | 🔴 |
| large/load/design | +13% | +6%..+19% | +9% | +14% | +13% | +16% | +9% | 🟢 |
| large/load/model | −12% | −13%..−10% | −12% | −12% | −11% | −12% | −11% | 🟢 |
| large/output/toJSON | −10% | −17%..−2% | −8% | −16% | −9% | −9% | −8% | 🔴 |
| records-10k/load/data | −30% | −31%..−30% | −30% | −30% | −30% | −31% | −30% | 🟢 |
| records-10k/load/model | −33% | −35%..−30% | −32% | −32% | −34% | −31% | −33% | 🟢 |
| records-10k/records/filter-change@orders | −9% | −17%..−3% | −12% | −6% | −7% | −11% | −14% | 🟢 |
| records-10k/records/filter-clear@orders | −12% | −13%..−10% | −12% | −12% | −11% | −13% | −11% | 🟢 |
| records-10k/records/filter-set@orders | −9% | −11%..−8% | −9% | −10% | −10% | −9% | −9% | 🟢 |
| records-10k/records/last@orders | −53% | −55%..−52% | −53% | −53% | −54% | −53% | −54% | 🟢 |
| records-10k/records/next@orders | −57% | −60%..−54% | −56% | −56% | −58% | −56% | −59% | 🟢 |
| records-10k/records/prev@orders | −58% | −60%..−55% | −57% | −59% | −59% | −58% | −56% | 🟢 |
| records-10k/records/remove-row@orders | −38% | −39%..−38% | −38% | −39% | −38% | −38% | −39% | 🟢 |
| records-10k/records/sort-1@orders | −57% | −58%..−55% | −57% | −57% | −57% | −57% | −55% | 🟢 |
| records-10k/records/sort-3@orders | −53% | −54%..−51% | −53% | −54% | −52% | −53% | −52% | 🟢 |
| records-10k/records/sort-reverse@orders | −56% | −58%..−54% | −55% | −56% | −55% | −56% | −58% | 🟢 |
| records-1k/load/model | −34% | −38%..−29% | −32% | −37% | −31% | −33% | −35% | 🟢 |
| records-1k/records/filter-set@orders | −18% | −19%..−17% | −18% | −18% | −18% | −17% | −19% | 🟢 |
| records-1k/records/next@orders | −78% | −79%..−78% | −78% | −78% | −78% | −78% | −78% | 🟢 |
| records-1k/records/next@ordersPanel | −72% | −73%..−70% | −72% | −73% | −72% | −71% | −71% | 🟢 |
| records-1k/records/sort-1@orders | −79% | −80%..−78% | −79% | −79% | −78% | −79% | −79% | 🟢 |
| records-1k/records/sort-1@ordersPanel | −67% | −68%..−66% | −67% | −67% | −66% | −67% | −68% | 🟢 |
| records-plain/records/next@panelsPaged | −61% | −62%..−60% | −61% | −61% | −61% | −62% | −61% | 🟢 |
| records-plain/records/sort-1@orders30 | −86% | −87%..−85% | −86% | −87% | −86% | −86% | −85% | 🟢 |
| records-plain/records/sort-1@ordersPaged | −78% | −80%..−76% | −78% | −79% | −78% | −79% | −77% | 🟢 |
| records-plain/records/sort-1@panels30 | −63% | −65%..−59% | −63% | −63% | −60% | −64% | −63% | 🟢 |
| records-plain/records/sort-1@panelsPaged | −53% | −56%..−52% | −54% | −55% | −55% | −52% | −55% | 🟢 |
| slotForm/answer/count-off | −66% | −68%..−64% | −66% | −67% | −64% | −67% | −66% | 🟢 |
| slotForm/answer/count-on | −37% | −41%..−34% | −37% | −40% | −38% | −37% | −36% | 🟢 |
| slotForm/answer/count-up | −73% | −75%..−70% | −74% | −72% | −73% | −73% | −71% | 🟢 |
| slotForm/answer/row-cell | −74% | −74%..−73% | −73% | −74% | −74% | −74% | −74% | 🟢 |
| slotForm/answer/shared-name | −80% | −81%..−79% | −81% | −80% | −81% | −80% | −80% | 🟢 |
| slotForm/answer/type | −11% | −15%..−7% | −12% | −14% | −9% | −10% | −9% | 🟢 |
| slotForm/load/data-again | −92% | −92%..−92% | −92% | −92% | −92% | −92% | −92% | 🟢 |

## Counters (information)
- records-10k/load/data (30D): conditionRuns 40085 → 40040 (work), expressionRuns 60860 → 60770 (work)
- records-10k/records/last@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/prev@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-1@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-3@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-10k/records/sort-reverse@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 20050 → 20010 (work), rowsCreated 20 → 0 (work)
- records-1k/load/data (30D): conditionRuns 4085 → 4040 (work), expressionRuns 6860 → 6770 (work)
- records-1k/records/next@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 2050 → 2010 (work), rowsCreated 20 → 0 (work)
- records-1k/records/next@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work)
- records-1k/records/sort-1@orders (30D): conditionRuns 40 → 20 (work), expressionRuns 2050 → 2010 (work), rowsCreated 20 → 0 (work)
- records-1k/records/sort-1@ordersPanel (30D): conditionRuns 20 → 10 (work), expressionRuns 40 → 20 (work), panelsCreated 10 → 0 (work)
- records-plain/records/next@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work)
- records-plain/records/sort-1@orders30 (30D): expressionRuns 60 → 30 (work), rowsCreated 30 → 0 (work)
- records-plain/records/sort-1@ordersPaged (30D): expressionRuns 1010 → 1000 (work), rowsCreated 10 → 0 (work)
- records-plain/records/sort-1@panels30 (30D): expressionRuns 60 → 30 (work), panelsCreated 30 → 0 (work)
- records-plain/records/sort-1@panelsPaged (30D): expressionRuns 1010 → 1000 (work), panelsCreated 10 → 0 (work)
- slotForm/answer/cell (1D): conditionRuns 6860 → 1715 (work), expressionRuns 18052 → 3811 (work), conditionsPasses 20 → 5 (work)
- slotForm/answer/count-off (1D): conditionRuns 10298 → 8235 (work), expressionRuns 16430 → 6005 (work), conditionsPasses 17 → 6 (work)
- slotForm/answer/count-off (7D): conditionRuns 10298 → 8235 (work), expressionRuns 16430 → 6005 (work), conditionsPasses 17 → 6 (work)
- slotForm/answer/count-off (30D): conditionRuns 10298 → 8235 (work), expressionRuns 16430 → 6005 (work), conditionsPasses 17 → 6 (work)
- slotForm/answer/count-on (1D): conditionRuns 5950 → 6632 (work), expressionRuns 6892 → 4999 (work), conditionsPasses 7 → 5 (work)
- slotForm/answer/count-on (7D): conditionRuns 5950 → 6632 (work), expressionRuns 6892 → 4999 (work), conditionsPasses 7 → 5 (work)
- slotForm/answer/count-on (30D): conditionRuns 5950 → 6632 (work), expressionRuns 6892 → 4999 (work), conditionsPasses 7 → 5 (work)
- slotForm/answer/count-up (1D): conditionRuns 6675 → 1530 (work), expressionRuns 18078 → 3837 (work), conditionsPasses 20 → 5 (work)
- slotForm/answer/count-up (7D): conditionRuns 6675 → 1530 (work), expressionRuns 18078 → 3837 (work), conditionsPasses 20 → 5 (work)
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1530 (work), expressionRuns 18078 → 3837 (work), conditionsPasses 20 → 5 (work)
- slotForm/answer/row-cell (1D): conditionRuns 6860 → 1715 (work), expressionRuns 19110 → 4869 (work), conditionsPasses 20 → 5 (work)
- slotForm/answer/row-cell (7D): conditionRuns 6860 → 1715 (work), expressionRuns 19110 → 4869 (work), conditionsPasses 20 → 5 (work)
- slotForm/answer/row-cell (30D): conditionRuns 6860 → 1715 (work), expressionRuns 19110 → 4869 (work), conditionsPasses 20 → 5 (work)
- slotForm/answer/shared-name (1D): conditionRuns 9299 → 1753 (work), expressionRuns 25178 → 4047 (work), conditionsPasses 29 → 7 (work)
- slotForm/answer/shared-name (7D): conditionRuns 9299 → 1753 (work), expressionRuns 25178 → 4047 (work), conditionsPasses 29 → 7 (work)
- slotForm/answer/shared-name (30D): conditionRuns 9299 → 1753 (work), expressionRuns 25178 → 4047 (work), conditionsPasses 29 → 7 (work)
- slotForm/load/data-again (1D): conditionRuns 25525 → 4845 (work), expressionRuns 65152 → 3369 (work), conditionsPasses 67 → 3 (work)
- slotForm/load/data-again (7D): conditionRuns 25525 → 4845 (work), expressionRuns 65152 → 3369 (work), conditionsPasses 67 → 3 (work)
- slotForm/load/data-again (30D): conditionRuns 25525 → 4845 (work), expressionRuns 65152 → 3369 (work), conditionsPasses 67 → 3 (work)

Δ = today / build − 1.
