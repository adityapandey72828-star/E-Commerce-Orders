# E-Commerce Order Analysis (Power BI)

## Problem Statement
The company wants more orders, higher order value and more revenue. This needs a clear view of sales targets, countries, customers, order sources and monthly demand.

## Dataset
| Table | Rows | Contents |
|---|---|---|
| Orders | 2,500 | Order ID, customer, country, datetime (GMT), source, Sales POC, value (Rs.) |
| Customers | 2,500 | Customer ID, country, gender, age, category |
| Sales Targets | 92 | Sales POC, manager, team, 2023 target |

**Period:** January to December 2023, across 14 countries.

## Actions
- Imported the three tables, combined manager names in Power Query and built a data model.
- Checked missing order sources (8 orders, all on 1 April 2023).
- Grouped Sales POCs by target achievement and compared targets by team and manager.
- Analysed sales by country, month, customer category, gender and order source.
- Built maps, a KPI visual, slicers, Q&A, drill-through pages, team bookmarks and a mobile view.

## Key Results
- Total sales of Rs.1.23 crore from 2,500 orders, with an average order value of Rs.4,910.
- 95.8% of the total target of Rs.1.28 crore was achieved.
- 37 Sales POCs exceeded their targets and 55 missed them, by Rs.21,704 on average.
- Benjamin Chen and Noah Meier had the highest target (Rs.13 lakh each). Meier met it, Chen did not.
- USA led sales (Rs.42.7 lakh), followed by France and Spain.
- November was the best month (229 orders, Rs.11.99 lakh).
- Website was the most used order source overall (639 orders), just ahead of WhatsApp (635).
- 41.9% of customers placed no order, including everyone in Category E.

## Customer Category Insights
- Most Indian males: Category A
- Youngest on average: Category D
- Highest sales: Category D
- Delta team Sales POCs: Categories A to D tie (12 each)

## Recommendations
- Run campaigns for customers who have not ordered, starting with Category E.
- Review targets and follow-up for Sales POCs who missed them.

## Tools Used
Power BI Desktop, Power Query, DAX, Excel

## How to Open
Download the `.pbix` file and open it in Power BI Desktop.
