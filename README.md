# Store Analysis

A Power BI dashboard for a US retailer, built for the decisions a leadership team actually makes: where the revenue comes from, whether the profit comes with it, and which locations deserve the next investment.

![Store analysis dashboard](images/store-analysis-dashboard.jpg)

## Key numbers

| Metric | Value |
| --- | --- |
| Revenue | 19.9M |
| Cost | 10M |
| Profit | 10M |
| Profitability | 50% |
| Customers | 401 |

## What the analysis found

1. **Half of every dollar of revenue is profit.** 10M of profit on 19.9M of revenue, with cost at 10M. At this margin the question is not efficiency, it is where to put the next unit of capacity.
2. **Revenue sits in five states.** California 8.8M, Washington 4.2M, Alaska 3.0M, Oregon 2.3M and Nevada 1.3M, which together are 19.6M of the 19.9M total. California alone is about 44% of revenue.
3. **Profitability is flat, so scale is the decision.** Revenue against profit by city falls on a straight line: the states do not differ in margin, only in size. That makes expansion a volume question with a predictable return, not a turnaround question.
4. **The catalogue is almost entirely dry goods.** Dry items are 98.6% of volume against 1.4% chilled, so cold-chain capacity buys very little of the business.
5. **Two buying groups split the volume 62 / 38.** A concentrated buying base means the top group's terms and service levels carry most of the revenue.

## Data

US retail sales with revenue, cost, profit, customer counts, product category (dry and chilled), buying group and state or city geography.

## How it was built

- **Power Query** — cleaned the sales extract, split product and geography attributes, and typed the money columns.
- **Model** — sales fact table with date, product and geography dimensions, so the same measures slice by state, city and category.
- **DAX** — total revenue, total cost, total profit, profitability %, customer count and quantity by buying group.
- **Report design** — KPI strip at the top, then geography, then the revenue-profit relationship, then product mix, so the page reads top-left to bottom-right as a story.

## What is in this repository

- `images/store-analysis-dashboard.jpg` — the dashboard.
- The Power BI file is not committed here.

## Tools

Power BI · Power Query · DAX · data modelling
