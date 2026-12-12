# survey-library · core · 12.12.2026 01:11 UTC

> run: https://github.com/surveyjs/surveyjs-performance-monitor/actions/runs/48911106080

| scenario | today, ms | 1D | 7D | 30D |
|---|--:|--:|--:|--:|
| calculations/answer/first | 42.8 | +3% | 0% | 🟢 **−52%** |
| calculations/answer/next3 | 88.8 | +2% | −1% | 🟢 **−57%** |
| calculations/load/model | 293 | +1% | +2% | 🟢 **−22%** |
| complexLogic/answer/first | 169 | 🟢 **−14%** | 🟢 **−14%** | 🟢 **−39%** |
| complexLogic/answer/next3 | 372 | 🟢 **−17%** | −12% | 🟢 **−24%** |
| complexLogic/load/design | 1590 | 🟢 **−22%** | 🟢 **−22%** | 🟢 **−23%** |
| complexLogic/load/model | 1963 | 🟢 **−23%** | 🟢 **−22%** | 🟢 **−26%** |
| complexLogic/output/data ᶜ | 0.33 | −9% | −3% | +6% |
| complexLogic/output/dispose | 48.8 | 🟢 **−28%** | 🟢 **−27%** | 🟢 **−24%** |
| complexLogic/output/toJSON | 79.7 | −7% | −6% | −9% |
| expressions/answer/first | 756 | +2% | −1% | 🟢 **−10%** |
| expressions/answer/next3 | 2135 | 0% | 0% | −9% |
| expressions/load/model | 7566 | −1% | 0% | −1% |
| large/load/design | 450 | −1% | 0% | +5% |
| large/load/model | 698 | +2% | +1% | 🟢 **−13%** |
| large/output/data ᶜ | 0.04 | 0% | 0% | −20% |
| large/output/dispose | 39.5 | −3% | −3% | 0% |
| large/output/toJSON | 97.9 | 0% | −1% | 🟢 **−13%** |
| manyPages/load/model | 738 | −1% | 0% | −5% |
| manyPages/pages/last ᶜ | 8.41 | +7% | +2% | +2% |
| manyPages/pages/locale | 31.8 | +2% | +1% | +1% |
| manyPages/pages/next10 | 55.7 | 0% | +2% | +1% |
| manyPages/pages/prev | 38.1 | −1% | −1% | +4% |
| manyPages/pages/preview | 1136 | −1% | −3% | −1% |
| manyPages/pages/validate | 92.7 | −3% | +1% | +2% |
| records-10k/load/data | 499 | +1% | 🟢 **−14%** | 🟢 **−60%** |
| records-10k/load/model | 112 | 0% | +1% | 🟢 **−32%** |
| records-10k/output/data ᶜ | 0.12 | +10% | +9% | 0% |
| records-10k/output/dispose ᶜ | 9.49 | 0% | −1% | +1% |
| records-10k/output/toJSON | 22.2 | +4% | +4% | −1% |
| records-10k/records/add-row@orders | 218 | 0% | 🟢 **−16%** | 🟢 **−20%** |
| records-10k/records/edit-cell@orders | 282 | +2% | 🟢 **−11%** | 🟢 **−13%** |
| records-10k/records/filter-change@orders | 351 | +4% | 🟢 **−12%** | 🟢 **−12%** |
| records-10k/records/filter-clear@orders | 545 | +1% | 🟢 **−14%** | 🟢 **−16%** |
| records-10k/records/filter-set@orders | 343 | +1% | 🟢 **−12%** | 🟢 **−13%** |
| records-10k/records/first-visit@orders | 364 | +2% | 🟢 **−11%** | 🟢 **−12%** |
| records-10k/records/last@orders | 127 | +5% | 🟢 **−24%** | 🟢 **−24%** |
| records-10k/records/next@orders | 278 | +2% | 🟢 **−22%** | 🟢 **−18%** |
| records-10k/records/prev@orders | 249 | +4% | 🟢 **−23%** | 🟢 **−20%** |
| records-10k/records/remove-row@orders | 634 | +1% | 🟢 **−14%** | 🟢 **−55%** |
| records-10k/records/sort-1@orders | 140 | +3% | 🟢 **−23%** | 🟢 **−23%** |
| records-10k/records/sort-3@orders | 170 | +2% | 🟢 **−19%** | 🟢 **−20%** |
| records-10k/records/sort-reverse@orders | 140 | −1% | 🟢 **−24%** | 🟢 **−23%** |
| records-1k/load/data | 151 | −2% | 🟢 **−12%** | 🟢 **−25%** |
| records-1k/load/model | 64.2 | +4% | +1% | 🟢 **−34%** |
| records-1k/records/filter-set@orders | 246 | 0% | −3% | −9% |
| records-1k/records/next@orders | 65.6 | −1% | −10% | −8% |
| records-1k/records/next@ordersPanel | 39.1 | 0% | −4% | +2% |
| records-1k/records/sort-1@orders | 54.4 | +3% | 🟢 **−12%** | 🟢 **−10%** |
| records-1k/records/sort-1@ordersPanel | 28.8 | +1% | 0% | +1% |
| records-plain/records/next@panelsPaged | 20.2 | +3% | +3% | +8% |
| records-plain/records/sort-1@orders30 | 34.9 | +1% | −1% | −3% |
| records-plain/records/sort-1@ordersPaged | 21.7 | +2% | +3% | −4% |
| records-plain/records/sort-1@panels30 | 32.8 | 0% | −2% | −3% |
| records-plain/records/sort-1@panelsPaged | 38.4 | 0% | +5% | +3% |
| records-walk/answer/panels | 14 | −4% | −1% | 🟢 **−66%** |
| records-walk/answer/rows | 24.4 | +1% | +2% | 🟢 **−73%** |
| slotForm/answer/cell | 821 | 🟢 **−22%** | 🟢 **−18%** | n/a¹ |
| slotForm/answer/count-off | 660 | 🟢 **−25%** | 🟢 **−24%** | 🟢 **−84%** |
| slotForm/answer/count-on | 1067 | 🟢 **−22%** | 🟢 **−21%** | n/a¹ |
| slotForm/answer/count-up | 582 | 🟢 **−24%** | 🟢 **−25%** | 🟢 **−88%** |
| slotForm/answer/row-cell | 797 | 🟢 **−22%** | 🟢 **−22%** | 🟢 **−85%** |
| slotForm/answer/screen | 118 | 🟢 **−25%** | 🟢 **−27%** | 🟢 **−53%** |
| slotForm/answer/shared-name | 568 | 🟢 **−24%** | 🟢 **−25%** | 🟢 **−91%** |
| slotForm/answer/slot-question | 344 | 🟢 **−23%** | 🟢 **−25%** | 🟢 **−54%** |
| slotForm/answer/type | 310 | 🟢 **−34%** | 🟢 **−35%** | 🟢 **−49%** |
| slotForm/load/data | 889 | 🟢 **−34%** | 🟢 **−34%** | n/a² |
| slotForm/load/data-again | 843 | 🟢 **−28%** | 🟢 **−28%** | 🟢 **−95%** |
| slotForm/load/merge | 246 | 🟢 **−31%** | 🟢 **−31%** | 🟢 **−58%** |
| slotForm/load/model | 1697 | 🟢 **−29%** | 🟢 **−29%** | 🟢 **−34%** |

