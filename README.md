# E-Commerce Sales Dashboard (Power BI)

An interactive, single-page Power BI dashboard that analyses e-commerce sales, profit and customer buying patterns for the year 2018.

![Dashboard preview](images/dashboard.png)

## Objective
To track sales performance and answer these questions:
- Which states and customers generate the most sales?
- Which product sub-categories are the most profitable?
- How does profit change month by month?
- Which categories and payment modes account for the most units sold?

## Dataset
| Table | Rows | Columns |
|---|---|---|
| Orders | 500 | Order ID, Order Date, CustomerName, State, City |
| Details | 1,500 | Order ID, Amount, Profit, Quantity, Category, Sub-Category, PaymentMode |

The tables are related on `Order ID` (many-to-one, Details → Orders).

## Dashboard Features
- KPI cards for total sales amount, total profit and total quantity
- Profit by month (column chart)
- Top 5 sub-categories by profit
- Top 4 states and top 4 customers by sales amount
- Quantity split by category and by payment mode (donut charts)
- Slicers for State and Quarter

## Key Insights (full year, no filters)
- Total sales were **437,771** with a profit of **36,963** (about **8.4%** margin) from **500 orders** and **5,615 units**.
- **Maharashtra** (102,498) and **Madhya Pradesh** (87,463) lead in sales.
- **Printers** were the most profitable sub-category (8,606).
- **Clothing** made up about **63%** of units sold.
- **Cash on Delivery** was the most used payment mode by quantity (about **44%**).
- **May, June, July and December** ended in a loss.

## Tools Used
- Power BI Desktop
- Power Query (data loading and type conversion)
- DAX (calculated column)
- Data modelling (table relationships)

## How to Use
1. Download or clone this repository.
2. Open the `.pbix` file in Power BI Desktop.
3. Use the State and Quarter slicers to explore the data.

The data is imported into the file, so it can be viewed without the source CSVs. To refresh it, update the file paths in Power Query.