n/a:
- ¹ timeout 300 s
- ² Error: check failed: the loaded answers are there, lost: q11, q12, q13, q14, q15

🔴 slower · 🟢 faster: a change of 10% or more whose 99% interval over the repeats clears 2% and 2 ms
ᶜ counter-only: the time is for reference; judged by leak and heap counters
confirmed: 🟢 the 99% interval clears 2% and 2 ms · 🔴 it does not (its time is not judged)

## Repeats 1D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −14% | −18%..−10% | −13% | −14% | −15% | −16% | −11% | 🟢 |
| complexLogic/answer/next3 | −17% | −22%..−12% | −19% | −14% | −19% | −14% | −20% | 🟢 |
| complexLogic/load/design | −22% | −25%..−21% | −23% | −22% | −22% | −23% | −24% | 🟢 |
| complexLogic/load/model | −23% | −24%..−22% | −23% | −23% | −23% | −22% | −24% | 🟢 |
| complexLogic/output/dispose | −28% | −32%..−21% | −29% | −28% | −27% | −28% | −22% | 🟢 |
| slotForm/answer/cell | −22% | −26%..−20% | −22% | −21% | −23% | −23% | −25% | 🟢 |
| slotForm/answer/count-off | −25% | −27%..−23% | −24% | −24% | −25% | −24% | −26% | 🟢 |
| slotForm/answer/count-on | −22% | −23%..−19% | −21% | −20% | −22% | −22% | −21% | 🟢 |
| slotForm/answer/count-up | −24% | −26%..−23% | −25% | −25% | −24% | −24% | −23% | 🟢 |
| slotForm/answer/row-cell | −22% | −25%..−19% | −23% | −22% | −24% | −20% | −22% | 🟢 |
| slotForm/answer/screen | −25% | −28%..−22% | −24% | −25% | −24% | −27% | −26% | 🟢 |
| slotForm/answer/shared-name | −24% | −25%..−24% | −25% | −24% | −24% | −25% | −24% | 🟢 |
| slotForm/answer/slot-question | −23% | −26%..−21% | −22% | −24% | −25% | −22% | −24% | 🟢 |
| slotForm/answer/type | −34% | −37%..−32% | −35% | −33% | −36% | −35% | −33% | 🟢 |
| slotForm/load/data | −34% | −35%..−33% | −35% | −34% | −33% | −34% | −34% | 🟢 |
| slotForm/load/data-again | −28% | −29%..−26% | −28% | −27% | −28% | −27% | −29% | 🟢 |
| slotForm/load/merge | −31% | −35%..−27% | −32% | −28% | −32% | −32% | −30% | 🟢 |
| slotForm/load/model | −29% | −31%..−27% | −30% | −28% | −29% | −28% | −29% | 🟢 |

## Repeats 7D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| complexLogic/answer/first | −14% | −19%..−10% | −14% | −13% | −13% | −18% | −15% | 🟢 |
| complexLogic/answer/next3 | −12% | −20%..−1% | −5% | −17% | −11% | −9% | −11% | 🔴 |
| complexLogic/load/design | −22% | −25%..−19% | −22% | −24% | −21% | −21% | −20% | 🟢 |
| complexLogic/load/model | −22% | −24%..−20% | −21% | −22% | −21% | −21% | −23% | 🟢 |
| complexLogic/output/dispose | −27% | −34%..−18% | −28% | −22% | −32% | −28% | −24% | 🟢 |
| records-10k/load/data | −14% | −16%..−12% | −15% | −13% | −13% | −14% | −15% | 🟢 |
| records-10k/records/add-row@orders | −16% | −20%..−12% | −16% | −18% | −16% | −18% | −13% | 🟢 |
| records-10k/records/edit-cell@orders | −11% | −15%..−8% | −14% | −12% | −11% | −11% | −12% | 🟢 |
| records-10k/records/filter-change@orders | −12% | −13%..−10% | −12% | −11% | −12% | −11% | −11% | 🟢 |
| records-10k/records/filter-clear@orders | −14% | −16%..−13% | −15% | −15% | −14% | −15% | −13% | 🟢 |
| records-10k/records/filter-set@orders | −12% | −15%..−9% | −10% | −11% | −12% | −14% | −12% | 🟢 |
| records-10k/records/first-visit@orders | −11% | −14%..−9% | −12% | −13% | −11% | −10% | −11% | 🟢 |
| records-10k/records/last@orders | −24% | −27%..−22% | −24% | −26% | −25% | −25% | −23% | 🟢 |
| records-10k/records/next@orders | −22% | −25%..−19% | −24% | −23% | −21% | −20% | −21% | 🟢 |
| records-10k/records/prev@orders | −23% | −26%..−18% | −25% | −20% | −21% | −21% | −22% | 🟢 |
| records-10k/records/remove-row@orders | −14% | −16%..−11% | −14% | −13% | −12% | −15% | −12% | 🟢 |
| records-10k/records/sort-1@orders | −23% | −26%..−20% | −21% | −23% | −24% | −22% | −24% | 🟢 |
| records-10k/records/sort-3@orders | −19% | −22%..−16% | −18% | −20% | −20% | −17% | −18% | 🟢 |
| records-10k/records/sort-reverse@orders | −24% | −25%..−20% | −24% | −22% | −21% | −23% | −22% | 🟢 |
| records-1k/load/data | −12% | −14%..−10% | −12% | −13% | −12% | −10% | −11% | 🟢 |
| records-1k/records/next@orders | −10% | −18%..−1% | −10% | −16% | −8% | −5% | −10% | 🔴 |
| records-1k/records/sort-1@orders | −12% | −15%..−10% | −13% | −12% | −11% | −14% | −12% | 🟢 |
| slotForm/answer/cell | −18% | −33%..−8% | −14% | −26% | −17% | −21% | −28% | 🟢 |
| slotForm/answer/count-off | −24% | −26%..−22% | −25% | −24% | −23% | −23% | −23% | 🟢 |
| slotForm/answer/count-on | −21% | −23%..−19% | −22% | −21% | −20% | −22% | −20% | 🟢 |
| slotForm/answer/count-up | −25% | −27%..−22% | −24% | −24% | −27% | −24% | −24% | 🟢 |
| slotForm/answer/row-cell | −22% | −24%..−19% | −22% | −22% | −20% | −22% | −20% | 🟢 |
| slotForm/answer/screen | −27% | −29%..−25% | −25% | −27% | −28% | −28% | −27% | 🟢 |
| slotForm/answer/shared-name | −25% | −28%..−23% | −24% | −26% | −27% | −25% | −26% | 🟢 |
| slotForm/answer/slot-question | −25% | −28%..−22% | −26% | −25% | −22% | −26% | −25% | 🟢 |
| slotForm/answer/type | −35% | −39%..−31% | −35% | −38% | −33% | −35% | −34% | 🟢 |
| slotForm/load/data | −34% | −35%..−33% | −35% | −34% | −35% | −34% | −34% | 🟢 |
| slotForm/load/data-again | −28% | −30%..−27% | −28% | −29% | −29% | −28% | −28% | 🟢 |
| slotForm/load/merge | −31% | −34%..−28% | −33% | −30% | −30% | −32% | −31% | 🟢 |
| slotForm/load/model | −29% | −31%..−26% | −28% | −30% | −30% | −28% | −27% | 🟢 |

## Repeats 30D

| scenario | Δ | 99% | 1 | 2 | 3 | 4 | 5 | confirmed |
|---|--:|--:|--:|--:|--:|--:|--:|---|
| calculations/answer/first | −52% | −55%..−50% | −53% | −53% | −53% | −51% | −51% | 🟢 |
| calculations/answer/next3 | −57% | −60%..−55% | −58% | −55% | −57% | −59% | −57% | 🟢 |
| calculations/load/model | −22% | −23%..−22% | −22% | −22% | −23% | −23% | −22% | 🟢 |
| complexLogic/answer/first | −39% | −44%..−35% | −43% | −37% | −39% | −41% | −38% | 🟢 |
| complexLogic/answer/next3 | −24% | −32%..−15% | −21% | −26% | −25% | −28% | −18% | 🟢 |
| complexLogic/load/design | −23% | −24%..−22% | −24% | −23% | −22% | −23% | −23% | 🟢 |
| complexLogic/load/model | −26% | −27%..−24% | −26% | −25% | −26% | −26% | −24% | 🟢 |
| complexLogic/output/dispose | −24% | −32%..−11% | −23% | −16% | −22% | −30% | −20% | 🟢 |
| expressions/answer/first | −10% | −16%..−5% | −9% | −11% | −10% | −15% | −8% | 🟢 |
| large/load/model | −13% | −14%..−11% | −14% | −13% | −12% | −12% | −12% | 🟢 |
| large/output/toJSON | −13% | −15%..−10% | −12% | −11% | −13% | −13% | −13% | 🟢 |
| records-10k/load/data | −60% | −60%..−59% | −59% | −59% | −60% | −60% | −59% | 🟢 |
| records-10k/load/model | −32% | −35%..−29% | −30% | −33% | −33% | −32% | −33% | 🟢 |
| records-10k/records/add-row@orders | −20% | −23%..−18% | −21% | −21% | −21% | −21% | −19% | 🟢 |
| records-10k/records/edit-cell@orders | −13% | −19%..−8% | −17% | −14% | −15% | −9% | −14% | 🟢 |
| records-10k/records/filter-change@orders | −12% | −16%..−8% | −13% | −12% | −15% | −10% | −11% | 🟢 |
| records-10k/records/filter-clear@orders | −16% | −19%..−14% | −18% | −16% | −15% | −15% | −17% | 🟢 |
| records-10k/records/filter-set@orders | −13% | −14%..−10% | −12% | −13% | −13% | −11% | −11% | 🟢 |
| records-10k/records/first-visit@orders | −12% | −14%..−9% | −11% | −10% | −12% | −12% | −13% | 🟢 |
| records-10k/records/last@orders | −24% | −29%..−18% | −27% | −22% | −23% | −21% | −25% | 🟢 |
| records-10k/records/next@orders | −18% | −20%..−16% | −18% | −17% | −19% | −17% | −19% | 🟢 |
| records-10k/records/prev@orders | −20% | −25%..−16% | −20% | −18% | −23% | −20% | −22% | 🟢 |
| records-10k/records/remove-row@orders | −55% | −56%..−55% | −55% | −56% | −56% | −55% | −55% | 🟢 |
| records-10k/records/sort-1@orders | −23% | −27%..−19% | −26% | −20% | −23% | −22% | −24% | 🟢 |
| records-10k/records/sort-3@orders | −20% | −23%..−16% | −18% | −18% | −21% | −22% | −19% | 🟢 |
| records-10k/records/sort-reverse@orders | −23% | −25%..−20% | −24% | −23% | −23% | −23% | −20% | 🟢 |
| records-1k/load/data | −25% | −27%..−23% | −25% | −26% | −23% | −25% | −26% | 🟢 |
| records-1k/load/model | −34% | −41%..−29% | −33% | −34% | −36% | −39% | −33% | 🟢 |
| records-1k/records/sort-1@orders | −10% | −13%..−6% | −8% | −11% | −9% | −10% | −12% | 🟢 |
| records-walk/answer/panels | −66% | −68%..−64% | −66% | −64% | −66% | −66% | −67% | 🟢 |
| records-walk/answer/rows | −73% | −76%..−71% | −73% | −73% | −73% | −76% | −73% | 🟢 |
| slotForm/answer/count-off | −84% | −85%..−84% | −84% | −84% | −85% | −85% | −85% | 🟢 |
| slotForm/answer/count-up | −88% | −88%..−87% | −87% | −87% | −87% | −88% | −88% | 🟢 |
| slotForm/answer/row-cell | −85% | −85%..−85% | −85% | −85% | −85% | −85% | −85% | 🟢 |
| slotForm/answer/screen | −53% | −55%..−50% | −53% | −52% | −54% | −51% | −53% | 🟢 |
| slotForm/answer/shared-name | −91% | −92%..−90% | −91% | −91% | −91% | −91% | −91% | 🟢 |
| slotForm/answer/slot-question | −54% | −56%..−52% | −54% | −56% | −54% | −54% | −54% | 🟢 |
| slotForm/answer/type | −49% | −58%..−43% | −45% | −53% | −49% | −53% | −54% | 🟢 |
| slotForm/load/data-again | −95% | −95%..−95% | −95% | −95% | −95% | −95% | −95% | 🟢 |
| slotForm/load/merge | −58% | −60%..−57% | −58% | −59% | −58% | −59% | −58% | 🟢 |
| slotForm/load/model | −34% | −35%..−33% | −33% | −35% | −35% | −34% | −33% | 🟢 |

## Counters (information)
- calculations/answer/first (30D): expressionRuns 184 → 182 (work)
- calculations/answer/next3 (30D): expressionRuns 526 → 522 (work)
- calculations/load/model (30D): expressionRuns 2401 → 2208 (work)
- complexLogic/answer/first (30D): conditionRuns 222 → 135 (work), expressionRuns 251 → 134 (work)
- complexLogic/answer/next3 (30D): conditionRuns 546 → 319 (work), expressionRuns 487 → 268 (work)
- complexLogic/load/model (30D): conditionRuns 4896 → 3753 (work), expressionRuns 5562 → 4561 (work)
- expressions/load/model (30D): conditionRuns 5188 → 4104 (work), expressionRuns 9581 → 8130 (work)
- records-10k/load/data (1D): expressionRuns 40756 → 40556 (work)
- records-10k/load/data (7D): expressionRuns 40756 → 40556 (work)
- records-10k/load/data (30D): conditionRuns 40040 → 20030 (work), expressionRuns 60770 → 40556 (work)
- records-10k/load/model (30D): expressionRuns 120 → 116 (work)
- records-10k/records/add-row@orders (30D): conditionRuns 40064 → 20053 (work), expressionRuns 20555 → 20129 (work)
- records-10k/records/edit-cell@orders (30D): conditionRuns 60090 → 40060 (work), expressionRuns 20848 → 20184 (work)
- records-10k/records/remove-row@orders (30D): conditionRuns 40076 → 20068 (work), expressionRuns 40616 → 40192 (work)
- records-1k/load/data (1D): expressionRuns 4756 → 4556 (work)
- records-1k/load/data (7D): expressionRuns 4756 → 4556 (work)
- records-1k/load/data (30D): conditionRuns 4040 → 2030 (work), expressionRuns 6770 → 4556 (work)
- records-1k/load/model (30D): expressionRuns 120 → 116 (work)
- records-walk/answer/panels (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- records-walk/answer/rows (30D): conditionsPasses 51 → 2 (work), surveyWrites 51 → 2 (work)
- slotForm/answer/cell (1D): expressionRuns 2525 → 2049 (work)
- slotForm/answer/cell (7D): expressionRuns 2525 → 2049 (work)
- slotForm/answer/count-off (1D): expressionRuns 4034 → 3322 (work)
- slotForm/answer/count-off (7D): expressionRuns 4034 → 3322 (work)
- slotForm/answer/count-off (30D): conditionRuns 10298 → 3807 (work), expressionRuns 16430 → 3322 (work), conditionsPasses 17 → 6 (work), surveyWrites 63 → 73 (work)
- slotForm/answer/count-on (1D): expressionRuns 3975 → 3323 (work)
- slotForm/answer/count-on (7D): expressionRuns 3975 → 3323 (work)
- slotForm/answer/count-up (1D): expressionRuns 2810 → 2334 (work)
- slotForm/answer/count-up (7D): expressionRuns 2810 → 2334 (work)
- slotForm/answer/count-up (30D): conditionRuns 6675 → 1080 (work), expressionRuns 18078 → 2334 (work), conditionsPasses 20 → 5 (work), surveyWrites 17 → 6 (work)
- slotForm/answer/row-cell (1D): expressionRuns 3833 → 3197 (work)
- slotForm/answer/row-cell (7D): expressionRuns 3833 → 3197 (work)
- slotForm/answer/row-cell (30D): conditionRuns 6860 → 1391 (work), expressionRuns 19110 → 3197 (work), conditionsPasses 20 → 5 (work), surveyWrites 18 → 7 (work)
- slotForm/answer/screen (1D): expressionRuns 254 → 134 (work)
- slotForm/answer/screen (7D): expressionRuns 254 → 134 (work)
- slotForm/answer/screen (30D): conditionRuns 162 → 100 (work), expressionRuns 323 → 134 (work)
- slotForm/answer/shared-name (1D): expressionRuns 2757 → 2161 (work)
- slotForm/answer/shared-name (7D): expressionRuns 2757 → 2161 (work)
- slotForm/answer/shared-name (30D): conditionRuns 9299 → 1105 (work), expressionRuns 25178 → 2161 (work), conditionsPasses 29 → 7 (work), surveyWrites 22 → 7 (work)
- slotForm/answer/slot-question (1D): expressionRuns 1964 → 1608 (work)
- slotForm/answer/slot-question (7D): expressionRuns 1964 → 1608 (work)
- slotForm/answer/slot-question (30D): conditionRuns 1029 → 705 (work), expressionRuns 2823 → 1608 (work)
- slotForm/answer/type (1D): expressionRuns 1240 → 640 (work)
- slotForm/answer/type (7D): expressionRuns 1240 → 640 (work)
- slotForm/answer/type (30D): expressionRuns 1240 → 640 (work)
- slotForm/load/data (1D): expressionRuns 2392 → 2084 (work), rowsCreated 24 → 6 (work), surveyWrites 167 → 79 (work)
- slotForm/load/data (7D): expressionRuns 2392 → 2084 (work), rowsCreated 24 → 6 (work), surveyWrites 167 → 79 (work)
- slotForm/load/data-again (1D): expressionRuns 2224 → 1928 (work), surveyWrites 167 → 79 (work)
- slotForm/load/data-again (7D): expressionRuns 2224 → 1928 (work), surveyWrites 167 → 79 (work)
- slotForm/load/data-again (30D): conditionRuns 25525 → 1977 (work), expressionRuns 65152 → 1928 (work), conditionsPasses 67 → 3 (work), surveyWrites 214 → 79 (work)
- slotForm/load/merge (1D): expressionRuns 1136 → 988 (work)
- slotForm/load/merge (7D): expressionRuns 1136 → 988 (work)
- slotForm/load/merge (30D): conditionRuns 3230 → 1634 (work), expressionRuns 2150 → 988 (work)
- slotForm/load/model (1D): expressionRuns 3740 → 3300 (work), rowsCreated 120 → 6 (work)
- slotForm/load/model (7D): expressionRuns 3740 → 3300 (work), rowsCreated 120 → 6 (work)
- slotForm/load/model (30D): expressionRuns 3779 → 3300 (work), rowsCreated 120 → 6 (work), surveyWrites 120 → 60 (work)

Δ = today / build − 1.
